---
name: score-keeper
description: "Project-wide guidance for building the Aurora Volley Quest iOS scorekeeper app. Use native SwiftUI, keep the app simple, and follow the volleyball scoring rules and UI requirements in the repo instructions."
applyTo:
  - "**/*.swift"
  - "Instructions.md"
  - "README.md"
---

This repository is a simple iOS volleyball scorekeeper app.

Key project rules:

- Use native iOS with SwiftUI.
- Keep the UI simple and readable.
- Do not add login, backend, online sync, team management, serving/rotation tracking, or support for other sports.
- Do not add a license file; this is a private demo project.

Main app behavior:

- Main screen is split vertically into two equal sides.
- Left side is Red team, right side is Blue team.
- Each side shows the team name, current score, and a large touch target covering the full side.
- Tap a side to increase that team's score by 1.
- Swipe down on a side to decrease that team's score by 1.
- Scores may never go below 0.

Volleyball scoring rules:

- Default target score: 21.
- Default win-by value: 2.
- Default max score: 23.
- A team wins when it has at least the target score and leads by the win-by value.
- If max score is reached, the leading team wins even without a 2-point lead.
- Examples: 21-19 wins, 21-20 does not win, 22-20 wins, 23-22 wins.

Winning and reset behavior:

- Clearly show when a team has won and the game is over.
- Prevent accidental extra scoring after win or make it obvious the game is finished.
- Provide a reset action that clears both scores to 0.
- Confirm with the user before resetting the score.

Settings and persistence:

- Add a simple settings screen for:
  - Target score
  - Win-by value
  - Max score
  - Red team name
  - Blue team name
- Use local storage for settings and game state as appropriate.
- Settings should have reasonable defaults.

Testing focus:

- Confirm taps increment the correct team.
- Confirm swipe-down decrements the correct team.
- Confirm score never goes below 0.
- Confirm win detection matches the default rules.
- Confirm reset clears scores and requires confirmation.
- Confirm settings update scoring rules and team names.
