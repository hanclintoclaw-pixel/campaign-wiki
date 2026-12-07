# Campaign wiki maintenance

## PC current balances

For any confirmed Karma or nuyen adjustment during play, session closeout or between sessions, update the PC page's top `## Current Karma and Nuyen` block AND its dated ledger in the same edit. Apply each event once and record before/delta/after arithmetic or an explicit correction; check for an earlier application first. Preserve the `current-pc-balances:v1` markers and field labels. Do not confuse advancement Good Karma with Karma Pool, or current spendable nuyen with an earned subtotal or cached money. Preserve lower bounds, assumptions, unknown amounts and unresolved expenses. Initialize a missing tracking value to zero only under the GM's standing permission, labeled and dated as initialization, never as reconstructed history. Update the As-of line.

These pages are pinned to the live voice registry. Stage edits before touching the live checkout, rebind all surviving approved text, explicitly review the changed balance block, and rebuild/test a new generation. Publication alone is not voice activation; preserve fail-closed source/revision checks and coordinate any idle component restart. Follow the voice-bridge operations and campaign registry re-review skills.

## Machine-readable table-reference maintenance

For player-requested edits, between-session changes and voice-session closeout, update any existing `table_reference` together with supporting prose/history/ledgers in the same change. Preserve all qualifications, status, units, references and As-of date; apply events once, never turn missing data into zero/none. PC current-balance blocks remain canonical for tracked totals, referenced rather than duplicated. Run `scripts/validate_table_reference.py --require` on migrated changed pages (PyYAML required), then review source agreement; formatting is not truth or permission. At closeout list changed PC/NPC/asset pages as validated, unmigrated or unresolved. Absent blocks are unmigrated, not a pass: do not start a bulk conversion or invent a schema during an unrelated edit. Stage pinned edits and rebind/review the voice projection before separately approved activation. The proposed v1 contract, pilot boundary and full workflow are in [Table Reference Standard](Tools/Table-Reference-Standard.md). No new voice capability is implied by publishing these instructions.

## Publication route and publisher authority

Publish with Git. Run `git diff --check`, stage only intended paths, commit, fetch, and confirm the remote branch still equals the commit's parent before pushing. Push `HEAD:<branch>` without a pipeline, fetch again, and require `git rev-parse HEAD` to equal `git rev-parse origin/<branch>`. Then read the Actions run for that SHA as the deploy verdict (`status` must be `completed` with `conclusion` `success`) and fetch the live URL for content unique to the change.

Do not pass `github_publish` `action: "publish"` a `workspacePath` this session does not already own, such as a manually created linked worktree. Adopting an external checkout is a separate host-path authority check that requires `operator.admin`; a channel-origin session carries `operator.write` and is refused with `missing scope: operator.admin`. Publishing a checkout the conversation already owns needs no admin, so use a session-owned managed worktree from a registered project when the managed publisher is wanted.

Landing an already-bound pull request (`inspect`, `ready`, `merge`) requires full operator write access, not admin, and publication grants no merge authority, so a successful merge proves nothing about publication authority.

A publisher refusal naming a missing scope is a requester-permission check, not a GitHub token-scope problem. `gh auth status`, `github_identity_status` and reconnecting accounts do not change it; do not alter the GitHub identity to chase it. Registering this checkout as an OpenClaw project (`projects.register`) is an operator action and requires `operator.admin`.

Submit one publication request per accepted change and keep its requestId. An accepted or `started` result is not completion. After an uncertain result, observe that same request with `readiness` or `inspect` before any further write; never resubmit a pending or unconfirmed publication. A `sessions_yield` result of `nothing_pending` is not a publication verdict.

Read validator exit codes without a pipe: `python3 scripts/validate_table_reference.py --require <pages>` and then check `$?`; piping to `tail` reports the pipeline's status instead. With `--require`, an absent `table_reference` block is reported as `error` with a nonzero exit; without the flag the same page is `unmigrated`. State which mode was run.
