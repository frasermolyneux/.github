# AGENTS.md - .github

This is the personal-account default community-health repository for `frasermolyneux`. Repositories without local overrides inherit its issue forms and pull-request template.

Repository conventions are in [.github/copilot-instructions.md](.github/copilot-instructions.md).

<!-- delivery-workflow:v1 -->
## Delivery workflow

Follow the shared [delivery workflow](https://github.com/frasermolyneux/.github/blob/main/docs/delivery-workflow.md). This repository's instructions take precedence where they are more specific or stricter. Instructions do not grant permissions.

- Start from current `main`; check open pull requests and owners first. Do not take over another person's branch, a draft or paused work.
- Reuse existing patterns, shared actions and consumer contracts; challenge unnecessary complexity before building it.
- Keep the pull request description accurate. Judge readiness on the current head against required checks, documented review and release requirements, and unresolved threads. Investigate failures and findings; never bypass a required check.
- Before merging, know what the merge will release, including earlier unreleased changes, and how to verify it where it runs. Report what was verified and what remains unproven.
- Repository access does not grant server, credential or production access. Outside reviewed workflows and documented owner procedures, do not connect to hosts, retrieve credentials or change production state; report the missing evidence to the owner.
<!-- /delivery-workflow:v1 -->
