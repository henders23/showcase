# Learning apps showcase

A single page that shows the AI-built learning apps by Paul Hendrie, each with a screenshot, a short description and a link to the live app.

It is a static site: `index.html` plus the screenshots in `images/`. There is no build step, so it can be served as it is (GitHub Pages, Vercel or any static host).

## Adding or changing an app

Each app is one `<article>` card in `index.html`, inside one of three sections:

- **Language & literacy** (`#language`)
- **Across the disciplines** (`#disciplines`)
- **Coaching, CPD & tools** (`#coaching`)

To add an app, copy a card, change its title, tag, description and both links, and add a 1200×750 screenshot to `images/`. Update the "apps live" count in the hero as well.
