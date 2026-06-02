# Create Shared GitHub Feedback Templates

## Goal

Create a public `.github` repository under the same GitHub org as the target repos, then add shared community files that give users a low-effort, structured way to submit feedback that agents can parse later.

The preferred path is boring and GitHub-native: issue forms for actionable feedback, optional discussion forms for open-ended ideas, and stable labels so future agents can search, summarize, and convert feedback into implementation tasks.

## Product Direction

Feedback should be easy for users to submit and easy for agents to process. The forms should avoid long prose prompts and should produce consistent markdown sections with predictable field names.

The shared `.github` repo should be the default source of truth for common community templates. If either target repo already has local issue templates, keep the override behavior explicit and copy the feedback form locally only when needed.

## Files to Create

In the new public `.github` repo:

```text
.github/
  ISSUE_TEMPLATE/
    user-feedback.yml
    bug-report.yml
    feature-request.yml
    config.yml
SUPPORT.md
README.md
```

Optional, if GitHub Discussions are enabled:

```text
.github/
  DISCUSSION_TEMPLATE/
    feedback.yml
```

## Progress Checklist

### Repository Setup

- [x] Create a public repository named exactly `.github` under the same GitHub owner or organization as the target repos.
- [ ] Confirm the target repos are under that same owner or organization.
- [ ] Confirm the `.github` repo is public, because shared community defaults do not apply from a private `.github` repo.
- [ ] Check whether either target repo already has `.github/ISSUE_TEMPLATE/`.
- [ ] Decide whether each repo should inherit shared issue templates or keep local templates.

### Issue Forms

- [x] Add `.github/ISSUE_TEMPLATE/user-feedback.yml`.
- [x] Add `.github/ISSUE_TEMPLATE/bug-report.yml`.
- [x] Add `.github/ISSUE_TEMPLATE/feature-request.yml`.
- [x] Add `.github/ISSUE_TEMPLATE/config.yml` with clear template chooser entries.
- [x] Keep form field IDs stable so agents can parse issue bodies reliably.
- [x] Keep required fields minimal so users are not discouraged from submitting feedback.
- [x] Avoid collecting sensitive personal data, secrets, private account details, or unnecessary contact info.

### User Feedback Form

- [x] Collect feedback type.
- [x] Collect a short summary.
- [x] Collect context or steps.
- [x] Collect expected behavior.
- [x] Collect actual behavior.
- [x] Collect version, commit, build, or `unknown`.
- [x] Collect screenshots, logs, or links as optional supporting evidence.
- [ ] Apply `feedback` and `needs-triage` labels from the template once those labels exist in the target repos.

### Bug Report Form

- [x] Collect a concise bug summary.
- [x] Collect reproduction steps.
- [x] Collect expected behavior.
- [x] Collect actual behavior.
- [x] Collect browser, device, OS, or runtime environment.
- [x] Collect logs or screenshots.
- [ ] Apply `bug` and `needs-triage` labels from the template once those labels exist in the target repos.

### Feature Request Form

- [x] Collect the user problem before the proposed solution.
- [x] Collect the requested behavior.
- [x] Collect alternatives or workarounds tried.
- [x] Collect priority or impact in a lightweight way.
- [ ] Apply `feature-request` and `needs-triage` labels from the template once those labels exist in the target repos.

### Shared Support Docs

- [x] Add `SUPPORT.md` that points users to the correct feedback, bug, and feature request forms.
- [x] Add `README.md` explaining that the repo provides shared GitHub community defaults.
- [x] Document the label conventions for `feedback`, `bug`, `feature-request`, `usability`, `needs-triage`, and `agent-ready`.
- [x] Document that local `.github/ISSUE_TEMPLATE/` files in a target repo override the shared defaults.

### Optional Discussions

- [x] If Discussions are enabled, add a `feedback` discussion category.
- [x] Add `.github/DISCUSSION_TEMPLATE/feedback.yml` for open-ended ideas and product conversation.
- [x] Keep actionable bugs and implementation-ready requests in Issues, not Discussions.
- [x] Convert or summarize useful Discussions into Issues when they become actionable.

### Agent Workflow

- [ ] Define the agent intake query: open issues with `label:feedback` or `label:agent-ready`.
- [ ] Define triage labels: `needs-triage`, `agent-ready`, `duplicate`, `blocked`, and `not-planned`.
- [ ] Make the expected issue body structure predictable enough for agents to summarize repeated themes.
- [ ] Add a short triage note explaining when to turn feedback into implementation tasks.

## Acceptance Criteria

- Opening a new issue in each target repo shows the shared feedback template, unless that repo intentionally uses local templates.
- Feedback issues are structured with predictable headings and stable form field IDs.
- Feedback issues can be found with `label:feedback`.
- Implementation-ready feedback can be found with `label:agent-ready`.
- Users can submit feedback with minimal effort and without understanding the internal development process.
- Agents can parse the submitted issue body and convert it into a summary, implementation task, or follow-up question.

## Non-Goals

- Do not introduce a custom feedback backend.
- Do not add a paid feedback platform unless GitHub-native feedback becomes too noisy or hard to triage.
- Do not require users to provide private or sensitive information.
- Do not replace repo-specific templates that are intentionally different.
- Do not build automation beyond the shared templates until the manual workflow proves useful.
