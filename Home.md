# langsuite

**A research knowledge base of programming languages: how they work, how they relate, with evidence.**
Use it from the CLI, a terminal app (TUI), or the Telegram bot [@langsuite_bot](https://t.me/langsuite_bot). Every fact carries its source; answers that the base cannot support abstain.

| | |
|---|---|
| Version | 1.0.0, [on PyPI](https://pypi.org/project/langsuite/) (releases come from signed tags) |
| Base | 5,414 languages · 178 features · 23,752 sourced assertions (PLDB + GitHub Linguist) |
| Licence | Code MIT; share-alike data in separate packs |
| Hosted service | **Not deployed.** Everything runs locally on the free plan |

## Start here

| I want to… | Page |
|---|---|
| Install and run my first query | [[Getting Started]] |
| Look up a command or its alias | [[CLI Reference]] |
| Use the app | [[TUI Guide]] |
| Use Telegram | [[Telegram Bot Guide]] |
| Understand where data comes from | [[Knowledge Base and Sources]] |
| Understand similarity scores | [[Similarity and Methodology]] |
| Run code safely | [[Verify and Snippets]] |
| Quote official docs | [Official Docs Q&A](Official-Docs-QA) |
| Save reproducible results | [[Workspaces and Findings]] |
| Know what is and is not live | [Accounts, Plans and Usage](Accounts-Plans-and-Usage), [[Roadmap]] |

## A taste (real output)

```text
$ langsuite similar scheme --k 5
Most like Scheme (9 known traits · 252 candidates)
#  id             name          score    z  shared traits
1  racket         Racket        0.435  4.3  comments, homoiconicity, line-comments, macros,
                                            prefix-notation, print-debugging +1
```

```text
$ langsuite ask does haskell have type inference
Yes: Haskell has type-inference. [1]
Sources
  [1] pldb · https://pldb.io/concepts/haskell.html ev-05173206c319
kb-templates/1 · every sentence cited or no answer · base-4fe788452522
```

Links: [Repository](https://github.com/ao3575911/langsuite) · [Docs site](https://ao3575911.github.io/langsuite/) · [Discussions](https://github.com/ao3575911/langsuite/discussions) · [Issues](https://github.com/ao3575911/langsuite/issues)
