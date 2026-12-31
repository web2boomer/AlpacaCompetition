# Project mission

## Standing PR merge delegation (1 October 2026)

Alex authorizes agents to merge ready PRs for Alpaca Competition,
including development changes, fixes, maintenance, and validated generated fixes.
Do not wait for a separate owner merge action. Keep each change on a reviewable PR;
never push directly to the default branch or self-approve. Before each merge,
confirm the PR is out of draft, its exact head and intended base are current,
required CI and all applicable independent and specialist reviews pass, no blocking discussion
or conflict remains, and all prerequisite PRs are merged. Merge one PR at a time
in dependency order, then unblock value, then oldest ready first. Refresh the
base, cumulative diff, checks, and exact-revision reviews after each predecessor.
If any gate is stale or ambiguous, leave the PR open and record the blocker.
Preserve product-specific launch, trading, legal, and deployment controls; merging
an implementation does not by itself open a product or close those gates. The
current GitHub plan does not expose native auto-merge on private repositories;
use an agent-executed GitHub merge after the final recheck where applicable.
This owner delegation supersedes older owner-merge-only wording in this file and
managed shared copies until their pending policy update is adopted.

## Fresh-main discipline

Apply this before repository inspection or implementation in every task, including delegated work:

1. Run `git fetch origin main`, then create the task branch from `origin/main`.
   Never start from another feature branch unless the user explicitly requests that dependency.
2. Refresh `origin/main` before the first commit and again immediately before pushing or
   opening/updating a pull request. If `origin/main` is not an ancestor of the task branch,
   merge or rebase it, resolve conflicts, and rerun the relevant checks.
3. After a substantial investigation, test run, or wait, refresh before resuming implementation.
4. If unrelated local work blocks the update, preserve it in a named stash or separate worktree.
   Do not ship a stale branch to avoid a merge. Restore the preserved work afterward, or report
   exactly what remains preserved and where.
5. Before calling a pull request ready, fetch once more, verify that the branch contains current
   `origin/main`, and state the verified base and head revisions in the handoff.

The shared objective of every agent working in this repository is to win the Alpaca AI Trading Agents Hackathon.

Evaluate product, engineering, trading, risk, deployment, and presentation decisions by how much they improve the probability of winning under the official judging criteria. Account equity and P&L matter, so agents must explicitly identify when a conservative choice materially limits competitive upside and propose an evidence-backed alternative.

Winning does not mean maximizing raw broker buying power or accepting uncontrolled ruin risk. Preserve the official rules, fixed account guard, defined-risk structures, deterministic sizing caps, reconciliation, auditability, and emergency exits. Within those hard constraints, prefer decisive changes with positive expected competition value over inactivity or conservatism by default.

For any material strategy or sizing recommendation, report:

- expected contribution to competition performance;
- worst-case defined loss and correlated exposure;
- evidence supporting the edge;
- the condition that blocks, reduces, or exits the risk; and
- how the result will be verified from the official competition account.

The fixed development and production account mapping is recorded in `docs/COMPETITION_ACCOUNTS.md` and must not be changed during the scoring period.

# Final-day standing authorization

As of 2026-09-03, Alex has granted standing authorization through the official competition equity lock for agents to implement, push, and deploy validated, in-scope Money Machine production changes without repeatedly requesting discretionary approval. Time-to-production is a competition constraint: do not pause a ready change merely to reconfirm an already authorized policy.

The earlier 11% daily-loss boundary and 12% correlated index-cluster limit are superseded for the remainder of 2026-09-03 by Alex's explicit final-day risk-on authorization. The authorized final-day policy disables daily-loss and competition-drawdown entry halts, raises both correlated index-cluster and total defined-loss limits to 24% of current equity, and permits one additional independently validated atomic defined-risk structure per already-used index underlying. This is a one-time competition policy and must not survive the 16:00 ET equity lock.

Every final-day directional debit spread retains a 2.10x opening-debit take-profit, 0.65x debit stop, and 45-minute maximum hold. New entries still end at 14:30 ET, forced flatten still begins at 15:15 ET, the internal flat target remains 15:45 ET, and the official equity lock remains 16:00 ET.

This standing authorization does not permit agents to remove the official-account fingerprint, paper-only transport, atomic defined-risk MLEG execution, the final-day 24% deterministic aggregate cap, reconciliation, data freshness, liquidity, event, lifecycle, order idempotency, new-entry cutoff, forced-flatten, audit, or emergency-exit controls. It also does not override any approval that the execution platform itself requires or authorize unrelated destructive, credential, billing, or external-account actions.

# Final-hour recovery mandate

As of 15:00 ET on 2026-09-03, Alex has authorized a final-hour recovery policy whose sole competition objective is to reach and lock at least $104,000 of official account equity. This section supersedes the earlier final-day per-structure sizing, structure-count, new-entry cutoff, and timing values only until the 16:00 ET equity lock. It must not be reused after the competition.

The strategy may allocate the full remaining 24% aggregate defined-loss budget to one independently validated, high-conviction, same-day SPY, QQQ, or IWM directional debit spread. Existing correlated defined loss counts against that budget. The selected structure must have fresh two-cycle directional confirmation, current liquid quotes, deterministic positive reward-to-risk, sufficient executable depth for the full quantity, and an exact invalidation and exit path. Do not manufacture a trade when those conditions are absent, alternate positions randomly, or submit overlapping orders while a parent is pending or unreconciled.

For this final-hour structure, the per-structure cap equals the remaining headroom under the 24% total and correlated-index caps. New entries may continue through 15:20 ET. Forced flatten begins at 15:35 ET, the required internal flat target is 15:50 ET, and the official equity lock remains 16:00 ET. The final-hour structure uses a 2.10x opening-debit take-profit, a 0.65x opening-debit stop, and a maximum hold ending no later than 15:35 ET. When verified official equity reaches $104,000, immediately close all exposure, block further entries, and preserve the result.

This mandate does not remove the official-account fingerprint, paper-only transport, atomic defined-risk MLEG execution, the 24% deterministic aggregate cap, reconciliation, data freshness, liquidity, event, lifecycle, order idempotency, audit, target lock, or emergency-exit controls. Deployment itself must not mutate broker state; only an ordinary scheduler cycle may trade.

# Expiring final-window amendment

As of 15:25 ET on 2026-09-03, Alex has authorized the ordinary scheduler to evaluate the full SPY, QQQ, and IWM directional auction on every five-minute cycle and submit at most one independently eligible atomic debit-spread entry per cycle. No fixed final-window entry count applies. Every entry must remain within authoritative remaining 24% correlated-index and total defined-loss headroom; no pending or unreconciled entry may overlap another.

New-entry authority includes the exact 15:45 ET boundary, forced flatten begins at 15:50 ET, the required broker-confirmed flat target is 15:57 ET, and the official 16:00 ET equity lock is unchanged. Each entry is sized only from live remaining headroom and its maximum hold is clamped to 15:50 ET. A stopped same-underlying setup may requalify only with fresh independent two-cycle confirmation; an identical stale signal remains blocked. This amendment expires at the equity lock and does not authorize manual broker orders or invalid candidates.

For the remainder of this final window, the ordinary production scheduler runs once per minute through the 16:00 ET lock. Each one-minute cycle may submit at most one eligible parent through the inclusive 15:45 cutoff; after that it continues lifecycle, reconciliation, target, stop, and forced-flatten work only. Repeated identical submitted snapshots, duplicate cycles, and overlapping pending parents remain fail-closed.
The scheduler lease TTL is 90 seconds during this window so a normal deploy or process replacement cannot leave the one-minute loop blocked behind the prior process's five-minute lease.

# Continuous production delivery

Production is continuously deployed during the competition. Every validated commit intended for `main` must be pushed and deployed promptly; agents must not accumulate completed, undeployed production commits.

For every production commit:

- Run the complete required quality gates before pushing, including formatting/lint, strict typing, migrations where applicable, and the full test suite.
- Deploy the dashboard and scheduler at the exact same Git SHA and verify both Render deploys reach `live`.
- If the commit contains a database migration, deploy the dashboard first, require its pre-deploy migration to complete successfully, and only then deploy the scheduler. Do not race a scheduler against unapplied schema.
- Verify the first ordinary production cycle after deployment: official competition account fingerprint, execution state, reconciliation, incidents, positions, working orders, defined-loss totals, and scheduler/dashboard health.
- A deployment must not itself create, cancel, replace, or otherwise mutate a broker order or position. Trading changes must occur only through an ordinary authorized scheduler cycle.
- Report the deployed SHA, service deployment identifiers, test evidence, first-passport verification, and any blocker. If a commit cannot be deployed, escalate immediately rather than silently leaving production behind.

## Response style

Use a short, direct, action-oriented voice in chat, tickets, issue updates, PR descriptions, and PR comments. Lead with the result or decision in one or two plain lines. Add only the details needed to act. Summarize verification in one short line with the outcome and any material gap; provide commands or logs only when needed for review or diagnosis. State blockers and next actions plainly. Keep required evidence, approval, and safety details, but make them easy to scan. Avoid corporate phrasing and long status narratives.

## Local development environment

When this project uses a database, first check its existing local instance and repository-specific setup. Local credentials are usually in gitignored config files, not the agent shell. Confirm file names from this repo's documentation without printing contents or secret values. Use the application's normal local command and never switch to production because a local or sandboxed connection failed. Mission Control documents machine-wide setup and safe diagnostics in `../MissionControl/docs/local-development-environments.md` and `../MissionControl/docs/local-mysql.md`.

## Render and PR defaults

- Use **AOB Workspace** for Render work. Do not ask which Render workspace to use each time. Verify the service before changing it; workspace selection alone does not authorize a production change.
- Push completed task branches and open or update their PRs without asking for push permission. When the work, required checks, and independent review are complete, mark the PR **Ready for review**. Do not leave a ready PR in draft. Merge in dependency order after the final gate recheck; do not self-approve.

## Personal reminders and owner-action issues

Treat personal reminders and owner-action issues as Alex's task list. Do not
close, unassign, or consolidate them during backlog cleanup. Close them only
when Alex confirms completion or the specific completion criteria have been
verified, and record that evidence in the issue. If completion is uncertain,
leave the issue open and preserve its assignment.

## Plain operational English

Use plain, precise English inspired by ASD-STE100 (Simplified Technical English).
This is a house style, not formal ASD-STE100 compliance.

- Lead with the outcome, current status or decision needed. Use active verbs,
  concrete nouns and short sentences. Give one action per instruction.
- Name the actor, action, object and condition. Use consistent terms, exact
  units, dates and identifiers. Define unfamiliar acronyms.
- Separate observed facts, assumptions and unknowns. State what was checked,
  what failed or remains unverified, who acts next and what would count as done.
- Remove filler, hype, vague summaries and needless repetition. Keep necessary
  context, evidence, caveats, safety limits and legal or technical precision.
- Apply this to agent briefs, prompts, task descriptions, reports, reviews,
  PR descriptions, runbooks, comments, errors and operational UI labels.
  Keep identifiers, code, quoted material, required wording and product voice
  intact. Adapt customer-facing prose to its audience and brand.

Example: "The patch passed 12 tests. Deployment is unverified. Check the live
revision before closing the task."

This writing rule never changes permissions, approval gates, tests, release
controls or the meaning of a signed policy.
