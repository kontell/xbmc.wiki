Kodi's video player takes a video's chapters only from the stream, and shows nothing of where a seek will land. A video an add-on streams usually carries no chapters, though its source knows them, and media servers and YouTube keep preview thumbnails for scrubbing that Kodi had no way to use. #43 lets an add-on set a video's chapters on the item it plays, and with #11 ([[Plugin library integration]]) their images show in the chapter list; `video/scrub-previews` lets it set preview thumbnails too, which a scrub dialog opened from the video OSD steps through, a press at a time or faster the longer a key is held. plugin.video.kofin hands over Jellyfin's trickplay tiles, and a patch to plugin.video.youtube 7.4.4 hands over YouTube's chapters and storyboards.

Three things are called trickplay or scrubbing elsewhere, so the terms here: **Jellyfin trickplay** is its set of preview thumbnails, tiled into JPEGs every 10 s; **Kodi trickplay** is fast forward and rewind, 2× to 32×; **scrub previews** are what this page adds, the thumbnails and the dialog that steps through them.

## Chapters

### Today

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
    KE["Existing Kodi interface"] ~~~ KG["What it cannot do"] ~~~ KK["Add-on"]
  end

  subgraph R1["Where VideoPlayer's chapters come from"]
    direction LR
    subgraph SG[" "]
      direction TB
      s1["The file's container,<br/>through the demuxer"]
      s2["An input stream:<br/>inputstream.adaptive<br/>reports DASH periods"]
      s1 ~~~ s2
    end
    SG --> p1["Player.Chapter, ChapterName,<br/>the seek bar's markers,<br/>Player.GetChapters,<br/>next and previous"]
    p1 --> p2["The chapter list: a frame<br/>extracted at each chapter,<br/>from a local or LAN file"]
  end

  subgraph R2["Where it falls short"]
    direction LR
    g1["A stream over HTTP<br/>usually has no chapters"] ~~~ g2["An add-on has no way<br/>to hand them over"] ~~~ g3["No frames from<br/>an internet stream"]
  end

  subgraph R3["DASH periods as chapters, on inputstream.adaptive"]
    direction LR
    k1["A manifest written with<br/>a period per chapter<br/>(tried with YouTube's)"] --> g4["A period holds whole<br/>segments, and audio and<br/>video end apart: the picture<br/>froze for about 5 s at a<br/>boundary (22.3.21)"]
    g4 ~~~ g5["WebM (VP9, Opus):<br/>periods are not split<br/>at all"]
  end

  KEY ~~~ R1
  R1 --> R2
  R2 ~~~ R3

  classDef existing fill:#d0ebff,stroke:#1971c2,color:#0b2545
  classDef gap fill:#fff5f5,stroke:#e03131,stroke-dasharray:4 3,color:#5c0f0f
  classDef neutral fill:#f1f3f5,stroke:#868e96,color:#212529
  classDef row fill:none,stroke:#adb5bd,color:#868e96
  classDef group fill:none,stroke:none
  class KE,s1,s2,p1,p2 existing
  class KG,g1,g2,g3,g4,g5 gap
  class KK,k1 neutral
  class KEY,R1,R2,R3 row
  class SG group
```

### With #43 and #11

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
    KE["Existing Kodi interface"] ~~~ KA["Added or changed by #n"] ~~~ KK["Add-on"]
  end

  subgraph R1["1 · The add-on resolves the item"]
    direction LR
    a1["setResolvedUrl()<br/>with a ListItem"] --> n43a["InfoTagVideo.setChapters():<br/>(start, end, title) in seconds,<br/>kept in order of the starts · #43"]
    n43a ~~~ n11a["chapter1 … chapterN art<br/>with setArt() · #11"]
  end

  subgraph R2["2 · Into the player · #43"]
    direction LR
    b1["CVideoInfoTag carries them;<br/>Merge() takes them from<br/>the resolved item"] --> b2["VideoPlayer plays them in<br/>place of the stream's, from<br/>the file or an input stream"]
    b2 --> b3["Through the EDL handling;<br/>a chapter is sought by its<br/>time (inputstream.adaptive:<br/>PosTime)"]
  end

  subgraph R3["3 · Where they show"]
    direction LR
    c1["Player.Chapter, ChapterName,<br/>the seek bar's markers,<br/>Player.GetChapters,<br/>next and previous"]
    subgraph CG[" "]
      direction TB
      n11b["The chapter list: the item's<br/>chapterN art as each<br/>chapter's image · #11"]
      n43b["No frame extracted for<br/>the add-on's chapters · #43"]
      n11b ~~~ n43b
    end
    c1 --- CG
  end

  KEY ~~~ R1
  R1 --> R2 --> R3

  classDef existing fill:#d0ebff,stroke:#1971c2,color:#0b2545
  classDef added fill:#ffe8cc,stroke:#e8590c,color:#3d1d00
  classDef neutral fill:#f1f3f5,stroke:#868e96,color:#212529
  classDef row fill:none,stroke:#adb5bd,color:#868e96
  classDef group fill:none,stroke:none
  class KE,a1,c1 existing
  class KA,n43a,n11a,b1,b2,b3,n11b,n43b added
  class KK neutral
  class KEY,R1,R2,R3 row
  class CG group
```

### The YouTube side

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
    KE["Existing Kodi interface"] ~~~ KA["Added or changed by #n"] ~~~ KK["Add-on"] ~~~ KY["YouTube"]
  end

  subgraph R1["plugin.video.youtube 7.4.4 with the chapters patch, playing a video"]
    direction LR
    y0["Only for a video, not live,<br/>on a Kodi with setChapters()"] --> y1["One more InnerTube next<br/>request as the web client,<br/>after the player request"]
    y1 --> y2["The player bar's chapters:<br/>title, timeRangeStartMillis,<br/>a signed image (336×188)"]
  end

  subgraph R2["The item it resolves"]
    direction LR
    y3["setChapters(), each ending<br/>where the next starts,<br/>the last at the duration · #43"] ~~~ y4["chapterN art: the<br/>signed image URL · #11"]
  end

  KEY ~~~ R1
  R1 --> R2

  classDef existing fill:#d0ebff,stroke:#1971c2,color:#0b2545
  classDef added fill:#ffe8cc,stroke:#e8590c,color:#3d1d00
  classDef neutral fill:#f1f3f5,stroke:#868e96,color:#212529
  classDef youtube fill:#e5dbff,stroke:#7048e8,color:#1c0f45
  classDef row fill:none,stroke:#adb5bd,color:#868e96
  class KE existing
  class KA,y3,y4 added
  class KK,y0 neutral
  class KY,y1,y2 youtube
  class KEY,R1,R2 row
```

## Scrubbing

### Today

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
    KE["Existing Kodi interface"] ~~~ KG["What it cannot do"] ~~~ KK["Add-on"]
  end

  subgraph R1["How a position is chosen in VideoPlayer"]
    direction LR
    s1["Left and right: the seek-step<br/>ladder, 10 s, 30 s, 1 m, 3 m…<br/>a rung a press, seeking 750 ms<br/>after the last"] ~~~ s2["The OSD slider, a joystick<br/>axis, the mouse wheel:<br/>a position, or a rate from<br/>the axis"] ~~~ s3["Fast forward and rewind,<br/>Kodi's trickplay: 2× to 32×,<br/>a keyframe at a time"]
  end

  subgraph R2["Where it falls short"]
    direction LR
    g1["No picture of where a seek<br/>will land: the seek bar<br/>shows times"] ~~~ g2["A stream over HTTP seeks<br/>by keyframe over the network,<br/>so fast forward stalls"] ~~~ g3["An add-on has no way to hand<br/>over the thumbnails its source<br/>keeps: Jellyfin's trickplay,<br/>YouTube's storyboards"]
  end

  KEY ~~~ R1
  R1 --> R2

  classDef existing fill:#d0ebff,stroke:#1971c2,color:#0b2545
  classDef gap fill:#fff5f5,stroke:#e03131,stroke-dasharray:4 3,color:#5c0f0f
  classDef neutral fill:#f1f3f5,stroke:#868e96,color:#212529
  classDef row fill:none,stroke:#adb5bd,color:#868e96
  class KE,s1,s2,s3 existing
  class KG,g1,g2,g3 gap
  class KK neutral
  class KEY,R1,R2 row
```

### With video/scrub-previews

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
    KE["Existing Kodi interface"] ~~~ KA["Added or changed"] ~~~ KK["Add-on"]
  end

  subgraph R1["1 · The add-on resolves the item"]
    direction LR
    a1["setResolvedUrl()<br/>with a ListItem"] --> n1["InfoTagVideo.setScrubPreviews():<br/>interval, thumbnail size,<br/>columns × rows to a tile,<br/>the count, the tiles in order"]
  end

  subgraph R2["2 · Into the item"]
    direction LR
    b1["CVideoInfoTag carries them;<br/>Merge() takes them from the<br/>resolved item; nothing stored"] --> b2["Player.HasScrubPreviews:<br/>the scrub button on the left<br/>of the video OSD"]
  end

  subgraph R3["3 · The scrub dialog"]
    direction LR
    subgraph CG[" "]
      direction TB
      c1["A strip of the thumbnails across<br/>the screen, chapter-image sized,<br/>the position's in the middle"]
      c2["A press moves one thumbnail.<br/>A hold glides from 1.5 a second,<br/>doubling every 1.5 s up to a<br/>setting, 18 by default; release<br/>settles on the nearest"]
      c3["Select or a click seeks to it,<br/>Back leaves the position alone;<br/>playback runs on beneath"]
      c4["A tile is one texture, loaded<br/>whole and uncached; each item<br/>draws its cell as a region, and<br/>the tiles either side are prefetched"]
      c1 ~~~ c2 ~~~ c3 ~~~ c4
    end
  end

  subgraph R4["The callers"]
    direction LR
    k1["Kofin: the item's Trickplay set<br/>for the source played, the<br/>sharpest width up to 480, tile<br/>URLs carrying the token"] ~~~ k2["plugin.video.youtube: the player<br/>response's storyboard levels,<br/>the sharpest up to 320 wide,<br/>signed tile URLs"]
  end

  KEY ~~~ R1
  R1 --> R2 --> R3
  R3 ~~~ R4

  classDef existing fill:#d0ebff,stroke:#1971c2,color:#0b2545
  classDef added fill:#ffe8cc,stroke:#e8590c,color:#3d1d00
  classDef neutral fill:#f1f3f5,stroke:#868e96,color:#212529
  classDef row fill:none,stroke:#adb5bd,color:#868e96
  classDef group fill:none,stroke:none
  class KE,a1 existing
  class KA,n1,b1,b2,c1,c2,c3 added
  class KK,k1,k2 neutral
  class KEY,R1,R2,R3,R4 row
  class CG group
```

Why a dialog of its own rather than the chapter list: chapters are a sparse, named list the player owns, with next and previous, the seek bar's markers and the chapter list; previews are a dense time-to-image map, hundreds for a film, that only the GUI needs while a position is chosen. They share the hand-over from the add-on to the item played and nothing else.

Hold-to-escalate rather than press-to-escalate, because the dialog has only left and right while it is open. The speed doubles with the time held: at a 10 s interval it runs from 15× real time up to 180× at the default top speed, *Maximum scrub speed* in Settings > Player > Videos, so a feature film crosses in about 45 s, and a tap stays a single step. The dialog moves the strip every frame, since a list's own scrolling tweens to whole items and rests between them at these speeds. A library item's tag comes back from the database before it plays and whenever the library updates it, and the previews are not stored, so they are carried across both.

## Status

| PR | Change | Depends on | Status |
| --- | --- | --- | --- |
| [#43](https://github.com/kontell/xbmc/pull/43) | \[Video\] Chapters from the item |  | Drafted on kontell/xbmc |
| [#11](https://github.com/kontell/xbmc/pull/11) | \[Video\] Show a video's chapter art in the chapter list |  | [30307](https://github.com/xbmc/xbmc/pull/30307) |
| [#44](https://github.com/kontell/xbmc/pull/44) | \[Video\] Scrub through a video by its preview thumbnails |  | Branch on kontell/xbmc |

Callers: plugin.video.kofin `feat/scrub-previews` (Jellyfin trickplay), plugin.video.youtube `chapters` (chapters and storyboards, a patch on 7.4.4).
