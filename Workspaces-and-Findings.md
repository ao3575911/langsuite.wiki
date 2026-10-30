# Workspaces and Findings

A **finding** is a saved result that re-runs bit-for-bit on its pinned snapshot.

```text
$ langsuite workspace init lisp-survey
Workspace lisp-survey ready at /tmp/wh2/workspaces/lisp-survey

$ langsuite finding save similar scheme --title "Scheme's family"
Saved f1 Scheme's family in workspace lisp-survey
langsuite similar scheme --k 10 · base-4fe788452522 · 61 evidence · sha256 540d440b1fcd

$ langsuite finding verify
✓ f1 Scheme's family base-4fe788452522
1 of 1 reproducible

$ langsuite note add "check Racket's macro hygiene" --on f1
Added n1 on f1
```

## What a finding stores

| Field | Purpose |
|---|---|
| Command | What to re-run |
| Snapshot id | Which base it ran on (kept while cited) |
| Evidence ids | `ev-…` / `vr-…` behind the result |
| Own-data copy | Any overlay data it saw |
| SHA-256 | Of the canonical result; `verify` must match (exit 3 if not) |

## Commands

| Task | Command |
|---|---|
| Save the last result | `langsuite x --title "Early Lisps"` |
| Save a query | `langsuite q "homoiconicity year<1990" --save old-lisps` (re-run: `--saved old-lisps`) |
| Show and re-verify | `langsuite f show f1 --verify` |
| Export | `langsuite f export --format md\|json\|csv -o report.md` |
| Own languages/traits | `langsuite w import examples/own-data.yml` (overlay; never touches the shared base) |
| Freeze on a snapshot | `langsuite base pin` (`--clear` to follow the latest) |
| Move a workspace | `langsuite w export lisp-survey.json` / `w import` |
| Delete own data | `langsuite w forget-data` |

Workspaces are plain JSON folders under `<data home>/workspaces/<name>/`. `LANGSUITE_WORKSPACE` selects one. `workspace sync` is a stub until the hosted service exists. In the app: `Ctrl+S` saves, `5` opens the Workspace pane. In Telegram each chat has its own workspaces and findings record their author.
