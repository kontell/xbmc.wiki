Kodi plays an HLS stream it is handed directly (a `.m3u8` URL, or a plugin item with the HLS mime type) through its own FFmpeg demuxer, with no inputstream add-on. FFmpeg 9 made that path usable for YouTube's HLS ([plugin.video.youtube branch `ffmpeg-hls`](https://github.com/kontell/plugin.video.youtube)), and testing it showed what the path still gets wrong: every stream opened twice, a Select Program dialog that names qualities by bitrate and cannot pick its first row, a quality switch that restarts the video, and a live clock that sticks once the first quality is no longer played. Playing a PVR client's in-progress recording, a growing EVENT playlist, showed two more: it starts near its end, and a seek to its end is ignored, as it is for a finished stream. Two of the causes are in FFmpeg's `hls.c`; the patches for those are kept with this series and belong upstream in FFmpeg.

Two open upstream PRs by danog cover the rest of the same ground and are not duplicated here: [xbmc/xbmc#30046](https://github.com/xbmc/xbmc/pull/30046) (load one variant, open playlists in parallel) and [xbmc/xbmc#30047](https://github.com/xbmc/xbmc/pull/30047) (stop downloading the renditions that are not played). Both carry FFmpeg patches that Kodi's maintainers want accepted by FFmpeg first.

## Today

```mermaid
---
config:
  flowchart:
    wrappingWidth: 260
    nodeSpacing: 24
    rankSpacing: 36
    padding: 10
---
flowchart TB
  subgraph KEY["Key"]
    direction LR
    KE["Kodi as it is"] ~~~ KF["FFmpeg hls demuxer"] ~~~ KG["Where it goes wrong"]
  end

  subgraph R1["1 · Open"]
    direction LR
    o1["CDVDDemuxFFmpeg::Open:<br/>avformat_open_input"] --> o2["hls_read_header: fetch the<br/>master, then every variant and<br/>rendition playlist, and probe<br/>each one's first segment"]
    o2 --> o3["Close, and open again with<br/>load_all_variants=0"]
    o3 --- g1["The option was Kodi's old<br/>FFmpeg fork's. FFmpeg 9<br/>ignores it: the second open<br/>repeats the first"]
  end

  subgraph R2["2 · Choose a variant"]
    direction LR
    c1["avformat_find_stream_info,<br/>then HLSSelectProgram: the best<br/>resolution, then bandwidth,<br/>within the bandwidth setting"] --> c2["CreateStreams: the other<br/>programs' streams are<br/>discarded"]
    c2 --> c3["hls_read_packet reads one<br/>packet from every playlist still<br/>needed; a discarded playlist<br/>stops at its next segment"]
    c3 --- g2["Renditions belong to every<br/>program, so every audio<br/>language keeps downloading<br/>(xbmc/xbmc#30047)"]
  end

  subgraph R3["3 · Select Program"]
    direction LR
    s1["GetPrograms: each program's<br/>metadata tags, which for HLS<br/>is only variant_bitrate"] --> s2["The dialog lists<br/>'4 - variant_bitrate: 8047925'"]
    s2 --> s3["A pick on a row above<br/>the first: SetProgram,<br/>FlushBuffers"]
    s3 --- g3["if (idx > 0): the first row,<br/>the best quality, can never<br/>be picked again"]
  end

  subgraph R4["4 · The switch"]
    direction LR
    w1["The next packet read:<br/>IsProgramChange, CreateStreams,<br/>a STREAMCHANGE packet"] --> w2["recheck_discard_flags: the<br/>new variant is needed; its<br/>segment is found by<br/>cur_timestamp, the last<br/>packet's position"]
    w2 --- g4["cur_timestamp is scaled with<br/>the sub-demuxer's time base,<br/>but a packed-audio rendition's<br/>packets carry 90 kHz ID3 time:<br/>~300× too small after each audio<br/>packet, so the switch lands<br/>on segment 0"]
    w2 --- g5["The packet read before the<br/>switch decides the position:<br/>the demuxer's read-ahead,<br/>seconds past what is playing"]
  end

  subgraph R5["5 · Live"]
    direction LR
    l1["reload_playlist refreshes the<br/>playlists being read"] --> l2["parse_playlist: an EVENT<br/>playlist's duration is summed<br/>from variants[0] on every reload"]
    l2 --- g6["Once another variant plays,<br/>variants[0] is never reloaded:<br/>the duration freezes and the<br/>clock sticks at it"]
  end

  subgraph R6["6 · Where a growing playlist starts"]
    direction LR
    t1["A PVR client hands Kodi an<br/>in-progress recording: an<br/>EVENT playlist with no<br/>EXT-X-ENDLIST"] --> t2["hls_read_header starts an<br/>unfinished playlist at<br/>live_start_index, default -3:<br/>three segments before its end"]
    t2 --- g7["Kodi passes FFmpeg no option<br/>a client can set: the recording<br/>starts wherever the transcode<br/>had got to, 1:07 of 1:16"]
  end

  subgraph R7["7 · A seek to the end"]
    direction LR
    e1["The end of the seek bar<br/>asks for exactly the<br/>duration"] --> e2["hls_read_seek: the target<br/>lies in no segment, so<br/>the seek fails"]
    e2 --- g8["Not realtime: SeekTime closes<br/>the input stream to force eof,<br/>but FFmpeg reads the stream<br/>itself, so playback goes on"]
    e2 --- g9["Realtime: SeekTime reports<br/>success without moving"]
  end

  KEY ~~~ R1
  R1 --> R2 --> R3 --> R4 --> R5 --> R6 --> R7

  classDef existing fill:#d0ebff,stroke:#1971c2,color:#0b2545
  classDef ffmpeg fill:#e5dbff,stroke:#7048e8,color:#2b1a5e
  classDef gap fill:#fff5f5,stroke:#e03131,stroke-dasharray:4 3,color:#5c0f0f
  classDef row fill:none,stroke:#adb5bd,color:#868e96
  class KE,o1,o3,c1,c2,s1,s2,s3,w1,t1,e1 existing
  class KF,o2,c3,w2,l1,l2,t2,e2 ffmpeg
  class KG,g1,g2,g3,g4,g5,g6,g7,g8,g9 gap
  class KEY,R1,R2,R3,R4,R5,R6,R7 row
```

## With the series

```mermaid
---
config:
  flowchart:
    wrappingWidth: 260
    nodeSpacing: 24
    rankSpacing: 36
    padding: 10
---
flowchart TB
  subgraph KEY["Key"]
    direction LR
    KE["Kodi as it is"] ~~~ KF["FFmpeg hls demuxer"] ~~~ KA["Added or changed by #n"]
  end

  subgraph R1["1 · Open"]
    direction LR
    o1["avformat_open_input,<br/>once · #46"] --> o2["hls_read_header fetches and<br/>probes every playlist once:<br/>the YouTube master opened in<br/>2.5 s instead of 4.6 s"]
  end

  subgraph R3["2 · Select Program"]
    direction LR
    s1["GetPrograms names an HLS<br/>program by its video stream:<br/>'1920x1080, 60 fps, vp9,<br/>8047 kbps' · #47"] --> s2["Any row can be picked,<br/>except the one playing · #47"]
  end

  subgraph R4["3 · The switch"]
    direction LR
    w1["VideoPlayer: SetProgram, then<br/>a seek to the playing time<br/>when the stream can seek and<br/>is not live · #48"] --> w2["hls_read_seek puts every<br/>playlist at that time and sets<br/>cur_timestamp from it"]
    w2 --> w3["CDVDDemuxFFmpeg::Read<br/>switches program before<br/>reading another packet · #48"]
  end

  subgraph R6["4 · Where the new variant starts"]
    direction LR
    w4["recheck_discard_flags starts<br/>the new variant's playlist<br/>at cur_timestamp: the<br/>playing time"] --> w5["FFmpeg patch: cur_timestamp<br/>scaled with the playlist's<br/>time base, so a switch without<br/>the seek (live) lands right too"]
  end

  subgraph R5["5 · Live"]
    direction LR
    l1["FFmpeg patch: parse_playlist<br/>takes an EVENT duration from<br/>the variant playlist just<br/>reloaded, the one playing"] --> l2["The clock keeps growing<br/>after a switch"]
  end

  subgraph R7["6 · Where a recording starts"]
    direction LR
    t1["GetFFMpegOptionsFromInput<br/>sets live_start_index=0 for<br/>a PVR recording · #49"] --> t2["hls_read_header starts at<br/>segment 0: the recording plays<br/>from 0:00, and a resume point<br/>still applies"]
  end

  subgraph R8["7 · A seek to the end"]
    direction LR
    e1["hls_read_seek still refuses<br/>the exact end"] --> e2["Not realtime: closing an<br/>FFmpeg input stream aborts<br/>its reads, so playback<br/>ends · #50"]
    e1 --> e3["Realtime: SeekTime goes to<br/>the last second instead,<br/>the live edge · #50"]
  end

  KEY ~~~ R1
  R1 --> R3 --> R4 --> R6 --> R5 --> R7 --> R8

  classDef existing fill:#d0ebff,stroke:#1971c2,color:#0b2545
  classDef ffmpeg fill:#e5dbff,stroke:#7048e8,color:#2b1a5e
  classDef added fill:#ffe8cc,stroke:#e8590c,color:#3d1d00
  classDef row fill:none,stroke:#adb5bd,color:#868e96
  class KE existing
  class KF,o2,w2,w4,l2,t2,e1 ffmpeg
  class KA,o1,s1,s2,w1,w3,w5,l1,t1,e2,e3 added
  class KEY,R1,R3,R4,R6,R5,R7,R8 row
```

## Status

| PR | Change | Depends on | Status |
| --- | --- | --- | --- |
| [#46](https://github.com/kontell/xbmc/pull/46) | \[VideoPlayer\] Open an FFmpeg input stream once |  | Drafted on kontell/xbmc |
| [#47](https://github.com/kontell/xbmc/pull/47) | \[Video\] Select Program: pick the first row, and name an HLS variant by its video stream |  | Drafted on kontell/xbmc |
| [#48](https://github.com/kontell/xbmc/pull/48) | \[VideoPlayer\] Resume a program switch from the playing time |  | Drafted on kontell/xbmc |
| [#49](https://github.com/kontell/xbmc/pull/49) | \[VideoPlayer\] Start a recording's growing HLS playlist at its beginning |  | Drafted on kontell/xbmc |
| [#50](https://github.com/kontell/xbmc/pull/50) | \[VideoPlayer\] Make a seek to the end of an HLS stream reach it |  | Drafted on kontell/xbmc |
| FFmpeg | avformat/hls: scale the current timestamp with the playlist's time base |  | Patch drafted, for FFmpeg |
| FFmpeg | avformat/hls: take an EVENT playlist's duration from the variant being read |  | Patch drafted, for FFmpeg |
