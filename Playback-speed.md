Kodi's own tempo plays video only, and only with **Sync playback to display** on, so Kofin's SyncPlay, Kotome and pvr.kofin take their speed from the [inputstream.tempo](https://github.com/kontell/inputstream.tempo) add-on instead. PRs #14–#19 and #25 give both of Kodi's players a tempo with the display clock off, and add the readouts a controller needs.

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
    subgraph V1["Video, with Sync playback to display on"]
      direction LR
      a1["The viewer, or a caller:<br/>Player.SetTempo<br/>PlayerControl(Tempo…)<br/>OSD play speed"] --> a2["The clock runs<br/>at the tempo"]
      a2 --> a3["The sync servo resamples<br/>the audio to the clock"]
      subgraph V1R[" "]
        direction TB
        a4["Plays at 0.75–1.55×,<br/>or up to 2× with maxtempo"]
        g1["No passthrough"]
        g2["A rate error up to 4 % where<br/>the panel's refresh is not<br/>a multiple of the frame rate"]
        a4 ~~~ g1 ~~~ g2
      end
      a3 --> V1R
    end

    subgraph V2["Video, with Sync playback to display off (the default)"]
      direction LR
      b1["A clock at the tempo"] --> b2["The sync servo sets the audio's<br/>resample ratio back to 1.0<br/>on every pass"]
      b2 --> b3["The audio plays at 1×<br/>and drags the clock back"]
      b3 --> b4["So CanTempo() follows the setting,<br/>and the OSD hides the control"]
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
      e1["Kofin, Kotome or pvr.kofin<br/>sets inputstream.tempo, tempo<br/>and tempo_file on the item"] --> e2["Kodi opens the stream<br/>through the inputstream API"]
      e2 --> e3["The add-on demuxes, runs<br/>the audio through atempo<br/>and re-stamps every packet<br/>at the output rate"]
      e3 --> e4["Kodi plays it at 1×"]
    end

    subgraph P2["Change the rate"]
      direction LR
      f1["The caller writes<br/>the tempo file"] --> f2["The add-on polls it every 250 ms<br/>and applies it at the demux head"]
      f2 --> f3["The add-on writes &lt;tempo_file&gt;.state:<br/>tempo, source_ms, player_ms"]
      f3 --> f4["Kofin SyncPlay confirms the rate,<br/>and places a live group<br/>on source_ms"]
    end

    subgraph P3["What it costs"]
      direction LR
      g3["Every audio track<br/>becomes PCM:<br/>no passthrough"] ~~~ g4["Dolby Vision<br/>signalling lost<br/>on Android"] ~~~ g5["A held rate re-detects<br/>the frame rate:<br/>a renderer rebuild"] ~~~ g6["PAPlayer seeking<br/>needs xbmc#28179,<br/>closed unmerged"]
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
    q1["The viewer, Kofin SyncPlay,<br/>Kotome"]
    subgraph ASKG[" "]
      direction TB
      h1["Player.SetTempo<br/>PlayerControl(Tempo…)<br/>the video OSD's play speed"]
      n15["A play speed button<br/>in the music OSD; alt+left/right<br/>in the music windows · #15"]
      h1 ~~~ n15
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
      n16["CanTempo() is true;<br/>passthrough is off while<br/>a tempo is asked for · #16"]
      n17["0.5–5×, capped by maxtempo;<br/>a tempo is told from trickplay<br/>by its flag · #17"]
      n25["Realtime streams too, back to 1×<br/>at the live edge · #25"]
      n16 ~~~ n17 ~~~ n25
    end
    v2 --- VIDG
  end

  subgraph MUS["2 · PAPlayer"]
    direction LR
    m1["SetTempo: 1/tempo on the playing<br/>stream and the one prepared<br/>for the next track · #15"] --> m2["Position and bookmark<br/>scaled by the tempo · #15"]
  end

  subgraph AE["3 · AudioEngine"]
    direction LR
    e1["IAEStream::SetResampleRatio"] --> e2["The requested ratio is kept<br/>through the sync servo, a flush<br/>and a re-configure; sync is<br/>measured in the stream's time · #14"]
    subgraph AEG[" "]
      direction TB
      e3["The resampler within the atempo<br/>threshold, pitch-corrected atempo<br/>beyond it"]
      n14["atempo's range is 0.5–100 · #14"]
      e3 ~~~ n14
    end
    e2 --> AEG
  end

  subgraph RB["4 · Read it back"]
    direction LR
    r1["Player.GetProperties tempo,<br/>and tempo beside speed<br/>in notifications · #16"] ~~~ r2["time moves on<br/>between updates · #18"] ~~~ r3["presentationtime: the position<br/>on the stream's own clock,<br/>from the demuxer or<br/>INPUTSTREAM_TIMES · #19"]
  end

  subgraph AFTER["The callers"]
    direction LR
    k1["Kofin SyncPlay and Kotome<br/>play the plain stream and<br/>call Player.SetTempo"] ~~~ k2["inputstream.tempo stays for<br/>Kodi 21 and 22, and for live<br/>groups until their add-on<br/>fills the new field"]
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
  class KA,n15,v2,n16,n17,n25,m1,m2,e2,n14,r1,r2,r3 added
  class KK,q1,k1,k2 neutral
  class KEY,ASK,VID,MUS,AE,RB,AFTER row
  class ASKG,VIDG,AEG group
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
