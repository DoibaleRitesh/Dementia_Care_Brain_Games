# Project memory

## Product intent & audience

- Web app "Dementia Care Brain Games" for people living with dementia (plus their caregivers/supporters).
- Core features: 8 games, profile dashboard with progress tracking, support resources section, scientific research documentation.
- Auth is optional, not a gate: anonymous visitors can play all games immediately; sign-in unlocks only private features (progress dashboard, saved progress).

## Brand personality & voice

- Name applied consistently across header, footer, profile, research section, and browser tab title.
- Tone inferred: warm, accessible, trustworthy — blends playfulness with clinical credibility.

## Visual design & UX direction

- Emphasis on readability and simplicity; layout kept compact so the site name stays legible in header/footer.
- Built with Vite + React, Tailwind CSS, lucide-react icons, `@/` path alias (see `.bolt/prompt` for global instructions).
- Auth flow: dedicated sign-in/registration screen; small loading animation during auth/state loads; sign-out control in the header.
- Anonymous mode hides (rather than disables) private facilities: progress dashboard and saved-progress UI are removed from anonymous navigation; games, support, and research sections remain fully available.

## Decisions, constraints & rationale

- Brand name "Dementia Care Brain Games" replaced all previous placeholder names — keep future sections consistent.
- Auth architecture: private per-account progress table; legacy shared demo progress preserved untouched. All progress reads/writes are scoped to the signed-in account.
- Anonymous users must not trigger any protected-data requests (no fetches to progress endpoints when signed out).
- Signing out explicitly closes the sign-in panel to prevent it auto-reopening as an edge case.
- The name entered at registration is shown throughout the profile experience (not just the email handle).
- Avoid dependency additions for UI themes/icons unless necessary (per `.bolt/prompt`).

## Open questions & assumptions

- Assumed the 8 games, dashboard, resources, and research docs are already scaffolded; their design details are not yet in memory.
- Unconfirmed: accessibility requirements specific to dementia users, full game list, and progress-tracking data model details (fields for completed rounds, favorite games, activity totals).
- Unconfirmed: whether anonymous progress should be kept locally (e.g. localStorage) or discarded; currently anonymous play leaves no trace.
- No password-reset or account-recovery flow has been discussed yet.
- Unclear whether anonymous users should be gently prompted to sign in after some engagement threshold.