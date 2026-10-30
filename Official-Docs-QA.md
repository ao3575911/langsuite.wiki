# Official Docs Q&A

Quote official documentation verbatim, with link, version and anchor.

```sh
langsuite docs search pattern matching --lang rust
langsuite docs quote python for loops
langsuite docs ingest go          # (re)fetch a registered language's docs
```

```text
$ langsuite docs quote python for loops
python · 4.5. else Clauses on Loops
  > In a for or while loop the break statement
  > may be paired with an else clause. If the loop finishes without
  > executing the break, the else clause executes.
```

```text
$ langsuite docs search pattern matching --lang rust
rust · The match Control Flow Construct
  > code based on which pattern matches. Patterns can be made up of literal values,
  > variable names, wildcards, and many other things; ...
```

| Rule | Detail |
|---|---|
| Coverage | 4 languages registered: Go, Haskell, Python, Rust ([#19](https://github.com/ao3575911/langsuite/issues/19)) |
| Licences | Verbatim quotes; short excerpts only when the licence is UNKNOWN |
| Dead links | `inclusion check` flags failures, archives after 14 days (still readable) |

## `ask` vs `docs`

`ask` answers from the knowledge base with template sentences, each cited; if the base cannot support an answer it says so. There is no LLM. `docs` quotes the official text itself. Bot: `/dc rust ownership`, `/dc quote python loops`, `/ask`.

Report a wrong or missing quote with the **Docs Q&A problem** issue form.
