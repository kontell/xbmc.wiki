An Android TV launcher shows rows of cards that apps keep, which Android calls channels, and a Watch Next row that every app can add to. Kodi kept two kinds of row there, and a selected card opened Kodi instead of playing. #58 makes the rows sync reliably, #59 adds rows of what was recently added, live TV and recordings, and #60 fills Watch Next and makes every card play. Watch Next comes from #61, which adds Watch next and Next episodes to Kodi's library, where skins can use them as widgets. #62 lets a skin's recordings widget leave out what has been watched, but keep what is still recording or part watched, as Estuary's now do.

## Android TV's home screen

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
    KE["Existing Kodi interface"] ~~~ KG["What it cannot do"] ~~~ KL["Launcher"]
  end

  subgraph R1["When the rows are synced, on Android 8 and later"]
    direction LR
    t1["Kodi starts, or is left, with<br/>a launcher that shows rows<br/>installed: Android TV's own<br/>or Projectivy · #57 (merged)"] --> t2["A channel job, at least<br/>10 s later and with a<br/>network, creates and<br/>removes the rows"]
    t2 --> t3["A row's programs: when<br/>the row changes in the<br/>TV provider, and every<br/>30 minutes"]
  end

  subgraph R2["What the rows hold"]
    direction LR
    c1["Suggestions: random<br/>unwatched films, and<br/>unwatched TV shows"] ~~~ c2["A row for each playlist<br/>at the top of the video,<br/>mixed and music<br/>playlists folders"]
    c2 ~~~ l1["Projectivy shows a row<br/>once it is chosen in<br/>Edit channels"]
  end

  subgraph R3["Where it falls short"]
    direction LR
    g1["A new row can stay empty<br/>for 30 minutes, and a row<br/>can list every title twice<br/>for good"] ~~~ g2["Leaving Kodi syncs the<br/>rows, not their programs"]
    g2 ~~~ g3["No live TV or recordings:<br/>a playlist can't hold<br/>TV channels"] ~~~ g4["Recently added only as<br/>a playlist of one's own,<br/>and nothing in Watch Next"]
  end

  subgraph R4["Selecting a card"]
    direction LR
    s1["The launcher sends<br/>the card's intent"] --> s2["GET_CONTENT: a film, show<br/>or episode opens its<br/>information, an album<br/>Kodi's list"]
    s2 --> g5["Android asks an app to<br/>play the selected content"]
  end

  KEY ~~~ R1
  R1 --> R2 --> R3
  R3 ~~~ R4

  classDef existing fill:#d0ebff,stroke:#1971c2,color:#0b2545
  classDef gap fill:#fff5f5,stroke:#e03131,stroke-dasharray:4 3,color:#5c0f0f
  classDef neutral fill:#f1f3f5,stroke:#868e96,color:#212529
  classDef row fill:none,stroke:#adb5bd,color:#868e96
  class KE,t1,t2,t3,c1,c2,s2 existing
  class KG,g1,g2,g3,g4,g5 gap
  class KL,l1,s1 neutral
  class KEY,R1,R2,R3,R4 row
```

### With #58 to #61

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
    KE["Existing Kodi interface"] ~~~ KA["Added or changed by #n"] ~~~ KL["Launcher"]
  end

  subgraph R1["1 · When the rows are synced · #58"]
    direction LR
    a1["Kodi starts, or is left, with<br/>a launcher that shows rows<br/>installed · #57 (merged)"] --> a2["Also when a video starts<br/>or stops, and leaving Kodi<br/>syncs the programs too · #58"]
    a2 --> a3["One job at a time: a row's<br/>programs replaced in one<br/>batch, only if changed, and<br/>kept if a list can't be<br/>read · #58"]
  end

  subgraph R2["2 · The rows · #59"]
    direction LR
    b1["Suggestions, and a row<br/>for each playlist"]
    subgraph BG[" "]
      direction TB
      b2["Recently added films and<br/>episodes, not watched · #59"]
      b3["Recently added albums · #59"]
      b4["TV channels played last, and<br/>recordings not watched · #59"]
      b2 ~~~ b3 ~~~ b4
    end
    b1 ~~~ BG
    BG ~~~ l1["Projectivy shows a row<br/>once it is chosen in<br/>Edit channels"]
  end

  subgraph R3["3 · Watch Next · #60"]
    direction LR
    w1["The ten films and episodes<br/>watched last, from the<br/>library's Watch next (#61) · #60"] ~~~ w2["Ten recordings<br/>to resume · #60"]
    w2 ~~~ w3["Gone once watched; one<br/>removed in the launcher<br/>stays away until played<br/>again · #60"] ~~~ w4["Off by default, in Services ›<br/>General, as a launcher can<br/>show Watch Next unasked,<br/>as Projectivy does · #60"]
  end

  subgraph R4["4 · Selecting a card · #60"]
    direction LR
    s1["The launcher sends<br/>the card's intent"] --> s2["VIEW: Kodi plays it, a<br/>part-watched one as its<br/>default play action says · #60"]
    subgraph SG[" "]
      direction TB
      s3["A TV show: its next<br/>episode, as #61 finds it · #60"]
      s4["A TV channel or recording:<br/>through PlayMedia, with the<br/>parental lock and the<br/>resume question · #59"]
      s5["Watch Next: resumes<br/>at once · #60"]
      s3 ~~~ s4 ~~~ s5
    end
    s2 --> SG
  end

  KEY ~~~ R1
  R1 --> R2 --> R3 --> R4

  classDef existing fill:#d0ebff,stroke:#1971c2,color:#0b2545
  classDef added fill:#ffe8cc,stroke:#e8590c,color:#3d1d00
  classDef neutral fill:#f1f3f5,stroke:#868e96,color:#212529
  classDef row fill:none,stroke:#adb5bd,color:#868e96
  classDef group fill:none,stroke:none
  class KE,a1,b1 existing
  class KA,a2,a3,b2,b3,b4,w1,w2,w3,w4,s2,s3,s4,s5 added
  class KL,l1,s1 neutral
  class KEY,R1,R2,R3,R4 row
  class BG,SG group
```

## Kodi's home screen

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
    KE["Existing Kodi interface"] ~~~ KA["Added or changed by #n"]
  end

  subgraph R1["What to watch next · #61"]
    direction LR
    n1["videodb://nextepisodes/: for<br/>each TV show in progress, its<br/>part-watched episode played<br/>last, or its first unwatched<br/>one · #61"] --> n2["videodb://watchnext/: films<br/>to resume and those<br/>episodes, the latest<br/>watched first · #61"]
    n2 --> n3["TV shows › Next episodes,<br/>Videos › Watch next, and<br/>any skin's widget · #61"]
  end

  subgraph R2["Recordings · #62"]
    direction LR
    p1["pvr://recordings/tv/active/<br/>and radio: view=flat or<br/>grouped, a client and<br/>a provider"] --> p2["unwatched=true: watched<br/>recordings left out,<br/>unless still recording<br/>or part watched, and<br/>empty folders · #62"]
  end

  subgraph R3["Estuary"]
    direction LR
    p3["Its Recent recordings<br/>widgets, TV and radio,<br/>use it · #62"]
  end

  KEY ~~~ R1
  R1 ~~~ R2
  R2 --> R3

  classDef existing fill:#d0ebff,stroke:#1971c2,color:#0b2545
  classDef added fill:#ffe8cc,stroke:#e8590c,color:#3d1d00
  classDef row fill:none,stroke:#adb5bd,color:#868e96
  class KE,p1 existing
  class KA,n1,n2,n3,p2,p3 added
  class KEY,R1,R2,R3 row
```

## Status

| PR | Change | Depends on | Status |
| --- | --- | --- | --- |
| [#57](https://github.com/kontell/xbmc/pull/57) | \[Android\] Look for a supported launcher among those installed |  | [Merged upstream](https://github.com/xbmc/xbmc/pull/30973) |
| [#58](https://github.com/kontell/xbmc/pull/58) | \[Android\] Sync the home screen channels reliably |  | [31214](https://github.com/xbmc/xbmc/pull/31214) |
| [#59](https://github.com/kontell/xbmc/pull/59) | \[Android\] Add library and PVR channels to the home screen | #58 | Drafted on kontell/xbmc |
| [#60](https://github.com/kontell/xbmc/pull/60) | \[Android\] Add programs to Watch Next | #59, #61 | Drafted on kontell/xbmc |
| [#61](https://github.com/kontell/xbmc/pull/61) | \[Video\] Add Watch next and Next episodes to the library |  | Drafted on kontell/xbmc |
| [#62](https://github.com/kontell/xbmc/pull/62) | \[PVR\]\[Estuary\] Recordings paths: Add an option to leave out watched ones |  | [31216](https://github.com/xbmc/xbmc/pull/31216) |
