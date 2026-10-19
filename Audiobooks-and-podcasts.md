Kodi's music player can play an audiobook or a podcast episode, but cannot yet carry one: a row shows no progress, a resume point loses its fraction and plays the file's opening first, there are no chapters, and a long book overflows the frame count. So [Kotome](https://github.com/kontell/plugin.audio.kotome) 1.1, the Audiobookshelf client for stock Kodi, plays books as video. #23, #24 and #30–#34 make the music player fit for them. Kotome 1.90, a prerelease for the consolidated Kodi 23 build, plays books in the music player with them, beside core tempo ([[Playback speed]]) and [[Playlist restore]].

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

  subgraph R1["A book or a podcast episode in the music player"]
    direction LR
    a1["A plugin row tagged<br/>as music"] --> a3["StartPercent on the<br/>resolved item places it"]
    a3 --> a2["PAPlayer opens the<br/>file and seeks to it"]
    a2 --> a4["Kodi's chapter list,<br/>Next and Previous"]
  end

  subgraph R2["Where it falls short"]
    direction LR
    g1["No resume point on<br/>a song: no progress<br/>on the row"] ~~~ g2["asDouble() reads #quot;95.5#quot;<br/>as 95: up to 28 minutes<br/>off in a 46-hour book"] ~~~ g3["The stream fills from<br/>the file's start: the<br/>opening plays first"] ~~~ g4["Past 13.5 hours<br/>at 44.1 kHz, the frame<br/>count overflows"]
  end

  subgraph R3["Chapters"]
    direction LR
    g5["PAPlayer has none, from<br/>the item or the file"] ~~~ g6["Next and Previous<br/>move through the playlist"] ~~~ g7["The music OSD<br/>shows none"]
  end

  subgraph R4["So Kotome 1.1 plays books as video"]
    direction LR
    k1["Video-tagged rows,<br/>so VideoPlayer plays them"] --> k2["inputstream.tempo<br/>for the speed"]
    subgraph KG4[" "]
      direction TB
      k3["Resume from ResumeTime;<br/>the file's own chapters"]
      g8["One file per book:<br/>a book in several files<br/>plays only its first"]
      k3 ~~~ g8
    end
    k2 --> KG4
  end

  KEY ~~~ R1
  R1 --> R2 --> R3
  R3 ~~~ R4

  classDef existing fill:#d0ebff,stroke:#1971c2,color:#0b2545
  classDef gap fill:#fff5f5,stroke:#e03131,stroke-dasharray:4 3,color:#5c0f0f
  classDef neutral fill:#f1f3f5,stroke:#868e96,color:#212529
  classDef row fill:none,stroke:#adb5bd,color:#868e96
  class KE,a2,a3,a4,k3 existing
  class KG,g1,g2,g3,g4,g5,g6,g7,g8 gap
  class KK,a1,k1,k2 neutral
  class KEY,R1,R2,R3,R4 row
  classDef group fill:none,stroke:none
  class KG4 group
```

## With #23, #24 and #30–#34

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

  subgraph R1["1 · The listing"]
    direction LR
    a1["A plugin row tagged<br/>as music"] --> n24["InfoTagMusic.setResumePoint():<br/>the row draws its progress,<br/>and Estuary's song rows<br/>get a progress bar · #24"]
  end

  subgraph R2["2 · Resume and play"]
    direction LR
    subgraph BG[" "]
      direction TB
      b1["StartPercent on the<br/>resolved item"]
      n31["InfoTagMusic.setChapters()<br/>on each file's playback item:<br/>(start, end, title) in seconds<br/>on that file's clock · #31"]
      b1 ~~~ n31
    end
    BG --> n34["asDouble() reads<br/>a string as a double:<br/>the fraction stays · #34"]
    n34 --> n23["PAPlayer seeks to the<br/>resume point before<br/>filling the stream · #23"]
    n23 --> n33["Frame counts in 64 bits:<br/>books past 13.5 hours · #33"]
  end

  subgraph R3["3 · Chapters in PAPlayer · #30"]
    direction LR
    c1["The item's chapters, or else<br/>the file's: those of the file<br/>playing, and none when<br/>fewer than two"] --> c2["Player.Chapter, ChapterName,<br/>the seek bar's markers and<br/>the chapter list"]
    subgraph CG[" "]
      direction TB
      c3["On a stream that can seek,<br/>Next and Previous step by<br/>chapter in the visualisation<br/>window and the music OSD,<br/>then on to the next file"]
      c4["Player.GetChapters<br/>answers for audio"]
      c3 ~~~ c4
    end
    c2 --- CG
  end

  subgraph R4["4 · Estuary · #32"]
    direction LR
    d1["A chapters button<br/>in the music OSD"] ~~~ d2["The chapter under the<br/>album, and before the<br/>playlist position"] ~~~ d3["The chapter list over<br/>audio, with the focus<br/>on the list"]
  end

  subgraph R5["Kotome 1.90 prerelease, on the consolidated Kodi 23 build"]
    direction LR
    k1["A plugin item per file. Queued<br/>in the music playlist, they play<br/>on gaplessly at the tempo<br/>(crossfade off); otherwise the<br/>service starts each next file"] ~~~ k4["Its own chapter list<br/>spans the whole book,<br/>across its files"]
    subgraph KG5[" "]
      direction TB
      k2["Speed: #14, #15, #17<br/>(Playback speed page)"] ~~~ k3["Restore: #20<br/>(Playlist restore page)"]
    end
    k4 ~~~ KG5
  end

  KEY ~~~ R1
  R1 --> R2 --> R3 --> R4
  R4 ~~~ R5

  classDef existing fill:#d0ebff,stroke:#1971c2,color:#0b2545
  classDef added fill:#ffe8cc,stroke:#e8590c,color:#3d1d00
  classDef neutral fill:#f1f3f5,stroke:#868e96,color:#212529
  classDef row fill:none,stroke:#adb5bd,color:#868e96
  classDef group fill:none,stroke:none
  class KE,b1,c2 existing
  class KA,n24,n31,n34,n23,n33,c1,c3,c4,d1,d2,d3 added
  class KK,a1,k1,k2,k3,k4 neutral
  class KEY,R1,R2,R3,R4,R5 row
  class BG,CG,KG5 group
```

## Status

| PR | Change | Depends on | Status |
| --- | --- | --- | --- |
| [#23](https://github.com/kontell/xbmc/pull/23) | \[PAPlayer\] Seek to a resume point before filling the stream |  | Drafted on kontell/xbmc |
| [#24](https://github.com/kontell/xbmc/pull/24) | \[Music\] Give a song a resume point |  | Drafted on kontell/xbmc |
| [#30](https://github.com/kontell/xbmc/pull/30) | \[PAPlayer\] Chapters, from the item and from the file |  | Drafted on kontell/xbmc |
| [#31](https://github.com/kontell/xbmc/pull/31) | \[Python\] InfoTagMusic.setChapters() | #30 | Drafted on kontell/xbmc |
| [#32](https://github.com/kontell/xbmc/pull/32) | \[Estuary\] Chapters in the music OSD | #30 | Drafted on kontell/xbmc |
| [#33](https://github.com/kontell/xbmc/pull/33) | \[PAPlayer\] Count a track's frames in 64 bits |  | Drafted on kontell/xbmc |
| [#34](https://github.com/kontell/xbmc/pull/34) | \[Variant\] Read a string as a double in asDouble() |  | Drafted on kontell/xbmc |
