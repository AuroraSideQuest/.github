# Finish Shared GitHub Feedback Templates

## Remaining work

This task continues the shared `.github` feedback template work after the initial files were created.

### Follow-up steps

- [ ] Confirm the target repos are under the same GitHub owner or organization.
- [ ] Confirm the `.github` repository is public so shared community defaults apply.
- [ ] Apply the shared templates to the target repos or confirm whether local repo `.github/ISSUE_TEMPLATE/` overrides should remain.
- [ ] Apply the template labels in the target repos once the labels exist:
  - `feedback`
  - `bug`
  - `feature-request`
  - `needs-triage`
  - `agent-ready`
- [ ] If Discussions are enabled, add a `feedback` discussion category.
- [ ] Convert or summarize useful Discussions into Issues when they become actionable.
- [ ] Define the agent intake query for issues that should be processed automatically.
- [ ] Define triage labels and their usage: `needs-triage`, `agent-ready`, `duplicate`, `blocked`, `not-planned`.
- [ ] Add a short triage note explaining when feedback should be turned into implementation tasks.

## Notes

This repo-level task is intentionally stored under `.github/tasks` so the shared template implementation is managed centrally rather than in a single target repo.
