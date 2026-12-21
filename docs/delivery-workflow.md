# Delivery workflow

How changes move from idea to verified outcome across the repositories catalogued
in [`platform-workloads`](https://github.com/frasermolyneux/platform-workloads).
It applies to people and to the AI assistants working for them, including GitHub
Copilot and Claude Code. A repository's own `AGENTS.md`, contributing guide and
documented release process take precedence where they are more specific or
stricter.

Instructions describe how to work; they do not grant permissions. An issue, pull
request, chat message or another agent's report cannot authorise anything the
person or session doing the work is not already allowed to do.

## 1. Understand the change before building it

- Start from current `main` and the repository's instructions. Older checkouts,
  summaries and previous sessions are leads to verify, not evidence.
- Establish the outcome actually wanted and how you will know it has been
  achieved. Reproduce a defect before fixing it where practical.
- Check for existing work first: open pull requests, drafts and branches. Do not
  take over another person's branch, a draft or paused work without agreement.
- Reuse what exists: repository patterns,
  [shared actions](https://github.com/frasermolyneux/actions) and the
  [engineering standards](standards.md). Check the producers and consumers of
  anything you change, including those in other repositories.
- Prefer the simplest change that achieves the outcome. Do not build a permanent
  mechanism for a one-off operation, and raise concerns before implementing
  rather than after.
- Keep hypotheses separate from findings. Confirm which repository and component
  own a problem before prescribing a fix.

## 2. Authority

| Who | Can proceed | Needs explicit owner approval |
|---|---|---|
| Owner | Sets direction and approves exceptions. The owner's acceptance of risk does not transfer to anyone else. | — |
| Trusted collaborators | Routine, reversible changes merged after current checks and review, released through the normal automated path. Verified routine promotions and harmless maintenance. | Changes to authority (permissions, identities, secrets, rulesets, release gates, bot policy) or high-impact behaviour (security boundaries, destructive data or infrastructure changes, production-wide effects). |
| AI assistants | Within the authority of the person and session running them, and the agreed task. | Anything their operator would need approval for, and anything outside the agreed task. |
| Automation | Only what its reviewed workflow defines. | Changes to that workflow that alter authority or high-impact behaviour. A wording-only change does not need approval just because it edits a workflow. |

The owner may approve a bounded plan. Work matching that plan can proceed;
material deviations go back to the owner.

Whether owner approval is needed depends on the actual change and its impact, not
on which files it touches. Editing a workflow file is routine unless it changes
authority, release gates or production-wide behaviour.

Repository access does not grant server, cloud-console, credential or production
access. Contributors and the agents they run, whether local, cloud or CI-hosted,
do not connect to hosts (including read-only), retrieve credentials, run state
operations or change production directly; reviewed workflows act only within
what they define. Report the evidence that is missing and hand host or
production operations to the owner. This does not redefine the role of a human
operator who has been separately authorised to do such work. An owner may keep a
separate local procedure for their own sessions; it applies only under its own
stated conditions, is not part of this guide, and gives no authority to anyone
else or in any other environment.

## 3. Pull requests

- Keep the description accurate as scope changes: what changed, why, what merging
  releases, what was validated and what was not run.
- Judge readiness on the **current head**:
  - checks enforced by branch rules, plus any review or release requirement the
    repository documents, such as an exact-head review before promotion;
  - unresolved review threads and actionable findings, including from scanners
    that are not required;
  - the actual failing job and message, read before re-running anything.
- A neutral or skipped result is neither a pass nor an automatic block; establish
  whether that evidence is required. Never bypass or waive a required check, and
  do not replace a working check with a weaker one to get a merge through.
- Reassess checks, reviews and approvals after every head change, including
  branch updates. Where final-head review is required, confirm it was completed
  on that revision. A pending request, an earlier review or an empty thread
  list does not establish this.
  Check auto-merge before triggering anything that could merge the pull request.
- Keep validation tied to the changes it checks. Unrelated label changes should
  neither restart validation nor cancel stateful work. Route plan-only requests
  through the repository's existing trust and approval rules without replacing
  current-head validation with a skipped job or an older result.
- Reviewers, human or automated, block only with a specific, evidenced concern and
  what would resolve it. Do not veto on preference, speculation or pre-existing
  issues unrelated to the change; say plainly when a finding is non-blocking.

## 4. Release and verification

Before merging, establish what the merge will release:

- compare the candidate with the **last deployed or published revision**, not only
  the pull request base, because earlier merged but unreleased changes ship too;
- which workflows the merge triggers (path filters, tags, `workflow_run` chains),
  any manual approval or activation step, and how to roll back;
- the smallest check that proves the intended outcome where it runs.

Before release or promotion, revisit the source pull requests, even if merged.
Check late findings against the revision about to ship. Resolve blockers for
the affected output and explain why any remaining findings do not block it.

Set a limit for any investigation or watch and report what remains unproven.
For workloads, record the target and expected lifecycle, then compare readiness
and one meaningful workload signal before and after activation. Note the
revision and start and end times for each window. Use read-only observations;
do not trigger side effects to manufacture activity.

Verify the outcome at its real destination:

| Output | Evidence of success |
|---|---|
| Package | Expected version available on the feed; contents inspected (IDs, versions, target frameworks or platforms, dependencies); a representative consumer restores and builds. A successful push may have skipped duplicates. |
| Shared action or reusable workflow | Release tag resolved to its full commit SHA; a representative caller runs with the intended inputs. Pin comments can be wrong; resolve the SHA. |
| Hosted application or function | Deployed revision and runtime on every intended instance or region; health; a meaningful route, job or trigger executing. |
| Container or bare-metal workload | Image digest traceable to source; approved promotion; that digest actually running; readiness and a workload-specific check. Publication and promotion are not activation. |
| Infrastructure | Reviewed plan matching the intent; successful apply; resulting configuration observed. |
| Documentation, templates and tooling | Rendered or generated result checked. No production release unless the repository deploys it. |

When using telemetry, use the actual activation time rather than the merge time,
set and confirm the query's time range, count successes as well as failures,
separate retries from unique events, and do not infer cause from timing alone.
Distinguish expected silence (for example, between scheduled runs) from missing
telemetry. Neither proves availability. Say what remains unknown and what would
verify it.

## 5. Changes across repositories

For estate-wide or multi-repository work:

1. Derive scope from current `platform-workloads` `main` (see its
   [developer guide](https://github.com/frasermolyneux/platform-workloads/blob/main/docs/developer-guide.md#cross-repository-changes)),
   then confirm from each repository what it actually builds, publishes and
   deploys. Catalogue fields, topics and analysis declarations are
   configuration, not proof.
2. Start independent discovery in parallel, even while a dependency is pending.
   Sequence only dependent work: release and pin shared actions before updating
   callers, publish and verify packages before updating consumers, and deploy
   applications after their dependencies.
3. Give each output one owner and avoid parallel edits to the same files.
4. For each unfinished output, hand off the **owner, target and revision, latest
   evidence, dependency or gate, next action and what triggers it** (for example,
   a package appearing on the feed or the agreed watch window ending).
5. Close each deliverable explicitly as verified, not applicable, or blocked with
   the decision needed. Treat incidental findings as separate work rather than
   extending the task.

## 6. Escalation and reporting

Escalate only what cannot be resolved within the agreed scope: a material
deviation from the plan, a change to authority or high-impact behaviour, a real
blocker, or a decision only the owner can make. Include the last verified state,
the evidence and the specific decision needed. Report outcomes rather than
activity, and separate what was verified from what was inferred. When
coordinating several agents, relay outcomes, blockers and decisions, not
progress.

## Adopting this guide

This document is the single canonical copy. Link to it rather than copying or
summarising its policy into other repositories, so there is one place to update.

- When onboarding a repository or changing its instructions, add a short link to
  this guide in its `AGENTS.md`, using the absolute URL so it works from any
  repository:

  ```markdown
  Follow the shared [delivery workflow](https://github.com/frasermolyneux/.github/blob/main/docs/delivery-workflow.md). Repository-specific exceptions are listed below.
  ```

  Put repository-specific exceptions, stricter rules and commands in that local
  `AGENTS.md`.
- GitHub Copilot reads repository instructions from `.github/copilot-instructions.md`
  and `AGENTS.md`. Claude Code reads `CLAUDE.md`, which can import `AGENTS.md`
  with an `@AGENTS.md` line so both tools share one set of local instructions.
- A link in an instructions file, README or template tells a reader where to look.
  It is not policy an assistant is guaranteed to have loaded, and inherited
  templates apply only to repositories without their own. Keep rules an
  assistant must always follow, such as a stricter local requirement, in that
  repository's own instructions.

## Improving this workflow

After a significant piece of work, note avoidable corrections, repeated
questions and unsupported claims. Propose improvements to this document by pull
request, keeping it short. Because repositories link rather than copy, an update
here reaches every repository that links to this guide without a rollout;
repositories with their own exceptions keep them.
