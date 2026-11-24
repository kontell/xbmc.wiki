[Kofin](https://github.com/kontell/plugin.video.kofin) 0.95 syncs Jellyfin libraries into Kodi's own video and music libraries through Kodi's public interfaces alone: Kodi's scanner imports each library from Kofin's plugin folders, and JSON-RPC keeps the rows current. PRs #2–#13 add what those interfaces lack, and Kofin 0.95 is built for a Kodi that has all twelve; #42 takes the busy dialog off the preload of a plugin track, and #53 keeps a song's label in the playlist and listings when Kofin records its play.

## Kofin and Kodi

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
    KE["Existing Kodi interface"] ~~~ KA["Added or changed by #n"] ~~~ KK["Kofin, Jellyfin, unchanged Kodi"]
  end

  subgraph R0["Jellyfin → Kofin"]
    direction LR
    JF[("Jellyfin server")] -->|"changes, see the next chart"| CAT[("Kofin catalogue<br/>kofin.db")]
  end

  subgraph PASS["Kofin's sync pass, in order"]
    direction TB
    subgraph R1["1 · Remove"]
      direction LR
      K2["Remove deleted items<br/>and deselected libraries"]
      H2a["VideoLibrary.Remove*"]
      H2b["VideoLibrary.SetSourceContent<br/>clearmode: remove"]
      A3["RemoveContentForPath:<br/>one transaction, one refresh,<br/>emptied sets deleted · #3"]
      H2m["AudioLibrary.Scan of the album<br/>folder, now listed without the<br/>song; its album and artist<br/>go with their last song"]
      K2 -->|"video item"| H2a
      K2 -->|"video library"| H2b --> A3
      K2 -->|song| H2m
    end

    subgraph R3["2 · Scan changed folders, one at a time"]
      direction LR
      H3["AudioLibrary.Scan,<br/>then for video<br/>SetSourceContent<br/>on new folders and<br/>VideoLibrary.Scan"] --> C3["Kodi's scanner lists<br/>Kofin's plugin folders"]
      subgraph G3["each ListItem"]
        direction TB
        H3b["ListItem and InfoTag setters<br/>xbmcplugin.addDirectoryItems"]
        A8["InfoTagVideo<br/>.setHasVideoVersions<br/>.setIsDefaultVideoVersion · #8"]
        A9["AudioStreamDetail.setFlags<br/>SubtitleStreamDetail.setFlags · #9"]
        A13["InfoTagMusic.setDateAdded,<br/>used where the file has no date<br/>and songs are not dated<br/>by the scan · #13"]
        H3b ~~~ A8 ~~~ A9 ~~~ A13
      end
      C3 --> G3
      subgraph D3["in the databases"]
        direction TB
        DB[("MyVideos<br/>MyMusic")]
        A4["SQLite WAL, except on<br/>a network filesystem · #4"]
        A5["Case-insensitive name indexes<br/>in SQLite MyVideos: actors,<br/>studios, tags · #5"]
        A12["Episodes keep their tags,<br/>and tag rules match them · #12"]
        DB ~~~ A4 ~~~ A5 ~~~ A12
      end
      G3 --> D3
    end

    subgraph R4["3 · Read back and patch"]
      direction LR
      H4a["VideoLibrary.Get*<br/>AudioLibrary.Get*"]
      subgraph G4["patch what differs"]
        direction TB
        H4b["Set*Details · Refresh*;<br/>albums and artists before<br/>the video scan"]
        A6["VideoLibrary.SetSeasonDetails<br/>plot, where an empty plot<br/>leaves the old one · #6"]
        A12b["VideoLibrary.SetEpisodeDetails<br/>tag · #12"]
        A53["AudioLibrary.SetSongDetails<br/>leaves the labels of open<br/>listings and the playlist · #53"]
        H4b ~~~ A6 ~~~ A12b ~~~ A53
      end
      H4a --> G4
    end

    subgraph R5["4 · Remove a collection the server deleted"]
      direction LR
      A7["VideoLibrary.RemoveMovieSet · #7"]
    end

    subgraph R6["5 · Clean a movie that lost a version or extra"]
      direction LR
      H6["VideoLibrary.Clean<br/>directory: the movie's folder"]
      U6["Clean library<br/>(viewer)"]
      subgraph G6["Kodi's video clean"]
        direction TB
        H6b["check_exists:<br/>Kofin answers for each file"]
        A2["No answer is an unavailable<br/>source; the add-on's answer<br/>is final · #2"]
        A10["The clean reaches the movie's<br/>versions and extras · #10"]
        H6b ~~~ A2 ~~~ A10
      end
      H6 --> G6
      U6 --> G6
    end

    subgraph R9["6 · Bind the movie folders"]
      direction LR
      H9["VideoLibrary.SetSourceContent<br/>with noupdate, on each movie<br/>folder not yet bound"]
    end

    R1 --> R3 --> R4 --> R5 --> R6 --> R9
  end

  subgraph R7["Playback"]
    direction LR
    U7["Viewer plays<br/>a library item"] --> K7["Kofin resolves<br/>the stream"]
    Q7["PAPlayer, 5 s before a track<br/>ends: the GUI thread asks Kofin<br/>for the playlist's next track"] --> A42["The wait shows a busy dialog<br/>only once the playing track<br/>has run out · #42"]
    A42 --> K7
    K7 --> H7["setResolvedUrl with chapter#lt;n#gt;<br/>art: tagged chapters, direct<br/>play of the item's own file"]
    H7 --> A11["The chapter list shows<br/>chapter art · #11"]
  end

  subgraph R8["Play state"]
    direction LR
    H8["xbmc.Player callbacks<br/>VideoLibrary.OnUpdate"] --> K8["Kofin reports<br/>play state"]
    K8 --> JF2[("Jellyfin server")]
  end

  KEY ~~~ R0
  R0 --> PASS
  PASS ~~~ R7 ~~~ R8

  classDef existing fill:#d0ebff,stroke:#1971c2,color:#0b2545
  classDef added fill:#ffe8cc,stroke:#e8590c,color:#3d1d00
  classDef neutral fill:#f1f3f5,stroke:#868e96,color:#212529
  classDef row fill:none,stroke:#adb5bd,color:#868e96
  classDef group fill:none,stroke:#adb5bd,stroke-dasharray:3 3,color:#868e96
  class KE,H2a,H2b,H2m,H3,H3b,H4a,H4b,H6,H6b,H7,H8,H9,Q7 existing
  class KA,A2,A3,A4,A5,A6,A7,A8,A9,A10,A11,A12,A12b,A13,A42,A53 added
  class KK,JF,JF2,CAT,K2,K7,K8,C3,DB,U6,U7 neutral
  class KEY,R0,PASS,R1,R3,R4,R5,R6,R9,R7,R8 row
  class G3,D3,G4,G6 group
```

## Kofin and Jellyfin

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
    KJ["Jellyfin endpoint"] ~~~ KE["Existing Kodi interface"] ~~~ KK["Kofin"]
  end

  subgraph L0["Login"]
    direction LR
    L1["Discovery<br/>UDP 7359"] --> L2["GET /System/Info/Public"]
    L2 --> L3["Quick Connect, or<br/>POST /Users/AuthenticateByName"]
    L3 --> L4["The token authorizes<br/>every request; the server<br/>and user ids name<br/>the catalogue"]
  end

  subgraph IN["Into the catalogue, which the sync pass applies to Kodi"]
    direction TB
    subgraph E0["Complete listing"]
      direction LR
      E1["First sync, a newly selected library,<br/>Update or Repair library,<br/>a catch-up past the feed's retention,<br/>every fullUpdateInterval days if set"] --> E3["GET /UserViews<br/>GET /Items per library and kind<br/>paged · SpecialFeatures<br/>collection members"]
      E3 --> E4["Publish in one<br/>transaction; what a<br/>completed listing left<br/>out is tombstoned"]
      E4 --> E5[("catalogue<br/>kofin.db")]
    end

    subgraph W0["Live changes"]
      direction LR
      W1["Websocket<br/>/socket"] --> W2["LibraryChanged"]
      W1 --> W3["UserDataChanged"]
      W2 -->|"added, updated"| W4["GET /Items?Ids=…"]
      W2 -->|removed| W5["Tombstone"]
      W3 --> W6["Merged into<br/>the stored item"]
      W4 & W5 & W6 --> W7[("catalogue<br/>kofin.db")]
    end

    subgraph C0["Catch-up"]
      direction LR
      C1["At start, every 30 min,<br/>on reconnect or wake"]
      subgraph CF["a queue plugin's feed"]
        direction TB
        C2["GET /Kofin/SyncQueue?since=…<br/>Kofin Sync Queue plugin"]
        C3["KodiSyncQueue GetItems"]
        C2 ~~~ C3
      end
      C1 --> CF
      CF --> C4["Removed: tombstone<br/>Changed: GET /Items?Ids=…<br/>User data: merged"]
      C1 --> C6["No queue plugin:<br/>GET /Items?<br/>MinDateLastSaved=…<br/>per library, what changed;<br/>a deletion goes unseen"]
      C4 & C6 --> C5[("catalogue<br/>kofin.db")]
    end

    E0 ~~~ W0 ~~~ C0
  end

  subgraph OUT["Back to Jellyfin"]
    direction TB
    subgraph U0["Play state edited in Kodi"]
      direction LR
      U1["Mark as watched,<br/>Reset resume<br/>VideoLibrary.OnUpdate"] --> U3["Outbox"]
      U2["The pass's readback<br/>finds a viewer's change"] --> U3
      U3 --> U4["POST /UserItems/{id}/UserData<br/>then GET /Items/{id}"]
      U4 --> U6[("catalogue<br/>kofin.db")]
    end

    subgraph P0["Playback"]
      direction LR
      P1["Kodi plays a library item<br/>plugin://…?mode=play"] --> P2["GET /Items/{id}<br/>POST /Items/{id}/PlaybackInfo"]
      subgraph PS["what Kofin hands Kodi"]
        direction TB
        P3["Direct: /Videos or /Audio/{id}/stream<br/>Transcode: the TranscodingUrl"]
        P4["Subtitles from their DeliveryUrl<br/>GET /MediaSegments/{id}"]
        P3 ~~~ P4
      end
      P2 --> PS
      PS --> P5["setResolvedUrl"]
    end

    subgraph R0["While it plays"]
      direction LR
      P6["POST /Sessions/Playing<br/>Progress every 10 s · Stopped"] --> P7["The server's UserDataChanged<br/>comes back as a live change"]
    end

    U0 ~~~ P0 ~~~ R0
  end

  subgraph A0["Artwork"]
    direction LR
    A1["Image tags<br/>in the catalogue"] --> A2["ListItem art<br/>/Items/{id}/Images/{type}?tag=…<br/>chapter#lt;n#gt;: /Items/{id}/Images/Chapter/{n−1}"]
    A2 --> A3["Kodi fetches each image<br/>from Jellyfin itself"]
  end

  KEY ~~~ L0 --> IN --> OUT ~~~ A0

  classDef jellyfin fill:#e5dbff,stroke:#7048e8,color:#1e0b4d
  classDef existing fill:#d0ebff,stroke:#1971c2,color:#0b2545
  classDef neutral fill:#f1f3f5,stroke:#868e96,color:#212529
  classDef row fill:none,stroke:#adb5bd,color:#868e96
  classDef group fill:none,stroke:#adb5bd,stroke-dasharray:3 3,color:#868e96
  class KJ,L1,L2,L3,E3,W1,W2,W3,W4,C2,C3,C6,U4,P2,P3,P4,P6,A3 jellyfin
  class KE,U1,P1,P5,A2 existing
  class KK,L4,E1,E4,E5,W5,W6,W7,C1,C4,C5,U2,U3,U6,P7,A1 neutral
  class KEY,L0,IN,E0,W0,C0,OUT,U0,P0,R0,A0 row
  class CF,PS group
```

## Status

| PR | Change | Depends on | Status |
| --- | --- | --- | --- |
| [#2](https://github.com/kontell/xbmc/pull/2) | \[Video\]\[Database\] Clean a plugin's items by its add-on, not its source |  | Drafted on kontell/xbmc |
| [#3](https://github.com/kontell/xbmc/pull/3) | \[Video\]\[Database\] Remove a path's content as one transaction |  | Drafted on kontell/xbmc |
| [#4](https://github.com/kontell/xbmc/pull/4) | \[Database\] Use write-ahead logging for SQLite databases |  | Drafted on kontell/xbmc |
| [#5](https://github.com/kontell/xbmc/pull/5) | \[Video\]\[Database\] Index names for case-insensitive lookups |  | Drafted on kontell/xbmc |
| [#6](https://github.com/kontell/xbmc/pull/6) | \[JSON-RPC\] Set and read a season's plot |  | Drafted on kontell/xbmc |
| [#7](https://github.com/kontell/xbmc/pull/7) | \[JSON-RPC\] Add VideoLibrary.RemoveMovieSet |  | Drafted on kontell/xbmc |
| [#8](https://github.com/kontell/xbmc/pull/8) | \[Python\] Mark an InfoTagVideo as a version of its movie |  | Drafted on kontell/xbmc |
| [#9](https://github.com/kontell/xbmc/pull/9) | \[Python\] Give AudioStreamDetail and SubtitleStreamDetail flags |  | Drafted on kontell/xbmc |
| [#10](https://github.com/kontell/xbmc/pull/10) | \[Video\]\[Database\] Clean a movie's versions and extras with the movie | #2 | Drafted on kontell/xbmc |
| [#11](https://github.com/kontell/xbmc/pull/11) | \[Video\] Show a video's chapter art in the chapter list |  | [30307](https://github.com/xbmc/xbmc/pull/30307) |
| [#12](https://github.com/kontell/xbmc/pull/12) | \[Video\]\[Database\] Give episodes tags |  | Drafted on kontell/xbmc |
| [#13](https://github.com/kontell/xbmc/pull/13) | \[Music\] Keep a plugin song's date added |  | Drafted on kontell/xbmc |
| [#42](https://github.com/kontell/xbmc/pull/42) | \[Application\] Queue the next plugin track without a busy dialog while the playing one has time |  | Drafted on kontell/xbmc |
| [#53](https://github.com/kontell/xbmc/pull/53) | \[JSON-RPC\]\[AudioLibrary\] Keep listing labels when SetSongDetails updates a song |  | Drafted on kontell/xbmc |
