Kodi keeps no history of music playlists: a new album replaces the playlist, a video or a stop loses the place in it, and a quit drops it. The [script.music.restore](https://github.com/kontell/script.music.restore) add-on keeps a history of them from outside. #20–#22 move it into core, where the playlist player records each playlist, and the place in it, just before it is lost.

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
    KE["Existing Kodi interface"] ~~~ KG["What it cannot do"] ~~~ KK["Add-on or skin"]
  end

  subgraph K0["What Kodi loses"]
    direction LR
    subgraph TG1[" "]
      direction TB
      t1["A new album or<br/>playlist replaces it"]
      t4["Kodi quits"]
      t1 ~~~ t4
    end
    TG1 --> t5["The tracks and the place<br/>in them are gone"]
    subgraph TG2[" "]
      direction TB
      t2["A video<br/>interrupts it"]
      t3["A stop, or the<br/>end of the list"]
      t2 ~~~ t3
    end
    TG2 --> t6["The tracks stay, but the<br/>track and the second it<br/>reached are lost"]
  end

  subgraph A0["script.music.restore records it from outside"]
    direction LR
    a1["Announcements: Playlist.OnAdd,<br/>OnRemove and OnClear,<br/>Player.OnStop, System.OnQuit"]
    subgraph AG[" "]
      direction TB
      a2["A shadow copy of the playlist,<br/>re-read once a burst of<br/>OnAdd or OnRemove settles"]
      a3["OnClear comes after the list<br/>is empty, when Kodi already<br/>answers with the new playlist"]
      a4["OnStop is held for 1.5 s, and<br/>the position is sampled once<br/>a second and reconciled"]
      a2 ~~~ a3 ~~~ a4
    end
    a1 --> AG
    AG --> a5["queues.json and<br/>a preview index"]
  end

  subgraph B0["It restores from outside"]
    direction LR
    b1["The skin's button runs<br/>the add-on's script"] --> b2["A select dialog<br/>from Python"]
    b2 --> b3["Plays two items first, then<br/>builds the rest over JSON-RPC"]
    subgraph BG[" "]
      direction TB
      b4["Rebinds Kofin and Jellyfin<br/>songs by item id: a revision<br/>cache, read-only SQLite queries<br/>by folder, paged GetSongs"]
      b5["Repairs the list and repoints<br/>plugin paths; meanwhile the<br/>recorder keeps the saved queue,<br/>not the half-built one"]
      b4 ~~~ b5
    end
    b3 --> BG
  end

  subgraph C0["What it costs"]
    direction LR
    subgraph CG1[" "]
      direction TB
      c1["3,120 lines of Python,<br/>and a service running<br/>all session"]
      c2["A Python interpreter<br/>starts for the button"]
      c1 ~~~ c2
    end
    subgraph CG2[" "]
      direction TB
      c3["While a video takes over, Kodi<br/>reports the video playlist's<br/>index: the add-on places the<br/>track by the file playing"]
      c4["A long playlist restores<br/>as a background build<br/>with repairs"]
      c3 ~~~ c4
    end
    CG1 ~~~ CG2
  end

  KEY ~~~ K0
  K0 --> A0 --> B0
  B0 ~~~ C0

  classDef existing fill:#d0ebff,stroke:#1971c2,color:#0b2545
  classDef gap fill:#fff5f5,stroke:#e03131,stroke-dasharray:4 3,color:#5c0f0f
  classDef neutral fill:#f1f3f5,stroke:#868e96,color:#212529
  classDef row fill:none,stroke:#adb5bd,color:#868e96
  classDef group fill:none,stroke:none
  class KE,a1,b2 existing
  class KG,t5,t6,c1,c2,c3,c4 gap
  class KK,t1,t2,t3,t4,a2,a3,a4,a5,b1,b3,b4,b5 neutral
  class KEY,K0,A0,B0,C0 row
  class TG1,TG2,AG,BG,CG1,CG2 group
```

## With #20–#22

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
    KE["Existing Kodi interface"] ~~~ KA["Added or changed by #n"] ~~~ KK["Add-on or skin"]
  end

  subgraph R1["1 · Record before Kodi loses the playlist or its place · #20"]
    direction LR
    subgraph HG[" "]
      direction TB
      h1["ClearPlaylist() and Clear():<br/>before the list empties"]
      h2["Reset() and SetCurrentPlaylist()<br/>while music is current:<br/>a video takes over"]
      h3["PlayNext() off the end:<br/>played through if the last<br/>track ended on its own"]
      h4["CApplication::StopPlaying()<br/>and Stop(): a stop or a quit,<br/>before the player closes"]
      h1 ~~~ h2 ~~~ h3 ~~~ h4
    end
    HG --> r1["RecordMusicPlaylist(): the tracks,<br/>the track playing and its second,<br/>once one of its items started,<br/>and not in party mode"]
    subgraph RG[" "]
      direction TB
      r2["playlisthistory.xml in the<br/>profile, newest first; a repeat<br/>of the newest is skipped"]
      r3["Keeps 20, or 5–100 in the<br/>settings; Off keeps and<br/>records none · #21"]
      r2 ~~~ r3
    end
    r1 --> RG
  end

  subgraph R2["2 · Ask for it back"]
    direction LR
    s1["Restore playlist heads<br/>Estuary's music row while<br/>Playlist.HasHistory · #22"] --> s3["Playlist.Restore · #20"]
    s3 --> s4["The select dialog with details:<br/>thumb, title, two lines"]
    s2["Perform on startup: Restore<br/>the last music playlist,<br/>offered while the history<br/>is on · #21"] --> s5["Playlist.Restore(latest) · #20"]
  end

  subgraph R3["3 · Restore · #20"]
    direction LR
    u1["GetSongsByPath,<br/>one query per folder"] --> u2["A CFileItem per track: the<br/>library song at the saved path,<br/>or the saved facts"]
    u2 --> u3["Played through: track one.<br/>Otherwise the saved track,<br/>at its second if 5 s or more"]
    subgraph UG[" "]
      direction TB
      u4["ClearPlaylist, Reset,<br/>shuffle off, Add,<br/>SetCurrentPlaylist(music),<br/>Play(position)"]
      u5["Start paused, or from<br/>the track's start · #21"]
      u4 ~~~ u5
    end
    u3 --> UG
  end

  subgraph AF["Afterwards"]
    direction LR
    k1["script.music.restore stays<br/>the answer on Kodi 21 and 22"] ~~~ k2["Core starts its own history:<br/>the add-on's is not imported"]
  end

  KEY ~~~ R1
  R1 --> R2 --> R3
  R3 ~~~ AF

  classDef existing fill:#d0ebff,stroke:#1971c2,color:#0b2545
  classDef added fill:#ffe8cc,stroke:#e8590c,color:#3d1d00
  classDef neutral fill:#f1f3f5,stroke:#868e96,color:#212529
  classDef row fill:none,stroke:#adb5bd,color:#868e96
  classDef group fill:none,stroke:none
  class KE,s4,u1,u4 existing
  class KA,h1,h2,h3,h4,r1,r2,r3,s1,s2,s3,s5,u2,u3,u5 added
  class KK,k1,k2 neutral
  class KEY,R1,R2,R3,AF row
  class HG,RG,UG group
```

## Status

| PR | Change | Depends on | Status |
| --- | --- | --- | --- |
| [#20](https://github.com/kontell/xbmc/pull/20) | \[PlayListPlayer\] Keep the music playlists playback leaves behind |  | Drafted on kontell/xbmc |
| [#21](https://github.com/kontell/xbmc/pull/21) | \[Settings\] Size the playlist history and choose how it restores | #20 | Drafted on kontell/xbmc |
| [#22](https://github.com/kontell/xbmc/pull/22) | \[Estuary\] Offer Restore playlist in the music categories row | #20 | Drafted on kontell/xbmc |

## Screenshots

<img width="1280" alt="Restore-playlist-1" src="https://github.com/user-attachments/assets/075e61c9-6847-4516-9e1e-ac87187486e3" />

<img width="1280" alt="Restore-playlist-2" src="https://github.com/user-attachments/assets/aa831461-35ff-465e-9293-09a803b10e5f" />

<img width="1280" alt="Restore-playlist-3" src="https://github.com/user-attachments/assets/f794306c-328a-4672-a0a2-c7ef7fbad64a" />




