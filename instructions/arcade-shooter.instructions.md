---
name: arcade-shooter
description: "Project-wide guidance for building the Arcade Shooter web app. Use React, keep the scaffold small, and avoid backend, login, or online sync."
applyTo:
  - "web/**"
  - "Instructions.md"
  - "README.md"
---

Arcade Shooter is a simple browser-based arcade shooter.

This is a private demo project under the AuroraSideQuest family of weekend apps.

## Goal

Build a simple, fast arcade shooter web app.

The detailed game design is still pending. Until then, keep the project scaffold small and focused:

- React web app under `web/`
- Static hosting infrastructure under `infra/`
- GitHub Actions deployment workflow
- No backend
- No login
- No online sync

## Repo Name

`arcade-shooter`

## License

Do not add a license file.

This is a private demo project. No license means others do not have permission to use, copy, modify, or distribute the code.

## Gitignore

Use the same combined Node.js and app artifact ignore rules as `score-keeper`.

## Smallest Useful Version

The first version should only provide a mock web app shell. Gameplay details will come later.

## Suggested Tech

Use React for the web app.

Keep the app simple and readable.

## Testing Checklist

Manual test cases for the scaffold:

- App loads without runtime errors
- Mock screen renders the project name
- Deployment version stamp can be generated
- Production build completes

## Task Files

When creating task files under `task/`, make action items trackable with Markdown checkboxes.

Use:

- `[ ]` for incomplete action items
- `[x]` for completed action items

Prefer checklist-style acceptance criteria or implementation steps when the task has multiple pieces, so progress can be updated directly in the task file.

## Current Status

Scaffold / mock web app.

## Next Steps

1. Define the arcade shooter rules and controls.
2. Replace the mock screen with the playable game loop.
3. Add scoring and game-over behavior.
4. Add focused tests for game utility logic.
