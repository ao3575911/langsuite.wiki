# Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `error: No languages match.` | Search plus `--feature` too narrow | Shorter search or drop `--kind`/`--feature`; check `feature show <id>` |
| `error: No language matches …` with "Did you mean" | Unknown id | Use a suggested id; `lang list x` |
| `Need two snapshots to compare.` | `base changelog` with one snapshot | Run `base build` again later; see `base snapshots` |
| `The hosted langsuite service is not live yet` (exit 4) | `login` has no server | Expected; use local mode |
| Snippets show **unverified** | No Docker, or code runs off in a chat | Install Docker; admin `/settings coderuns on` |
| `verify` refuses an image | Local tag points at another digest | Remove the tag; images are pulled by digest |
| `finding verify` exits 3 | Result no longer matches its SHA-256 | Check the finding's snapshot is still present (`base snapshots`) |
| Bot: `Not allowed` | Viewer role | Ask a group admin to reply `/role contributor` |
| Bot: `This group is not set up yet.` | Group has no handle | A group admin runs `/start` |
| Bot does not start, log says token not set | `LANGSUITE_TELEGRAM_TOKEN` empty | Export it; supervisor exits 4 instead of looping |
| Webhook `resolves to a private address` | Private/loopback target | Use a public HTTPS receiver |
| Broken colours or screen reader noise | Rich output | `--plain`; `LANGSUITE_HIGH_CONTRAST=1` in the app |

Add `--debug` to see a traceback, then open a **Bug report** with the `langsuite --version` output.
