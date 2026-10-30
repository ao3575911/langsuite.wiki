# Glossary

| Term | Meaning |
|---|---|
| **Assertion** | One sourced fact (e.g. Haskell has type-inference, per PLDB) |
| **Evidence id** | `ev-…` for an assertion, `vr-…` for a verifier run |
| **Base / snapshot** | The built knowledge base; each build is a snapshot `base-<hash>` |
| **Pin** | Freeze a workspace on one snapshot |
| **Trait / feature** | A language property such as `macros` or `pattern-matching` |
| **Unknown** | No source says yes or no; never treated as no |
| **Finding** | A saved result with command, snapshot, evidence and SHA-256 |
| **Overlay / own data** | Your languages and traits, per workspace, never in the shared base |
| **Handle** | Your name in `$langsuite/<handle>/<workspace>` |
| **Mode** | `default`, `concise` or `thorough` output |
| **IDF-Jaccard** | Trait overlap weighted by rarity |
| **Shuffled baseline** | Seeded random trait shuffles used to judge a score |
| **z-score** | Standard deviations above the shuffled mean; ≥ 3 is strong |
| **Medoid** | The most central real language of a cluster |
| **Support** | Share of bootstrap runs that recover a cluster; ≥ 0.7 is stable |
| **Silhouette** | Cluster separation, −1 to 1 |
| **criteria/1** | The five-criterion scoring method behind grades |
| **Inclusion rule** | Checks a language passes to be included |
| **Data pack** | Separately licensed data (e.g. Rosetta Code) |
| **Digest** | A scheduled query posted to a Telegram chat |
| **MCP** | Model Context Protocol; `langsuite mcp` serves tools to agents |
