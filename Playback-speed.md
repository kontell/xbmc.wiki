In stock Kodi only VideoPlayer has a tempo, and only with **Sync playback to display** on (the webOS and Wasm media pipelines aside); PAPlayer has none. So on Kodi 21 and 22 Kofin's SyncPlay, Kotome 1.1 and pvr.kofin take their speed from the [inputstream.tempo](https://github.com/kontell/inputstream.tempo) add-on instead. PRs #67 to #74 give both of Kodi's players a tempo with the display clock off, keep picture and sound together through a change of tempo, and add the readouts a controller needs; #71 lets a caller's corrections play without showing.

They are #14 to #18, #25 and #38 rebuilt for xbmc/xbmc, #67 first, on the sync servo as upstream has since repaired it (xbmc#30471, xbmc#31114): the audio is resampled to the clock while a tempo plays, where the earlier form made the audio the clock. A realtime stream's audio is resampled to the clock already, so #74 no longer has it change clock for a tempo as #25 did. #19 is as it was.

### Outstanding questions
- A correction on a passed-through track has the track decoded while it lasts, so the sound is out for about half a second going in and again coming out. Shifting the bitstream by whole frames instead is not built.
- Realtime streams (#74): a download more than half a second late, short of the live edge, reads as the edge and ends a tempo early. A source that blocks in its read gives the player nothing to time.
- The webOS and Wasm lines of #70 have not been compiled.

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
    KE["Existing Kodi interface"] ~~~ KG["What it cannot do"] ~~~ KK["Add-on or caller"]
  end

  subgraph CORE["Route 1 · Kodi's own tempo"]
    direction TB
    subgraph V1["VideoPlayer, with Sync playback to display on"]
      direction LR
      a1["The viewer, or a caller:<br/>Player.SetTempo<br/>PlayerControl(Tempo…)<br/>OSD play speed"] --> a2["The clock runs<br/>at the tempo"]
      a2 --> a3["The sync servo resamples<br/>the audio to the clock"]
      subgraph V1R[" "]
        direction TB
        a4["Plays above 0.75× and below<br/>1.6×, so 0.8–1.5 by the OSD's<br/>steps, or 0.5–2× with mintempo<br/>and maxtempo"]
        g0["A change of tempo parts picture<br/>and sound: 0.4 s after 1.0 to 1.5,<br/>and seconds to close"]
        g1["No passthrough"]
        g2["A rate error where the panel's<br/>refresh is not a multiple of the<br/>frame rate: 4.3 % measured,<br/>23.976 fps at 50 Hz"]
        a4 ~~~ g0 ~~~ g1 ~~~ g2
      end
      a3 --> V1R
    end

    subgraph V2["VideoPlayer, with Sync playback to display off (the default)"]
      direction LR
      b1["A clock at the tempo"] --> b2["The sync servo sets the audio's<br/>resample ratio back to 1.0 at<br/>each sync error it measures,<br/>about once a second"]
      b2 --> b3["The audio plays at 1×<br/>and drags the clock back"]
      b3 --> b4["So CanTempo() follows the setting,<br/>except on the webOS and Wasm<br/>media pipelines, and the OSD<br/>hides the control"]
    end

    subgraph V3["Other limits"]
      direction LR
      c1["PAPlayer: no tempo"] ~~~ c2["Realtime streams:<br/>no tempo"] ~~~ c3["With maxtempo at 2.0,<br/>2× fast forward is<br/>taken for a tempo"]
    end

    subgraph V4["Reading it back"]
      direction LR
      d1["Player.GetProperties:<br/>speed reads 1 at any tempo"] ~~~ d2["time moves<br/>in 200 ms steps"] ~~~ d3["No position on<br/>the stream's own clock"]
    end

    V1 ~~~ V2 ~~~ V3 ~~~ V4
  end

  subgraph ADDON["Route 2 · the inputstream.tempo add-on"]
    direction TB
    subgraph P1["Play"]
      direction LR
      e1["Kofin 0.95, Kotome 1.1, or pvr.kofin<br/>for Kodi 21 and 22, sets<br/>inputstream.tempo, tempo and<br/>tempo_file on the item"] --> e2["Kodi opens the stream<br/>through the inputstream API"]
      e2 --> e3["The add-on demuxes, runs<br/>the audio through atempo<br/>and re-stamps every packet<br/>at the output rate"]
      e3 --> e4["Kodi plays it at 1×"]
    end

    subgraph P2["Change the rate"]
      direction LR
      f1["The caller writes<br/>the tempo file"] --> f2["The add-on polls it every 250 ms<br/>and applies it at the demux head"]
      f2 --> f3["The add-on writes &lt;tempo_file&gt;.state:<br/>tempo, source_ms, player_ms"]
      f3 --> f4["Kofin SyncPlay confirms the rate,<br/>and maps the player's time onto<br/>source_ms to place a live group"]
    end

    subgraph P3["What it costs"]
      direction LR
      g3["Every audio track<br/>becomes PCM:<br/>no passthrough"] ~~~ g4["Dolby Vision<br/>signalling lost<br/>on Android"] ~~~ g5["A held rate re-detects<br/>the frame rate, and can<br/>cost a renderer rebuild<br/>after a seek"] ~~~ g6["PAPlayer seeking<br/>needs xbmc#28179,<br/>closed unmerged"]
    end

    P1 ~~~ P2 ~~~ P3
  end

  KEY ~~~ CORE ~~~ ADDON

  classDef existing fill:#d0ebff,stroke:#1971c2,color:#0b2545
  classDef gap fill:#fff5f5,stroke:#e03131,stroke-dasharray:4 3,color:#5c0f0f
  classDef neutral fill:#f1f3f5,stroke:#868e96,color:#212529
  classDef row fill:none,stroke:#adb5bd,color:#868e96
  classDef group fill:none,stroke:none
  class KE,a1,a2,a3,a4,b1,e2,e4 existing
  class KG,g0,g1,g2,b2,b3,b4,c1,c2,c3,d1,d2,d3,g3,g4,g5,g6 gap
  class KK,e1,e3,f1,f2,f3,f4 neutral
  class KEY,CORE,V1,V2,V3,V4,ADDON,P1,P2,P3 row
  class V1R group
```

## The proposal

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
    KE["Existing Kodi interface"] ~~~ KA["Added or changed by #n"] ~~~ KK["Add-on or caller"]
  end

  subgraph ASK["1 · Ask for a tempo"]
    direction LR
    q1["The viewer, or a caller<br/>such as Kotome 1.90"]
    subgraph ASKG[" "]
      direction TB
      h1["Player.SetTempo<br/>PlayerControl(Tempo…)<br/>the video OSD's play speed"]
      n15["A play speed row in the music<br/>OSD's settings, and alt+left/right<br/>in the visualisation · #72"]
      n38["Player.SetTempo with correction:<br/>played, not shown: no seek bar,<br/>and the GUI keeps the viewer's<br/>tempo · #71"]
      n16p["Any of these while paused:<br/>play stays paused, and<br/>resumes at the tempo · #68"]
      h1 ~~~ n15 ~~~ n38 ~~~ n16p
    end
    q1 --> ASKG
  end

  subgraph VID["2 · VideoPlayer"]
    direction LR
    v1["The clock takes the<br/>tempo when the audio at<br/>it is heard, about half<br/>a second on · #67"]
    v2["The audio is resampled<br/>to the clock while a<br/>tempo plays, and is the<br/>clock again at 1× · #69"]
    w2["The sync servo resamples<br/>the audio to the clock,<br/>as now"]
    v1 -->|"Sync playback<br/>to display off"| v2
    v1 -->|"on"| w2
    subgraph VIDG[" "]
      direction TB
      n16["CanTempo() is true:<br/>a bitstream is decoded<br/>while a tempo plays,<br/>and passed through<br/>again at 1× · #69"]
      n17["0.8–3× by default, 0.5–5×<br/>with mintempo and<br/>maxtempo, 2× on the webOS<br/>and Wasm pipelines · #70<br/>Told from trickplay<br/>by its flag · #68"]
      n25["Realtime streams with a<br/>time range, and the drop<br/>to 1× at the live edge · #74"]
      n16 ~~~ n17 ~~~ n25
    end
    v2 --- VIDG
  end

  subgraph MUS["2 · PAPlayer"]
    direction LR
    m1["SetTempo: 1/tempo on the<br/>playing stream and the one<br/>prepared for the next<br/>track · #72"]
    subgraph MUSG[" "]
      direction TB
      m2["Position and bookmarks<br/>count the audio still<br/>queued in content time · #72"]
      m3["A passthrough track stays<br/>at 1×, and SupportsTempo()<br/>says so: nothing switches<br/>it to decoding · #72"]
      m2 ~~~ m3
    end
    m1 --> MUSG
  end

  subgraph AE["3 · AudioEngine"]
    direction LR
    e1["The sync servo's resample mode<br/>for VideoPlayer, and<br/>IAEStream::SetResampleRatio<br/>for PAPlayer"]
    subgraph AEG[" "]
      direction TB
      e2["A stream asked to resample gets<br/>its resampler, one already<br/>playing too · #69, #72"]
      e4["The ratio is taken when the mode<br/>changes · #69 and a new clock speed<br/>before the waiting input · #67"]
      e5["The delay counts in the stream's<br/>own time, and rateDelay is what has<br/>taken the ratio already · #67, #72"]
      e2 ~~~ e4 ~~~ e5
    end
    e3["The resampler within the<br/>atempo threshold, pitch-corrected<br/>atempo beyond it"]
    e1 --> AEG
    AEG --> e3
  end

  subgraph RB["4 · Read it back"]
    direction LR
    r1["Player.GetProperties tempo,<br/>and tempo beside speed<br/>in notifications · #68"] ~~~ r2["time moves on between<br/>updates, and holds while<br/>the player buffers · #73"] ~~~ r3["presentationtime, VideoPlayer's:<br/>the position on the stream's own<br/>clock, from FFmpeg's demuxer or an<br/>add-on's INPUTSTREAM_TIMES:<br/>null when unknown · #19"]
  end

  subgraph AFTER["The callers"]
    direction LR
    k1["Kotome 1.90 plays the plain stream<br/>and calls Player.SetTempo, and<br/>pvr.kofin 23.18 has dropped<br/>inputstream.tempo"] ~~~ k2["Kofin 1.0's SyncPlay corrects<br/>through Player.SetTempo, with<br/>correction where Kodi takes it;<br/>inputstream.tempo stays for<br/>Kodi 21 and 22"]
  end

  KEY ~~~ ASK
  ASK --> VID
  ASK --> MUS
  VID ~~~ MUS
  VID --> AE
  MUS --> AE
  AE --> RB
  RB ~~~ AFTER

  classDef existing fill:#d0ebff,stroke:#1971c2,color:#0b2545
  classDef added fill:#ffe8cc,stroke:#e8590c,color:#3d1d00
  classDef neutral fill:#f1f3f5,stroke:#868e96,color:#212529
  classDef row fill:none,stroke:#adb5bd,color:#868e96
  classDef group fill:none,stroke:none
  class KE,h1,w2,e1,e3 existing
  class KA,n15,n38,n16p,v1,v2,n16,n17,n25,m1,m2,m3,e2,e4,e5,r1,r2,r3 added
  class KK,q1,k1,k2 neutral
  class KEY,ASK,VID,MUS,AE,RB,AFTER row
  class ASKG,VIDG,MUSG,AEG group
```

## Status

| PR | Change | Depends on | Status |
| --- | --- | --- | --- |
| [#67](https://github.com/kontell/xbmc/pull/67) | \[VideoPlayer\] Change the clock's speed when the audio does |  | Drafted on kontell/xbmc, the first for xbmc/xbmc |
| [#68](https://github.com/kontell/xbmc/pull/68) | \[VideoPlayer\] Tell a tempo from trickplay by a flag, report it, and change it while paused |  | Drafted on kontell/xbmc |
| [#69](https://github.com/kontell/xbmc/pull/69) | \[VideoPlayer\] Play at a tempo without "Sync playback to display" | #68, and #67 to go first | Drafted on kontell/xbmc |
| [#70](https://github.com/kontell/xbmc/pull/70) | \[VideoPlayer\] Raise the default tempo ceiling to 3.0 | #68 | Drafted on kontell/xbmc |
| [#71](https://github.com/kontell/xbmc/pull/71) | \[Player\] Set a tempo as a correction, which the GUI does not show | #68 | Drafted on kontell/xbmc |
| [#72](https://github.com/kontell/xbmc/pull/72) | \[PAPlayer\] Play music at a tempo |  | Drafted on kontell/xbmc |
| [#73](https://github.com/kontell/xbmc/pull/73) | \[Player\] Move the play time on between the player's updates |  | Drafted on kontell/xbmc |
| [#74](https://github.com/kontell/xbmc/pull/74) | \[VideoPlayer\] Play a realtime stream at a tempo | #69 | Drafted on kontell/xbmc |
| [#19](https://github.com/kontell/xbmc/pull/19) | \[VideoPlayer\] Report the playing position on the stream's own clock |  | Drafted on kontell/xbmc |
| #14 to #18, #25, #38 | The earlier form of #67 to #74 |  | Closed, replaced by #67 to #74 |

#67 to #74 stand on upstream's 7d1c779b595 (xbmc#31114), which is newer than this fork's base, so their base branch here is that commit. #70 and #71 are stacked on #69 and #70, and #74 on #69. #72 shares two commits with #67 and one with #69.
