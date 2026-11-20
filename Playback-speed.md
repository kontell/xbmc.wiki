In stock Kodi only VideoPlayer has a tempo, and only with **Sync playback to display** on (webOS's own media pipeline aside); PAPlayer has none. So Kofin's SyncPlay, Kotome 1.1 and pvr.kofin for Kodi 21 and 22 take their speed from the [inputstream.tempo](https://github.com/kontell/inputstream.tempo) add-on instead. PRs #14–#19 and #25 give both of Kodi's players a tempo with the display clock off, and add the readouts a controller needs; #37 corrects the atempo filter's accounting they rely on, #39 makes the resampler play the small ratios below the atempo threshold as asked, and #38 lets a caller's corrections play without showing.

### Outstanding questions
- Corrections on passthrough: with the symmetric rule as implemented, each correction costs two sink re-creations. The alternative is to leave a correction's end decoding, so only the first correction per file is heard.
- The blocking-read live edge: a timed ReadPacket() is a few lines, but it is the same design question the Codex thread leaves open.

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
        a4["Plays above 0.75× and below<br/>1.6×, so 0.8–1.5 by the OSD's<br/>steps, or up to 2× with maxtempo"]
        g1["No passthrough"]
        g2["A rate error where the panel's<br/>refresh is not a multiple of the<br/>frame rate: 4.3 % measured,<br/>23.976 fps at 50 Hz"]
        a4 ~~~ g1 ~~~ g2
      end
      a3 --> V1R
    end

    subgraph V2["VideoPlayer, with Sync playback to display off (the default)"]
      direction LR
      b1["A clock at the tempo"] --> b2["The sync servo sets the audio's<br/>resample ratio back to 1.0 at<br/>each sync error it measures,<br/>about once a second"]
      b2 --> b3["The audio plays at 1×<br/>and drags the clock back"]
      b3 --> b4["So CanTempo() follows the setting,<br/>except on webOS's own media<br/>pipeline, and the OSD hides<br/>the control"]
    end

    subgraph V3["Other limits"]
      direction LR
      c1["PAPlayer: no tempo"] ~~~ c2["Realtime streams:<br/>no tempo"] ~~~ c3["AudioEngine's atempo<br/>stops at 2×"]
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
  class KG,g1,g2,b2,b3,b4,c1,c2,c3,d1,d2,d3,g3,g4,g5,g6 gap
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
      n15["A play speed button<br/>in the music OSD; alt+left/right<br/>in the visualisation · #15"]
      n38["Player.SetTempo with correction:<br/>played, not shown; no seek bar,<br/>and the GUI reads 1× · #38"]
      n16p["Any of these while paused:<br/>play stays paused, and<br/>resumes at the tempo · #16"]
      h1 ~~~ n15 ~~~ n38 ~~~ n16p
    end
    q1 --> ASKG
  end

  subgraph VID["2 · VideoPlayer"]
    direction LR
    v1["The clock runs<br/>at the tempo"]
    v2["The audio asks the sink<br/>for 1/tempo and becomes<br/>the clock · #16"]
    w2["The sync servo resamples<br/>the audio to the clock,<br/>as now"]
    v1 -->|"Sync playback<br/>to display off"| v2
    v1 -->|"on"| w2
    subgraph VIDG[" "]
      direction TB
      n16["CanTempo() is true;<br/>passthrough is off while a<br/>tempo is asked for, and<br/>back at 1× · #16"]
      n17["0.5–5×, capped by maxtempo;<br/>a tempo is told from trickplay<br/>by its flag · #17"]
      n25["Realtime streams with a<br/>time range too; above 1×,<br/>half a second with nothing<br/>to read is taken as the live<br/>edge, and it drops to 1× · #25"]
      n16 ~~~ n17 ~~~ n25
    end
    v2 --- VIDG
  end

  subgraph MUS["2 · PAPlayer"]
    direction LR
    m1["SetTempo: 1/tempo on the<br/>playing stream and the one<br/>prepared for the next<br/>track · #15"]
    subgraph MUSG[" "]
      direction TB
      m2["Position and bookmarks<br/>count the audio still<br/>queued in content time · #15"]
      m3["A passthrough track stays<br/>at 1×, and SupportsTempo()<br/>says so; nothing switches<br/>it to decoding · #15"]
      m2 ~~~ m3
    end
    m1 --> MUSG
  end

  subgraph AE["3 · AudioEngine"]
    direction LR
    e1["IAEStream::SetResampleRatio"] --> e2["The requested ratio is remembered<br/>across a flush and a re-configure,<br/>and applies while the sync servo<br/>is not resampling; sync is measured<br/>in the stream's time · #14"]
    subgraph AEG[" "]
      direction TB
      e3["The resampler within the atempo<br/>threshold, pitch-corrected atempo<br/>beyond it"]
      n14["atempo's range is 0.5–100 · #14"]
      n37["atempo's output is counted<br/>through each frame's end: what<br/>it holds, and the time it stamps<br/>its output with, were a packet<br/>out while it ran · #37"]
      n39["The resampler carries the part<br/>of a sample each buffer's<br/>compensation leaves out: within<br/>the threshold 1.001 played at 1.0 · #39"]
      e3 ~~~ n14 ~~~ n37 ~~~ n39
    end
    e2 --> AEG
  end

  subgraph RB["4 · Read it back"]
    direction LR
    r1["Player.GetProperties tempo,<br/>and tempo beside speed<br/>in notifications · #16"] ~~~ r2["time moves on between<br/>updates, and holds while<br/>the player buffers · #18"] ~~~ r3["presentationtime, VideoPlayer's:<br/>the position on the stream's own<br/>clock, from FFmpeg's demuxer or an<br/>add-on's INPUTSTREAM_TIMES;<br/>null when unknown · #19"]
  end

  subgraph AFTER["The callers"]
    direction LR
    k1["Kotome 1.90 plays the plain stream<br/>and calls Player.SetTempo, and<br/>pvr.kofin 23.18 has dropped<br/>inputstream.tempo"] ~~~ k2["Kofin SyncPlay has yet to follow;<br/>inputstream.tempo stays for Kodi 21<br/>and 22, and live groups wait on their<br/>add-on filling the new field"]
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
  class KE,h1,v1,w2,e1,e3 existing
  class KA,n15,n38,n16p,v2,n16,n17,n25,m1,m2,m3,e2,n14,n37,n39,r1,r2,r3 added
  class KK,q1,k1,k2 neutral
  class KEY,ASK,VID,MUS,AE,RB,AFTER row
  class ASKG,VIDG,MUSG,AEG group
```

## Status

| PR | Change | Depends on | Status |
| --- | --- | --- | --- |
| [#14](https://github.com/kontell/xbmc/pull/14) | \[AudioEngine\] Keep the resample ratio a stream asks for |  | Drafted on kontell/xbmc |
| [#15](https://github.com/kontell/xbmc/pull/15) | \[PAPlayer\] Play music at a tempo | #14 | Drafted on kontell/xbmc |
| [#16](https://github.com/kontell/xbmc/pull/16) | \[VideoPlayer\] Play at a tempo without "Sync playback to display" | #14 | Drafted on kontell/xbmc |
| [#17](https://github.com/kontell/xbmc/pull/17) | \[VideoPlayer\] Tempo from 0.5 to 5, and told from trickplay by its flag | #16 | Drafted on kontell/xbmc |
| [#18](https://github.com/kontell/xbmc/pull/18) | \[Player\] Move the play time on between the player's updates |  | Drafted on kontell/xbmc |
| [#19](https://github.com/kontell/xbmc/pull/19) | \[VideoPlayer\] Report the playing position on the stream's own clock |  | Drafted on kontell/xbmc |
| [#25](https://github.com/kontell/xbmc/pull/25) | \[VideoPlayer\] Play a realtime stream at a tempo | #17 | Drafted on kontell/xbmc |
| [#37](https://github.com/kontell/xbmc/pull/37) | \[AudioEngine\] Count the atempo filter's output through the end of each frame |  | Drafted on kontell/xbmc |
| [#38](https://github.com/kontell/xbmc/pull/38) | \[Player\] Set a tempo as a correction, which the GUI does not show | #15, #25 | Drafted on kontell/xbmc |
| [#39](https://github.com/kontell/xbmc/pull/39) | \[AudioEngine\] Keep the part of a sample the resampler's compensation leaves out |  | Drafted on kontell/xbmc |
