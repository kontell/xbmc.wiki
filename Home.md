Staging ground for the PR work on kontell/xbmc. Each page charts how a group of PRs works and ends with the status of each PR.

| Page | PRs |
| --- | --- |
| [[Plugin library integration]] | #2–#13, #42, #53 |
| [[Playback speed]] | #67–#74, #19 |
| [[Playlist restore]] | #65 |
| [[Audiobooks and podcasts]] | #23, #24, #30–#34 |
| [[Video chapters and scrubbing]] | #43 (with #11), `video/scrub-previews` |
| [[HLS streams]] | `videoplayer/hls-open-once`, `video/program-select`, `videoplayer/program-switch-position`, `videoplayer/recording-hls-start`, `videoplayer/hls-seek-to-end`, two FFmpeg patches |
| [[Home screen rows]] | #57–#62 |

PRs that belong to no series:

| PR | Change | Depends on | Status |
| --- | --- | --- | --- |
| [#26](https://github.com/kontell/xbmc/pull/26) | \[Android\]\[Darwin\]\[FreeBSD\] Return nullptr when an aligned allocation fails |  | [29990](https://github.com/xbmc/xbmc/pull/29990) |
| [#35](https://github.com/kontell/xbmc/pull/35) | \[python\] Queue a thread's Python callbacks on their own queue |  | [Merged upstream](https://github.com/xbmc/xbmc/pull/31190) |
| [#40](https://github.com/kontell/xbmc/pull/40) | \[GUI\] Hold back a refresh that arrives while a listing loads |  | Drafted on kontell/xbmc |
| [#41](https://github.com/kontell/xbmc/pull/41) | \[Android\]\[addons\] Fix truncated RAM reporting |  | [Merged upstream](https://github.com/xbmc/xbmc/pull/30114) |
| [#45](https://github.com/kontell/xbmc/pull/45) | \[GUI\] Run a widget's pending refresh when its timer refuses to start |  | Drafted on kontell/xbmc |
| [#51](https://github.com/kontell/xbmc/pull/51) | [GUI] Keep Home's library reload from dropping every widget's artwork |  | [Merged upstream](https://github.com/xbmc/xbmc/pull/30642) |
| [#52](https://github.com/kontell/xbmc/pull/52) | \[Android\] Hide the battery level on a device without a battery |  | [Merged upstream](https://github.com/xbmc/xbmc/pull/30713) |
| [#54](https://github.com/kontell/xbmc/pull/54) | \[PlayListPlayer\] Don't stop an item that replaced the playlist's |  | Drafted on kontell/xbmc |
| [#55](https://github.com/kontell/xbmc/pull/55) | \[Android\] Package pycryptodome's modules by the names it loads them by |  | [Merged upstream](https://github.com/xbmc/xbmc/pull/30907) |
| [#56](https://github.com/kontell/xbmc/pull/56) | \[Dialogs\] Keep the native keyboard dialog open until its thread is done |  | [Merged upstream](https://github.com/xbmc/xbmc/pull/30949) |
| [#63](https://github.com/kontell/xbmc/pull/63) | \[Android\]\[MediaCodec\] Drop pictures when the player falls behind |  | Drafted on kontell/xbmc |
| [#64](https://github.com/kontell/xbmc/pull/64) | \[Android\] Keep the process in the foreground while Kodi shuts down |  | Drafted on kontell/xbmc |
| [#66](https://github.com/kontell/xbmc/pull/66) | \[Android][MediaCodec] Keep the decoder fed when the renderer runs short |  | Drafted on kontell/xbmc |
