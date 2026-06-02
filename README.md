# Shared GitHub Community Templates

This repository provides shared issue templates, discussion templates, support documentation, and repo guidance for the organization.

## Purpose

- Offer consistent, GitHub-native feedback intake across repos.
- Make issues easier for users to submit and easier for agents to parse.
- Keep issue structure predictable with stable form field IDs.
- Document shared label conventions and override behavior.

## Contents

- `ISSUE_TEMPLATE/` — shared issue forms for feedback, bug reports, and feature requests.
- `DISCUSSION_TEMPLATE/` — optional discussion template for open-ended ideas.
- `SUPPORT.md` — guidance for users on when to use each form.
- `instructions/` — repo-level Copilot guidance for other projects.

## How it works

GitHub applies templates from a public `.github` repository at the org level. Repos may still override defaults with their own local `.github/ISSUE_TEMPLATE/` files.

## Label conventions

- `feedback` — general product feedback and usability notes.
- `bug` — reproducible software defects.
- `feature-request` — requests for new features or improvements.
- `needs-triage` — issue still needs review and classification.
- `agent-ready` — issue is ready for automated processing or implementation planning.
- `duplicate` — issue already exists elsewhere.
- `blocked` — issue cannot move forward until another dependency is resolved.
- `not-planned` — issue will not be implemented.

## Notes

- Keep form fields stable to help agents parse issue bodies reliably.
- Avoid requiring sensitive or private information.
- Keep required fields minimal so users are not discouraged from submitting feedback.
- Use the discussion template only for open-ended ideas; actionable bugs and feature requests should stay in Issues.
