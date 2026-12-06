# sourcecheck — screenshots

Screenshots for **sourcecheck**, which fetches every page your AI research cited and checks the claim against it, returning VERIFIED, NOT FOUND or UNCHECKABLE and exiting non-zero so it can fail a pipeline. UNCHECKABLE never counts as a pass: a fetch that failed is not evidence. Roughly 8% of sourced claims were not in the page cited.

This repository holds images only.

**The product:** <https://appenable.gumroad.com/l/sourcecheck>
## Also measured

Four write-ups, all free, all from runs that are recorded rather than recalled:

- [Where 34,434 real Claude Code requests' tokens actually went](https://alexenabled.github.io/claude-code-token-costs/) — the "wasted tokens" figure everyone quotes is about 16x too high.
- [Which token fixes actually save money](https://alexenabled.github.io/claude-code-token-costs/token-savings-measured.html) — `--allowedTools ""` saves exactly zero; model choice beat every trim by 23x.
- [Your headless evals are probably not reading CLAUDE.md]( https://alexenabled.github.io/claude-code-token-costs/headless-claude-md.html) — a rule obeyed 3/3 injected properly and 0/3 sitting in `CLAUDE.md`.
- [When Claude Code subagents actually pay for themselves](https://alexenabled.github.io/claude-code-token-costs/subagent-economics.html) — splitting the work costs 1.97x as much at 1,668 lines and is 4.3x cheaper at 10,328; on a sparse audit it takes precision from 1.000 to 0.714.

The tools behind them are at [appenable.gumroad.com](https://appenable.gumroad.com).
