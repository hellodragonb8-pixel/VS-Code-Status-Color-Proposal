# VS Code Status Icon Proposal

The 2027 status color proposal: 23 Codicons for 27 statuses across five semantic categories.

Related: [microsoft/vscode#353215](https://github.com/microsoft/vscode/pull/353215)

**[View the page](https://hellodragonb8-pixel.github.io/VS-Code-Status-Icon-Proposal/)**

## Sessions preview

![Sessions status indicators: 2027 draft and recommended colors in light and dark themes](screenshots/sessions-color-status.png)

## Semantic palette

![Semantic status tokens and color values across four themes](screenshots/category-and-theme.png)

| Category | Semantic name | Light | Dark | High contrast light | High contrast dark |
| --- | --- | --- | --- | --- | --- |
| Information | `status.info.indicator` | `#0969DA` | `#4493F8` | `#0063D3` | `#59A4F9` |
| Warning | `status.warning.indicator` | `#947100` | `#F1C21B` | `#7A5C00` | `#FFD370` |
| Error | `status.error.indicator` | `#DA1E28` | `#FA4D56` | `#B5200D` | `#F48771` |
| Success | `status.success.indicator` | `#198038` | `#42BE65` | `#007100` | `#73C991` |
| Neutral | `status.neutral.indicator` | `#59636E` | `#9198A1` | `#59636E` | `#9198A1` |

## Icon mappings

![Status icons grouped by semantic category in light and dark themes](screenshots/icons.png)

| Category | Status | Codicon | Semantic name |
| --- | --- | --- | --- |
| Information | Unread | `circle-filled` | `status.info.indicator` |
| Information | Working | `session-in-progress` | `status.info.indicator` |
| Information | Starting | `loading` | `status.info.indicator` |
| Information | Connecting | `loading` | `status.info.indicator` |
| Information | Syncing | `sync` | `status.info.indicator` |
| Information | Refreshing | `sync` | `status.info.indicator` |
| Warning | Warning | `warning` | `status.warning.indicator` |
| Warning | Needs attention | `report-question` | `status.warning.indicator` |
| Warning | Sign-in required | `account` | `status.warning.indicator` |
| Warning | Pending | `clockface` | `status.warning.indicator` |
| Warning | Failing checks | `git-pull-request-error` | `status.warning.indicator` |
| Warning | Conflicts | `git-pull-request-error` | `status.warning.indicator` |
| Warning | Unresolved review | `git-pull-request-comment` | `status.warning.indicator` |
| Warning | Unresolved comment | `comment-unresolved` | `status.warning.indicator` |
| Error | Failed | `error` | `status.error.indicator` |
| Error | Cancelled | `circle-slash` | `status.error.indicator` |
| Error | Couldn't run | `beaker-stop` | `status.error.indicator` |
| Success | Succeeded | `pass-filled` | `status.success.indicator` |
| Success | Connected | `debug-connected` | `status.success.indicator` |
| Neutral | Not started | `circle` | `status.neutral.indicator` |
| Neutral | Queued | `history` | `status.neutral.indicator` |
| Neutral | Offline | `debug-disconnect` | `status.neutral.indicator` |
| Neutral | Disconnected | `debug-disconnect` | `status.neutral.indicator` |
| Neutral | Skipped | `debug-step-over` | `status.neutral.indicator` |
| Neutral | Stopped | `stop-circle` | `status.neutral.indicator` |
| Neutral | Unknown | `question` | `status.neutral.indicator` |
| Neutral | Read (sessions list) | `circle-small-filled` | `status.neutral.indicator` |

## Contrast on hover

![Status indicators on hovered rows with contrast ratios in light and dark themes](screenshots/status-colors-hover.png)

## Credits

Icons: [Codicons](https://github.com/microsoft/vscode-codicons) by Microsoft, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
