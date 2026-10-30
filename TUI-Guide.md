# TUI Guide

```sh
langsuite                 # in a terminal: opens the app (same as `langsuite ui`, alias `t`)
langsuite ui --serve      # same app in a browser at http://localhost:8000
langsuite --plain ui      # screen-reader friendly: no borders, terminal colours
```

![CLI demo](https://raw.githubusercontent.com/ao3575911/langsuite/main/docs/media/cli.gif)

## Sections

| Key | Section | What it does |
|---|---|---|
| `1` | Dashboard | Clusters of similar languages, with labels |
| `2` | Explore | Live search of languages and features, with evidence; Similar tab |
| `3` | Query | Query DSL, validated as you type; click a column to sort |
| `4` | Analyse | Rank, compare and diff languages |
| `5` | Workspace | Findings (`v` verify, `Del` remove), notes, saved queries, own data |
| `6` | Write | Snippet and Verify tabs; `Ctrl+R` runs code |
| `7` | Account | Handle, usage, badges, settings; local Telegram bot simulator |
| `8` | Docs | Official docs quotes and inclusion checks |

## Keys

| Key | Action |
|---|---|
| `1`–`8` | Jump to a section |
| `g` + CLI alias | Shorthand, e.g. `g s` = similar |
| `Ctrl+P` | Command palette |
| `Ctrl+S` | Save the current result as a finding (Explore, Query, Write) |
| `F2` | Cycle output mode |
| `F3` | Cycle theme (includes high contrast) |
| `?` | Help panel |
| `Ctrl+Q` | Quit |

The mouse works everywhere. Environment overrides: `LANGSUITE_HIGH_CONTRAST`, `LANGSUITE_LIGHT`.
