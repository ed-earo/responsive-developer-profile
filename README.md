# Responsive Developer Profile

A self-contained profile card built with HTML, CSS, and JavaScript. All profile details and contact links are placeholders.

## Run locally

Open `index.html` in a modern browser. No installation, build step, or server is required.

## Features

- Responsive layout for desktop and mobile screens
- Light and dark themes with a saved preference and system-theme fallback
- Skill filters for languages, frameworks, and tools, with live result counts
- Keyboard-accessible controls and a screen-reader status announcement
- Placeholder email and GitHub links

## Project files

- `index.html` contains the page, styles, and scripts.

## Manual checks

1. Toggle between light and dark modes. Reload to confirm the preference persists when browser storage is available.
2. Select each skill category and confirm the visible cards and result count match.
3. Return to All and confirm all seven skills appear.
4. Resize the browser to a narrow width and check that the cards and controls remain readable.
5. Use Tab and Enter to operate the controls and check visible focus indicators.

## Customization

Edit the profile text, links, and skill cards in `index.html`. Each skill card has a `data-category` attribute used by the filter. The filter counts are calculated from the cards.

The example email and GitHub URL are placeholders. Replace them only if you intend to publish your own contact information.
