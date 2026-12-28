# Decisions

- **May 14, 2026 -- Run locally by default.** Ollama handles both judging and embeddings out of the box, with no cloud API keys. Cloud audits get expensive across a whole site, and local runs keep page bodies on the machine. Anthropic, OpenAI, and Voyage are opt-in.
- **May 14, 2026 -- Write reports for a downstream agent.** Judge findings carry quoted text, a location hint, and a suggested fix. A finding is dropped if its quote isn't in the page body, so an editor agent can find the text with a string match. Edit plans use four fixed parts: `preserve`, `remove`, `rewrite`, and `add`.
- **May 14, 2026 -- Don't apply fixes automatically.** `redline` writes the report and another agent makes the changes. Keeping the auditor and the editor separate keeps each tool small.
- **May 14, 2026 -- Keep scan state in SQLite and save it per item.** Scans of large sites can run for hours. Saving each URL, judgment, and embedding as it finishes lets a scan resume after Ctrl-C, sleep, or a crash.
- **May 14, 2026 -- Limit the judge to eight labels.** `Aligned`, `Stale`, `OffBrand`, `Contradictory`, `Redundant`, `Thin`, `Zombie`, and `Unclear` cover the practical actions without asking the model for subtle distinctions it can't make reliably.
- **May 14, 2026 -- Check judge responses in Go code.** Six rules cover how the fields fit together, such as an `UPDATE` needing an edit plan. Small problems are repaired in place, and structural ones trigger another prompt. Retries change the prompt, not the temperature, which stays at 0.
- **May 14, 2026 -- Label thin pages without calling the LLM.** Empty app shells and pages under the word threshold (50 by default) are marked `Thin` directly, so they don't use up LLM budget.
- **May 14, 2026 -- Make reports deterministic.** The same database produces the same JSON and Markdown, so reports can be diffed across runs. Golden-file tests enforce this.
- **May 14, 2026 -- Track tokens, not dollars.** `redline` records token counts and caps crawls with `--max-pages` (5000 by default). It doesn't maintain pricing tables. Spending limits belong in the provider's account settings.
- **May 14, 2026 -- Don't render JavaScript.** A headless browser would multiply the dependencies and the cost per page. Single-page apps without server-side rendering will produce thin results.
- **May 14, 2026 -- Stay a CLI, with one site per run.** There are no plans for a hosted version, and there's no multi-site project management. Separate sites can use separate databases.
- **May 14, 2026 -- Don't bundle model weights.** Users install Ollama and pull the models themselves. `redline` doesn't ship binary blobs.
- **May 14, 2026 -- Ship static binaries with GoReleaser.** Builds turn CGO off and cover macOS and Linux (`amd64`/`arm64`) plus Windows (`amd64`). A version tag publishes the archives, checksums, and Homebrew formula.
- **May 14, 2026 -- Gate CI on 80% test coverage.** `make coverage` fails below that line, and CI runs it on every pull request.
- **May 14, 2026 -- Run `gosec` in CI, and write down why rules are suppressed.** Four rules are turned off: user-supplied file paths, non-cryptographic randomness for retry jitter, a bounded integer conversion, and world-readable reports, which are meant to be shared.
- **May 14, 2026 -- Move to golangci-lint v2.** The linter action was briefly pinned to an older release that still supported the v1 config. Migrating the config replaced that pin the same day, so the project could stay on current major versions.
- **May 14, 2026 -- Require Go 1.25.10.** CI installs the exact Go version in `go.mod`, and `govulncheck` flagged a standard library bug (GO-2026-4971) that 1.25.10 fixes.
