# FAQ

**Is langsuite on PyPI?** Not yet. 1.0.0 is a release candidate; releases are published from signed tags. Install from source ([[Getting Started]]).

**Does it use an LLM?** No. `ask` and `guide` use templates over the knowledge base, and every sentence is cited or there is no answer. LLM explanations are planned, not built.

**Why does a language say "unknown" for a feature?** No source records it. Unknown is never treated as "no".

**Is the hosted service live? Can I log in?** No. `login` exits 4 with a clear message. Everything works locally on the free plan, and nothing is charged ([[Accounts, Plans and Usage]]).

**Will my findings break when the base updates?** No. A finding pins its snapshot, and pinned or cited snapshots are never pruned. `finding verify` proves it.

**Do I need Docker?** Only for `verify` and for snippets to show as verified.

**Which languages have official docs quotes?** Go, Haskell, Python and Rust so far ([#19](https://github.com/ao3575911/langsuite/issues/19)).

**Can I add my own languages?** Yes, as a workspace overlay: `langsuite w import examples/own-data.yml`. To add one to the shared base, use the **New language request** issue form.

**Is the Rosetta Code data MIT?** No. It is share-alike, kept in separate data packs, and never ships in the MIT wheel.

**What do z ≥ 3 and support ≥ 0.7 mean?** See [[Similarity and Methodology]].
