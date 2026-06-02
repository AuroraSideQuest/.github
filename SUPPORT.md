# Support and Feedback

This repository provides shared community defaults for issue intake across the organization.

## When to use these forms

- Use the **Bug Report** form for reproducible errors, crashes, or broken behavior.
- Use the **Feature Request** form for new functionality, improvements, or product ideas.
- Use the **User Feedback** form for general product feedback, usability notes, and unscripted experiences.
- Use the **Product Feedback** discussion template only for open-ended ideas and high-level input if Discussions are enabled.

## Issue templates

- `ISSUE_TEMPLATE/user-feedback.yml`
- `ISSUE_TEMPLATE/bug-report.yml`
- `ISSUE_TEMPLATE/feature-request.yml`

## Discussion template

- `DISCUSSION_TEMPLATE/feedback.yml`

## Best practices

- Keep reports concise and actionable.
- Provide steps to reproduce bugs whenever possible.
- Describe the expected behavior before the actual behavior.
- Avoid attaching screenshots or logs unless they help explain the issue.
- Do not include sensitive personal data, secrets, or private account details.

## Override behavior

A target repository can define its own `.github/ISSUE_TEMPLATE/` files. When a repo has local issue templates, those local templates override the shared defaults from this repository.

## Labels

These shared templates assume the following labels are available in the target repos:

- `feedback`
- `bug`
- `feature-request`
- `needs-triage`
- `agent-ready`
- `duplicate`
- `blocked`
- `not-planned`

If a target repo does not have these labels yet, add them before relying on the issue templates.
