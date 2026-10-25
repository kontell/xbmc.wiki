Design basis documents for the PR work on kontell/xbmc, for reference in forum discussions. Each page charts how a group of PRs works and ends with the status of each PR.

| Page | PRs |
| --- | --- |
| [[Plugin library integration]] | #1–#13, #42 |
| [[Playback speed]] | #14–#19, #25, #37–#39 |
| [[Playlist restore]] | #20–#22 |
| [[Audiobooks and podcasts]] | #23, #24, #30–#34 |
| [[Invoker reuse race]] | #27–#29 |

PRs that belong to no series:

| PR | Change | Depends on | Status |
| --- | --- | --- | --- |
| [#26](https://github.com/kontell/xbmc/pull/26) | \[Android\]\[Darwin\]\[FreeBSD\] Return nullptr when an aligned allocation fails |  | [29990](https://github.com/xbmc/xbmc/pull/29990) |
| [#35](https://github.com/kontell/xbmc/pull/35) | \[python\] Queue a thread's Python callbacks on their own queue | #36 | Drafted on kontell/xbmc |
| [#36](https://github.com/kontell/xbmc/pull/36) | \[python\] Leave the callback queue alone in a handler's destructor |  | Drafted on kontell/xbmc |
| [#40](https://github.com/kontell/xbmc/pull/40) | \[GUI\] Hold back a refresh that arrives while a listing loads |  | Drafted on kontell/xbmc |
| [#41](https://github.com/kontell/xbmc/pull/41) | \[Android\]\[addons\] Fix truncated RAM reporting |  | [30114](https://github.com/xbmc/xbmc/pull/30114) |
| [#42](https://github.com/kontell/xbmc/pull/42) | \[Application] Queue the next plugin track without a busy dialog while the playing one has time |  | Drafted on kontell/xbmc |