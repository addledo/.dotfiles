# tmux-sessionizer

Fuzzy-find a folder and jump into a tmux session for it. If a session for that folder is already open, you switch to it; if not, one is created.

Based on [ThePrimeagen's tmux-sessionizer](https://github.com/ThePrimeagen/tmux-sessionizer), extended with search modes, frecency ordering and session management from the picker.

## Requirements

- `tmux`
- `fzf` 0.45 or newer (uses `transform` bindings)
- `bash`, `find` and `awk`, which come with macOS and Linux

## Usage

```bash
tmux-sessionizer            # open the picker
tmux-sessionizer ~/todo     # skip the picker and go straight to a folder
```

In `tmux.conf` it's bound to `prefix f`. A few folders also have direct shortcuts (`prefix H`, `T`, `C`, `N`, `F`, `J`).

## The picker

With nothing typed, the list shows:

1. open sessions (`[TMUX] name`), most recently used first
2. folders you've picked before, most frecent first
3. every other folder from the search paths

Paths in your home folder are shown as `~/…`.

### Search modes

What you type first changes what's listed:

| Type | Shows | Example |
|---|---|---|
| text | sessions and folders from the search paths | `gb_app` |
| `.` at the start | the same, plus hidden folders | `.config` |
| `/` anywhere | narrow into folders: each part before a `/` picks folders by name, then lists their children | `Ches/CO/` lists the children of `~/Chester/CO6071` |
| `/` at the start | one level deeper than the search paths | `/src` |
| space | only open sessions, with their windows shown dimmed | ` dot` |
| space + `/` | browse from the root folder `/`, using the same `/` narrowing | ` /usr/lo` finds `/usr/local` |
| two spaces | create a new session named by what you type, started in `~` | `  scratch` |

Each `/` goes exactly one level deeper. A vague search like `a/a/a/` can match a lot and take a few seconds, but backspacing always recovers.

### Keys

| Key | Action |
|---|---|
| `enter` | open the highlighted folder or session |
| `ctrl-x` | close the highlighted session (no confirmation) |
| `esc` | cancel |

The session you're currently in isn't listed, so you can't close it by accident.

## Session names

A session is named after its path relative to your home folder: `~/Chester/CO6071` becomes `Chester/CO6071`. Folders outside your home folder keep their full path (`/usr/local`). The home folder itself is named `home`, because tmux reads `-t ~` as the marked pane rather than a session called `~`.

tmux doesn't allow `.` or `:` in session names, so they become `_`: `~/.dotfiles/tmux` becomes `_dotfiles/tmux`. The `status-left` setting in `tmux.conf` shows a leading `_` as `.` in the status bar. Real underscores (`gb_app`) are shown as they are.

## Session folders

Each session has a root folder: the folder it was created in. New windows and panes start there.

| Key | Action | Defined in |
|---|---|---|
| `ctrl-r` (zsh, insert mode) | `cd` to the session's root, keeping what you've typed; goes to `~` outside tmux | `zsh/.zshrc` |
| `prefix R` | make the current pane's folder the session's root | `tmux.conf` |
| `prefix L` | switch to the last session (tmux default) | |

`prefix R` is meant for sessions you created by hand or with two spaces, which start in `~`. On a sessionizer session it changes the folder but not the name. The new root is lost if the tmux server restarts.

## Frecency

Each folder you pick is logged to `${XDG_DATA_HOME:-~/.local/share}/tmux-sessionizer/history`. A folder's score adds up its visits: 4 points each within the last hour, 2 within a day, 0.5 within a week and 0.25 after that. While you type, fzf still ranks by match quality first; frecency only decides the order of equally good matches.

Folders you picked that the search paths don't reach, through a `/` search or a shortcut key, are added to the list once their score reaches `FRECENCY_MIN` (1 by default: one visit within a day, two within a week, or four older ones). They're dropped again if the folder no longer exists.

Picking an open session or creating one with two spaces isn't logged; sessions are ordered by when you last used them instead. Delete the history file to reset the ordering.

## Configuration

Edit the config section at the top of the script:

```bash
TS_SEARCH_PATHS=(~/ ~/dev ~/Chester ~/.dotfiles)   # folders whose subfolders are listed
TS_MAX_DEPTH=2                                     # default depth (1 if unset)
```

Add `:N` to a path to search it `N` levels deep instead, e.g. `~/dev:2`.

Hidden folders are skipped unless the search starts with `.`. `.dotfiles` is the exception and is always listed. `.git` folders are always skipped.

### Running something in new sessions

When a session is created, the script runs `source .tmux-sessionizer` in it if that file exists in the folder. If it doesn't, it falls back to `~/.tmux-sessionizer`. Use this to open an editor, start a dev server and so on.

### Session commands

`-s <index>` opens or switches to a window running `TS_SESSION_COMMANDS[index]` in the current session. `--vsplit` and `--hsplit` open it in a split pane instead. Define `TS_SESSION_COMMANDS` as an array in the config section.

### Logging

Set `TS_LOG=echo` to print debug output, or `TS_LOG=file` to write it to `TS_LOG_FILE` (default `~/.local/share/tmux-sessionizer/tmux-sessionizer.logs`).

## Files

| Path | Purpose |
|---|---|
| `${XDG_DATA_HOME:-~/.local/share}/tmux-sessionizer/history` | frecency history, trimmed to the newest 1000 entries once it reaches 2000 |
| `${XDG_CACHE_HOME:-~/.cache}/tmux-sessionizer/panes.cache` | split panes created with `--vsplit`/`--hsplit` |
| a temporary folder (`mktemp -d`) | the lists for the open picker, deleted on exit |
