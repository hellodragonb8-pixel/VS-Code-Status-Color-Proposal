# VS Code Status Icon Proposal

The 2027 status color proposal: 23 Codicons for 27 statuses across five semantic categories.

Related: [microsoft/vscode#353215](https://github.com/microsoft/vscode/pull/353215)

01
**[Current color system in VS Code](https://hellodragonb8-pixel.github.io/VS-Code-Status-Icon-Proposal/)**

02
**[Where we can apply status colors](https://hellodragonb8-pixel.github.io/VS-Code-Status-Icon-Proposal/)**

https://hellodragonb8-pixel.github.io/VS-Code-Status-Icon-Proposal/status-colors-in-vs-code.html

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

```
'status.info.indicator':    { light: '#0969DA', dark: '#4493F8', hcLight: '#0063D3', hcDark: '#59A4F9' }, // Information
'status.warning.indicator': { light: '#947100', dark: '#F1C21B', hcLight: '#7A5C00', hcDark: '#FFD370' }, // Warning
'status.error.indicator':   { light: '#DA1E28', dark: '#FA4D56', hcLight: '#B5200D', hcDark: '#F48771' }, // Error
'status.success.indicator': { light: '#198038', dark: '#42BE65', hcLight: '#007100', hcDark: '#73C991' }, // Success
'status.neutral.indicator': { light: '#59636E', dark: '#9198A1', hcLight: '#59636E', hcDark: '#9198A1' }, // Neutral
```

## Icon mappings

![Status icons grouped by semantic category in light and dark themes](screenshots/icons.png)

| Category | Icon | Status | Codicon | Semantic name |
| --- | --- | --- | --- | --- |
| Information | <img src="https://raw.githubusercontent.com/microsoft/vscode-codicons/HEAD/src/icons/circle-filled.svg" width="16" height="16" alt="circle-filled"> | Unread | `circle-filled` | `status.info.indicator` |
| Information | <img src="https://raw.githubusercontent.com/microsoft/vscode-codicons/HEAD/src/icons/session-in-progress.svg" width="16" height="16" alt="session-in-progress"> | Working | `session-in-progress` | `status.info.indicator` |
| Information | <img src="https://raw.githubusercontent.com/microsoft/vscode-codicons/HEAD/src/icons/loading.svg" width="16" height="16" alt="loading"> | Starting | `loading` | `status.info.indicator` |
| Information | <img src="https://raw.githubusercontent.com/microsoft/vscode-codicons/HEAD/src/icons/loading.svg" width="16" height="16" alt="loading"> | Connecting | `loading` | `status.info.indicator` |
| Information | <img src="https://raw.githubusercontent.com/microsoft/vscode-codicons/HEAD/src/icons/sync.svg" width="16" height="16" alt="sync"> | Syncing | `sync` | `status.info.indicator` |
| Information | <img src="https://raw.githubusercontent.com/microsoft/vscode-codicons/HEAD/src/icons/sync.svg" width="16" height="16" alt="sync"> | Refreshing | `sync` | `status.info.indicator` |
| Warning | <img src="https://raw.githubusercontent.com/microsoft/vscode-codicons/HEAD/src/icons/warning.svg" width="16" height="16" alt="warning"> | Warning | `warning` | `status.warning.indicator` |
| Warning | <img src="https://raw.githubusercontent.com/microsoft/vscode-codicons/HEAD/src/icons/report-question.svg" width="16" height="16" alt="report-question"> | Needs attention | `report-question` | `status.warning.indicator` |
| Warning | <img src="https://raw.githubusercontent.com/microsoft/vscode-codicons/HEAD/src/icons/account.svg" width="16" height="16" alt="account"> | Sign-in required | `account` | `status.warning.indicator` |
| Warning | <img src="https://raw.githubusercontent.com/microsoft/vscode-codicons/HEAD/src/icons/clockface.svg" width="16" height="16" alt="clockface"> | Pending | `clockface` | `status.warning.indicator` |
| Warning | <img src="https://raw.githubusercontent.com/microsoft/vscode-codicons/HEAD/src/icons/git-pull-request-error.svg" width="16" height="16" alt="git-pull-request-error"> | Failing checks | `git-pull-request-error` | `status.warning.indicator` |
| Warning | <img src="https://raw.githubusercontent.com/microsoft/vscode-codicons/HEAD/src/icons/git-pull-request-error.svg" width="16" height="16" alt="git-pull-request-error"> | Conflicts | `git-pull-request-error` | `status.warning.indicator` |
| Warning | <img src="https://raw.githubusercontent.com/microsoft/vscode-codicons/HEAD/src/icons/git-pull-request-comment.svg" width="16" height="16" alt="git-pull-request-comment"> | Unresolved review | `git-pull-request-comment` | `status.warning.indicator` |
| Warning | <img src="https://raw.githubusercontent.com/microsoft/vscode-codicons/HEAD/src/icons/comment-unresolved.svg" width="16" height="16" alt="comment-unresolved"> | Unresolved comment | `comment-unresolved` | `status.warning.indicator` |
| Error | <img src="https://raw.githubusercontent.com/microsoft/vscode-codicons/HEAD/src/icons/error.svg" width="16" height="16" alt="error"> | Failed | `error` | `status.error.indicator` |
| Error | <img src="https://raw.githubusercontent.com/microsoft/vscode-codicons/HEAD/src/icons/circle-slash.svg" width="16" height="16" alt="circle-slash"> | Cancelled | `circle-slash` | `status.error.indicator` |
| Error | <img src="https://raw.githubusercontent.com/microsoft/vscode-codicons/HEAD/src/icons/beaker-stop.svg" width="16" height="16" alt="beaker-stop"> | Couldn't run | `beaker-stop` | `status.error.indicator` |
| Success | <img src="https://raw.githubusercontent.com/microsoft/vscode-codicons/HEAD/src/icons/pass-filled.svg" width="16" height="16" alt="pass-filled"> | Succeeded | `pass-filled` | `status.success.indicator` |
| Success | <img src="https://raw.githubusercontent.com/microsoft/vscode-codicons/HEAD/src/icons/debug-connected.svg" width="16" height="16" alt="debug-connected"> | Connected | `debug-connected` | `status.success.indicator` |
| Neutral | <img src="https://raw.githubusercontent.com/microsoft/vscode-codicons/HEAD/src/icons/circle.svg" width="16" height="16" alt="circle"> | Not started | `circle` | `status.neutral.indicator` |
| Neutral | <img src="https://raw.githubusercontent.com/microsoft/vscode-codicons/HEAD/src/icons/history.svg" width="16" height="16" alt="history"> | Queued | `history` | `status.neutral.indicator` |
| Neutral | <img src="https://raw.githubusercontent.com/microsoft/vscode-codicons/HEAD/src/icons/debug-disconnect.svg" width="16" height="16" alt="debug-disconnect"> | Offline | `debug-disconnect` | `status.neutral.indicator` |
| Neutral | <img src="https://raw.githubusercontent.com/microsoft/vscode-codicons/HEAD/src/icons/debug-disconnect.svg" width="16" height="16" alt="debug-disconnect"> | Disconnected | `debug-disconnect` | `status.neutral.indicator` |
| Neutral | <img src="https://raw.githubusercontent.com/microsoft/vscode-codicons/HEAD/src/icons/debug-step-over.svg" width="16" height="16" alt="debug-step-over"> | Skipped | `debug-step-over` | `status.neutral.indicator` |
| Neutral | <img src="https://raw.githubusercontent.com/microsoft/vscode-codicons/HEAD/src/icons/stop-circle.svg" width="16" height="16" alt="stop-circle"> | Stopped | `stop-circle` | `status.neutral.indicator` |
| Neutral | <img src="https://raw.githubusercontent.com/microsoft/vscode-codicons/HEAD/src/icons/question.svg" width="16" height="16" alt="question"> | Unknown | `question` | `status.neutral.indicator` |
| Neutral | <img src="https://raw.githubusercontent.com/microsoft/vscode-codicons/HEAD/src/icons/circle-small-filled.svg" width="16" height="16" alt="circle-small-filled"> | Read (sessions list) | `circle-small-filled` | `status.neutral.indicator` |

```
// Information
'circle-filled': 'status.info.indicator',            // Unread
'session-in-progress': 'status.info.indicator',      // Working
'loading': 'status.info.indicator',                  // Starting, Connecting
'sync': 'status.info.indicator',                     // Syncing, Refreshing
// Warning
'warning': 'status.warning.indicator',               // Warning
'report-question': 'status.warning.indicator',       // Needs attention
'account': 'status.warning.indicator',               // Sign-in required
'clockface': 'status.warning.indicator',             // Pending
'git-pull-request-error': 'status.warning.indicator',// Failing checks, Conflicts
'git-pull-request-comment': 'status.warning.indicator', // Unresolved review
'comment-unresolved': 'status.warning.indicator',    // Unresolved comment
// Error
'error': 'status.error.indicator',                   // Failed
'circle-slash': 'status.error.indicator',            // Cancelled
'beaker-stop': 'status.error.indicator',             // Couldn't run
// Success
'pass-filled': 'status.success.indicator',           // Succeeded
'debug-connected': 'status.success.indicator',       // Connected
// Neutral
'circle': 'status.neutral.indicator',                // Not started
'history': 'status.neutral.indicator',               // Queued
'debug-disconnect': 'status.neutral.indicator',      // Offline, Disconnected
'debug-step-over': 'status.neutral.indicator',       // Skipped
'stop-circle': 'status.neutral.indicator',           // Stopped
'question': 'status.neutral.indicator',              // Unknown
'circle-small-filled': 'status.neutral.indicator',   // Read (sessions list)
```

## Contrast on hover

![Status indicators on hovered rows with contrast ratios in light and dark themes](screenshots/status-colors-hover.png)

## Credits

Icons: [Codicons](https://github.com/microsoft/vscode-codicons) by Microsoft, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
