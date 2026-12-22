# Project memory

## Product intent & audience

- Portfolio website showcasing the developer's work; visitors view featured projects.
- Each project presents a short description plus a tools/technologies tag list (e.g., Python, TensorFlow, React, Node.js).
- User favors concise, punchy copy — one-line project summaries rather than longer blurbs.

## Brand personality & voice

- Professional developer-portfolio tone; brief, scannable text.

## Visual design & UX direction

- "Featured Projects" section uses a card layout: title, short description, and tech tags beneath.
- Tech stack rendered as small tag/chip elements per project.

## Decisions, constraints & rationale

- Project descriptions were shortened to one-liners at user request; tech tags intentionally kept unchanged.
- Vite + React stack; builds are validated after content edits.

## Open questions & assumptions

- Assumed "small description" meant condensing existing text, not removing or restructuring it — confirm if user wants a different interpretation.
- Number of featured projects currently appears to be three; may grow.