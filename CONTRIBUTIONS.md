# Open-source contributions

[Back to profile](README.md)

My recent upstream work focuses on coding-agent reliability, developer tools, and Rust infrastructure. This index includes merged changes, open proposals, closed unmerged proposals, and problem reports; these are different outcomes, not interchangeable claims of adoption.

Historical PR totals on **October 21, 2026 (UTC)** were **7 merged, 7 open and 3 closed without merge** across the six recent upstream projects below. Counted with GitHub PR search restricted to those six repositories and direct readback of the new PR; earlier project-development PRs are excluded from these totals.

Every linked PR and issue below was re-checked on **December 11, 2026 (UTC)**. The 19 PRs now total **9 merged, 5 open and 5 closed without merge**: since the snapshot, OpenTelemetry #3791 and ts-rs #508 merged, two oh-my-pi PRs were closed without merge on December 4, two oh-my-pi issues were closed in late November, and the CodeGraph fixes reached a release. Follow each linked PR for its current state. “Closed” on an issue does not by itself establish that my proposed fix was merged.

## Pull requests

### oh-my-pi — coding-agent and shell reliability

| Contribution | PR | Status |
| --- | --- | --- |
| Keep regular-file `read` input on the runtime worker | [#15504](https://github.com/can1357/oh-my-pi/pull/15504) | Merged |
| Account for argument/environment pointers when sizing `xargs` batches | [#15708](https://github.com/can1357/oh-my-pi/pull/15708) | Merged |
| Acknowledge messaging-only agent wake completions | [#15834](https://github.com/can1357/oh-my-pi/pull/15834) | Merged |
| Publish a re-tasked agent's latest message result | [#15707](https://github.com/can1357/oh-my-pi/pull/15707) | Merged |
| Allow TERM cleanup before hard-killing cancelled jobs | [#15709](https://github.com/can1357/oh-my-pi/pull/15709) | Merged |
| Unblock `mapfile`/`readarray` process-substitution producers | [#15647](https://github.com/can1357/oh-my-pi/pull/15647) | Closed without merge (December 4, 2026) |
| Report the persisted value replaced by a configuration save | [#15478](https://github.com/can1357/oh-my-pi/pull/15478) | Open |
| Propose a typed outcome for authoritative task preflight rejections | [#18236](https://github.com/can1357/oh-my-pi/pull/18236) | Closed without merge (December 4, 2026) |

The regular-file optimization in #15504 is distinct from the process-substitution `read` deadlock: I reported that failure in [#15501](https://github.com/can1357/oh-my-pi/issues/15501), and the maintainer landed its fix in [#15509](https://github.com/can1357/oh-my-pi/pull/15509).

**oh-my-pi closures (December 4, 2026):** The maintainer closed [#15647](https://github.com/can1357/oh-my-pi/pull/15647) and [#18236](https://github.com/can1357/oh-my-pi/pull/18236) without merging, writing that the files these PRs change were removed from main by a TUI rewrite or refactor, and inviting a new PR against current main if either change is still needed. Neither change is in main as written; my November 8 note on #15647 had already recorded that the branch could not be rebased onto the new shell engine.

### jcode — Rust developer tooling

| Contribution | PR | Status |
| --- | --- | --- |
| Group contiguous TUI typing into one undo step, including Korean IME events | [#1714](https://github.com/1jehuang/jcode/pull/1714) | Merged |
| Restore rustfmt in CI | [#1739](https://github.com/1jehuang/jcode/pull/1739) | Merged |
| Preserve native Unicode text instead of inferring Option shortcuts | [#1888](https://github.com/1jehuang/jcode/pull/1888) | Open |
| Support modifier-letter shortcuts on the Korean input source | [#1727](https://github.com/1jehuang/jcode/pull/1727) | Closed without merge; [squash-landed on master](https://github.com/1jehuang/jcode/commit/a90e9b08241db8af9f301aa463c3b797305222fc) |
| Exclude quoted heredoc bodies inside command substitution from command-risk parsing | [#1752](https://github.com/1jehuang/jcode/pull/1752) | Closed without merge; [landed on master](https://github.com/1jehuang/jcode/commit/dea8a4ad0dd28d4f02dbf59142eda8ec00c83e65) |
| Cancel abandoned OpenAI transport attempts while preserving credential commits | [#1758](https://github.com/1jehuang/jcode/pull/1758) | Closed without merge; [integrated into master](https://github.com/1jehuang/jcode/commit/6a67632543cab77029536b9a0441c71cecbb27ff) |

**Integrated changes, not merged PRs:** All three linked commits retain my authorship. The maintainer confirmed the landing of [#1727](https://github.com/1jehuang/jcode/pull/1727#issuecomment-6104953010), [#1752](https://github.com/1jehuang/jcode/pull/1752#issuecomment-6104254715) and [#1758](https://github.com/1jehuang/jcode/pull/1758#issuecomment-6098656577). For #1752, the maintainer also [adapted the tests](https://github.com/1jehuang/jcode/commit/5d2afd536ca92f223be9168da4ed0e312ca69378) and [removed panic-prone access](https://github.com/1jehuang/jcode/commit/28e8c4b6dc0af1ddf9f5633ad14167b89cabebf8); those follow-up commits are theirs. These three landed changes are separate from the nine GitHub-merged PRs listed above.

**#1888 follow-through (October 19, 2026):** Compared completed PR CI jobs with upstream's existing run at the exact base commit: the same eight Linux test failures and eleven macOS warning-budget diagnostics already occur without this patch. [Evidence and limits](https://github.com/1jehuang/jcode/pull/1888#issuecomment-6269776448). The PR remains open; this is CI diagnosis, not another merged fix.

### Rust infrastructure and Flutter

| Project | Contribution | PR | Status |
| --- | --- | --- | --- |
| OpenTelemetry Rust | Preserve the first batch export error during span and log flushes | [#3791](https://github.com/open-telemetry/opentelemetry-rust/pull/3791) | Merged |
| ts-rs | Remove trailing spaces before documented fields | [#501](https://github.com/Aleph-Alpha/ts-rs/pull/501) | Open |
| ts-rs | Add regression coverage for shared enum exports in both orders | [#508](https://github.com/Aleph-Alpha/ts-rs/pull/508) | Merged |
| Flutter | Prevent SDK Git queries from re-inheriting a hook's repository environment | [#194429](https://github.com/flutter/flutter/pull/194429) | Open |
| swisseph | Decode native C error buffers only up to their first NUL | [#1](https://github.com/sawfan/swisseph_rs/pull/1) | Open |

**OpenTelemetry #3791 follow-through (October 23, 2026):** Updated both processors' regressions to distinguish the first error from later errors, including two- and three-failure cases, and merged current upstream into the PR branch without rewriting the published history. At the submitted head, SDK library tests passed (437 passed, 25 ignored), default-feature doctests passed (30 passed, 1 ignored), and strict Clippy, formatting and a public trace/log provider smoke passed. These are local verification results; the PR merged October 25, 2026. [Submitted update and verification](https://github.com/open-telemetry/opentelemetry-rust/pull/3791#issuecomment-6361808466).

**swisseph #1 verification:** An actual native error went from 174 NUL bytes to zero while preserving its original 78-byte cause exactly. The exact-source decoder tests and isolated Clippy checks pass. The current upstream crate's separate VFS build failures remain; this is not a full-crate build or production-integration claim. [Verification and limitations](https://github.com/sawfan/swisseph_rs/pull/1).

## Problem reports and proposals

Reporting a reproducible defect is a contribution, but it is not a claim of implementing the eventual fix.

| Project | Report | Issue status |
| --- | --- | --- |
| oh-my-pi | [Shell `read` hangs on process-substitution input](https://github.com/can1357/oh-my-pi/issues/15501) | Closed |
| oh-my-pi | [Clone-first worktrees copy gitignored secrets](https://github.com/can1357/oh-my-pi/issues/15476) | Closed (November 27, 2026) |
| oh-my-pi | [Per-worktree build caches exhaust disk](https://github.com/can1357/oh-my-pi/issues/15475) | Closed; not planned (November 27, 2026) |
| oh-my-pi | [Lease backend errors can permit session journal writes without ownership](https://github.com/can1357/oh-my-pi/issues/16944) | Open; labeled wontfix |
| jcode | [Composer undo splits Korean IME input at arbitrary event boundaries](https://github.com/1jehuang/jcode/issues/1713) | Closed |
| jcode | [Korean input source prevents modifier-letter shortcuts](https://github.com/1jehuang/jcode/issues/1738) | Closed |
| jcode | [Quoted heredocs inside command substitution cause false command-risk prompts](https://github.com/1jehuang/jcode/issues/1751) | Closed |
| jcode | [Destructive commands inside substitutions and heredocs are rated safe](https://github.com/1jehuang/jcode/issues/1753) | Closed |
| jcode | [Stream producers survive cancellation and WebSocket sends lack a deadline](https://github.com/1jehuang/jcode/issues/1756) | Closed |
| jcode | [OAuth refresh needs an end-to-end deadline without losing rotation safety](https://github.com/1jehuang/jcode/issues/1757) | Closed |
| CodeGraph | [Multiline Axum route declarations do not link to handlers](https://github.com/colbymchenry/codegraph/issues/2326) | Closed; [fix on main](https://github.com/colbymchenry/codegraph/pull/2359), shipped in v1.6.7 |
| CodeGraph | [Dart type-reference positions are missed](https://github.com/colbymchenry/codegraph/issues/2327) | Closed; [fix on main](https://github.com/colbymchenry/codegraph/pull/2360), shipped in v1.6.7 |
| CodeGraph | [Rust enum variant paths are not linked to their enum](https://github.com/colbymchenry/codegraph/issues/2328) | Closed; [fix on main](https://github.com/colbymchenry/codegraph/pull/2354), shipped in v1.6.7 |
| Aside | [Propose a file-based bridge to local coding-agent sessions](https://github.com/at-inc/docs/issues/6) | Open |

**CodeGraph release status (checked December 11, 2026):** The three fix PRs above are maintainer-authored and were merged to `main` on October 5, 2026. The [latest GitHub release, v1.6.7](https://github.com/colbymchenry/codegraph/releases/tag/v1.6.7), published November 30, 2026, contains all three: each merge commit is an ancestor of the v1.6.7 tag. These reports and diagnoses are not counted as additional merged PRs.

## Earlier public work

Earlier public engineering work includes [0xKYC backend contributions](https://github.com/0xKYC/BACKEND/pulls?q=is%3Apr+author%3Amg-mg-mg) and [frontend contributions](https://github.com/0xKYC/FRONTEND/pulls?q=is%3Apr+author%3Amg-mg-mg). These project-development and release PRs are kept separate from the recent upstream fixes above.

[Browse the full public PR history](https://github.com/search?q=author%3Amg-mg-mg+is%3Apr+is%3Apublic+-user%3Amg-mg-mg+-org%3ATriAstra-ai&type=pullrequests) · [Browse public issue reports](https://github.com/search?q=author%3Amg-mg-mg+is%3Aissue+is%3Apublic+-user%3Amg-mg-mg+-org%3ATriAstra-ai&type=issues)
