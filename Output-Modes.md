# Output Modes

| Mode | Shape |
|---|---|
| `default` | Tables with the key evidence; long lists trimmed (`+1`) |
| `concise` | Just the answer columns |
| `thorough` | Full lists, and source excerpts under each `ask` citation |

**Precedence:** `--mode` flag > workspace mode > global mode > `default`.

```sh
langsuite mode                    # show
langsuite mode concise            # this workspace
langsuite mode thorough --global  # all workspaces
langsuite mode --reset            # clear the saved mode
langsuite -m concise similar scheme --k 2   # one run only
```

Real:

```text
$ langsuite mode
mode: default
workspace: — · global: — · a --mode flag wins over both
```

```text
$ langsuite -m concise similar scheme --k 2
Most like Scheme (9 known traits · 252 candidates)
#  id             name          score    z
1  racket         Racket        0.435  4.3
2  power-query-m  PowerQuery M  0.335  3.0
features-idf-jaccard/1 · base-4fe788452522 · z vs shuffled-features/2 (1000 rounds); z≥3 is strong
```

```text
$ langsuite -m thorough similar scheme --k 2
#  id             name          score    z  shared traits
1  racket         Racket        0.435  4.3  comments, homoiconicity, line-comments, macros,
                                            prefix-notation, print-debugging, strings
```

Independent of mode: `--json` (stable JSON) and `--plain` (no colour or boxes). In the app, `F2` cycles modes; in Telegram `/mode` sets it per chat. LLM-written output is not built; modes only shape template output.
