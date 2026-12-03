Design basis documents for the PR work on kontell/xbmc, for reference in forum discussions. Each page charts how a group of PRs works and ends with the status of each PR.

| Page | PRs |
| --- | --- |
| [[Plugin library integration]] | #2–#13, #42, #53 |
| [[Playback speed]] | #14–#19, #25, #38 |
| [[Playlist restore]] | #20–#22 |
| [[Audiobooks and podcasts]] | #23, #24, #30–#34 |
| [[Video chapters and scrubbing]] | #43 (with #11), `video/scrub-previews` |
| [[HLS streams]] | `videoplayer/hls-open-once`, `video/program-select`, `videoplayer/program-switch-position`, `videoplayer/recording-hls-start`, `videoplayer/hls-seek-to-end`, two FFmpeg patches |
| [[Home screen rows]] | #57–#62 |

PRs that belong to no series:

| PR | Change | Depends on | Status |
| --- | --- | --- | --- |
| [#26](https://github.com/kontell/xbmc/pull/26) | \[Android\]\[Darwin\]\[FreeBSD\] Return nullptr when an aligned allocation fails |  | [29990](https://github.com/xbmc/xbmc/pull/29990) |
| [#35](https://github.com/kontell/xbmc/pull/35) | \[python\] Queue a thread's Python callbacks on their own queue | #36 | Drafted on kontell/xbmc |
| [#36](https://github.com/kontell/xbmc/pull/36) | \[python\] Leave the callback queue alone in a handler's destructor |  | Drafted on kontell/xbmc |
| [#40](https://github.com/kontell/xbmc/pull/40) | \[GUI\] Hold back a refresh that arrives while a listing loads |  | Drafted on kontell/xbmc |
| [#41](https://github.com/kontell/xbmc/pull/41) | \[Android\]\[addons\] Fix truncated RAM reporting |  | [Merged upstream](https://github.com/xbmc/xbmc/pull/30114) |
| [#51](https://github.com/kontell/xbmc/pull/51) | [GUI] Keep Home's library reload from dropping every widget's artwork |  | [30642](https://github.com/xbmc/xbmc/pull/30642) |
| [#52](https://github.com/kontell/xbmc/pull/52) | \[Android\] Hide the battery level on a device without a battery |  | [30713](https://github.com/xbmc/xbmc/pull/30713) |
| [#55](https://github.com/kontell/xbmc/pull/55) | \[Android\] Package pycryptodome's modules by the names it loads them by |  | [Merged upstream](https://github.com/xbmc/xbmc/pull/30907) |
| [#56](https://github.com/kontell/xbmc/pull/56) | \[Dialogs\] Keep the native keyboard dialog open until its thread is done |  | [Merged upstream](https://github.com/xbmc/xbmc/pull/30949) |