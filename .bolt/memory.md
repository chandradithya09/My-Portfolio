# Project memory

## Product intent & audience

- Personal developer portfolio for Gaddipati Chandradithya; audience is recruiters/visitors evaluating the developer's work.
- Sections: Hero (intro + photo + headline), About Me (journey, skills foundation in C/Java/Python/SQL, education timeline — B.Tech CSE at MLRITM, Intermediate, SSC with scores), Highlights (key strengths), Skills (categorized), Featured Projects (three cards), Contact, Footer.
- Three showcased projects:
  1. **AI Driven Cybersecurity Threat Detection in Cloud Environments** — ML/anomaly-detection real-time cloud threat detection; no live demo (ML/AWS/Azure based).
  2. **Real-time Chat Application** — instant messaging, auth, responsive UI; live demo link.
  3. **Smart Expense Tracker** — spending dashboard; live demo link.
- Project cards include descriptions, tech tags, key features, and demo links where available.
- Includes resume download (PDF) and smooth header navigation.

## Brand personality & voice

- Professional, concise, achievement-oriented tone suitable for a portfolio/CV-style site.

## Visual design & UX direction

- Dark theme with a pink accent color.
- Glass-style cards; uncluttered card/section layouts for showcasing work.
- Subtle scroll-reveal animations and hover effects; smooth scrolling navigation.
- Fully responsive across mobile and desktop.
- Tailwind CSS confirmed as the styling framework (both portfolio and showcased projects).

## Decisions, constraints & rationale

- Framework stack: Vite + React.
- Deployed showcased projects use Vercel; project descriptions pair each project with tools/tech tags (Python, TensorFlow, Socket.io, Tailwind, etc.).

## Open questions & assumptions

- Unknown: theming customization preferences beyond current dark/pink scheme, whether project data is hardcoded or fetched from a CMS/API, and desired future additions (blog, testimonials, etc.).