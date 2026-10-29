Kodi's video player takes a video's chapters only from the stream. A video an add-on streams usually carries none, though its source knows them: YouTube lists each video's chapters with a title, a start and an image, and media servers keep them per item. #43 lets an add-on set them on the item it plays, and with #11 ([[Plugin library integration]]) their images show in the chapter list. A patch to plugin.video.youtube 7.4.4 uses both.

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

## With #43 and #11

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

## The YouTube side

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

## Status

| PR | Change | Depends on | Status |
| --- | --- | --- | --- |
| [#43](https://github.com/kontell/xbmc/pull/43) | \[Video\] Chapters from the item |  | Drafted on kontell/xbmc |
| [#11](https://github.com/kontell/xbmc/pull/11) | \[Video\] Show a video's chapter art in the chapter list |  | Drafted on kontell/xbmc |
