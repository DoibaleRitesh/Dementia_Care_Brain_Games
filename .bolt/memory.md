# Project memory

## Product intent & audience

- Web app "Dementia Care Brain Games" for people living with dementia (plus their caregivers/supporters).
- Core features: 8 games, profile dashboard with progress tracking, support resources section, scientific research documentation.
- Auth is optional, not a gate: anonymous visitors can play all games immediately; sign-in unlocks only private features (progress dashboard, saved progress).
- Game roster: Picture Pair Match (animal pairs), Gentle Word Search, Color & Shape Sequence, Everyday Category Sort, Spot the Different Tile, Familiar Phrase Builder, Number Path Order, Daily Routine Sequencer.

## Brand personality & voice

- Name applied consistently across header, footer, profile, research section, and browser tab title.
- Tone inferred: warm, accessible, trustworthy — blends playfulness with clinical credibility.

## Visual design & UX direction

- Emphasis on readability and simplicity; compact layout keeps the site name legible in header/footer.
- Built with Vite + React, Tailwind CSS, lucide-react icons, `@/` path alias (see `.bolt/prompt` for global instructions).
- Game library cards each carry distinct theme artwork matching their content (animals, word tiles, geometric shapes, household objects, patterns, phrases, numbers, daily routines).
- Playing a game opens a large square play box as the main play area. The box embeds the game's own artwork so the active game stays visually connected to its library card, overlaid with the game title and level indicator. Interactive challenge, answer feedback, and 30-level progress live inside this box.
- Touch-friendly choices, visual feedback, progress indicators, and completion scoring throughout games.
- Auth flow: dedicated sign-in/registration screen; small loading animation during auth/state loads; sign-out control in the header.
- Anonymous mode hides (rather than disables) private facilities: progress dashboard and saved-progress UI removed from anonymous navigation; games, support, and research remain fully available.

## Decisions, constraints & rationale

- Game artwork is the source of truth for each game's visuals: the active game image is reused inside the large play box rather than showing generic art, keeping visual continuity between library card and play mode.
- Generic card artwork was replaced with game-specific visuals when the previous set's images no longer matched.
- Each game runs on the shared 30-level challenge board with per-game themes and choice visuals; a leftover color helper from the previous game set was removed as dead code.
- Auth architecture: private per-account progress table; legacy shared demo progress preserved untouched. All progress reads/writes scoped to the signed-in account.
- Anonymous users must not trigger protected-data requests (no fetches to progress endpoints when signed out).
- Signing out explicitly closes the sign-in panel to prevent auto-reopening.
- The name entered at registration is shown throughout the profile experience (not just the email handle).
- Avoid dependency additions for UI themes/icons unless necessary (per `.bolt/prompt`).

## Open questions & assumptions

- Assumed dashboard, resources, and research docs remain scaffolded; their design details are not yet in memory.
- Unconfirmed: dementia-specific accessibility requirements, and progress data model details (completed rounds, favorite games, activity totals).
- Unconfirmed: whether anonymous progress should persist locally (e.g. localStorage) or be discarded; currently anonymous play leaves no trace.
- No password-reset or account-recovery flow discussed yet.
- Unclear whether anonymous users should be prompted to sign in after an engagement threshold.
- Unconfirmed: whether each of the 30 levels per game has distinct content/themes or recycles item pools.