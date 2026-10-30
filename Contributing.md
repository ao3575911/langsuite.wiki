# Contributing

## Develop

```sh
git clone https://github.com/ao3575911/langsuite && cd langsuite
uv sync
uv run ruff check . && uv run ruff format --check .
uv run mypy
uv run pytest
uv run pytest tests/test_tui.py --snapshot-update   # after intended TUI changes
```

## Rules

| Rule | Why |
|---|---|
| Changes land through pull requests with green CI, squash-merged | Clean history |
| Every fact needs a source; unknown stays unknown | Evidence-first |
| New methods get a versioned id (`name/N`) | Reproducible findings |
| Share-alike data only in `data-packs/` | MIT wheel stays clean; CI enforces it |
| Never commit tokens or keys | Security |
| Docs claim only what is built | Honesty ([[Roadmap]]) |

## Issues

Use the forms: **Bug report**, **Feature request**, **Data correction** (language, field, source URL), **New language request** (inclusion checklist), **Docs Q&A problem**. Questions go to [Discussions](https://github.com/ao3575911/langsuite/discussions).

Spec: [`docs/SPEC.md`](https://github.com/ao3575911/langsuite/blob/main/docs/SPEC.md).
