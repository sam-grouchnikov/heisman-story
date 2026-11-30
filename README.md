Digital storyboard for John Heisman

This is a digital story website that tells John Heisman's story and emphasizes his impact on college football.

Before, During, and After Georgia Tech.

## Run locally

Serve the project directory with any static HTTP server. For example, from the
project directory run `python3 -m http.server 8000` and open
`http://localhost:8000/`.

To deploy, publish `index.html` and the `src/` and `public/` directories together.
The site has no package installation or build step.

Edit the introduction and overview in `index.html`, the timeline stories in
`src/events/`, and the Works Cited entries in `src/worksCited.js`.

## Touch display version

Open `/display/` on the static site. This version renders the introduction,
24 timeline events, quiz answers, and sources as HTML. It uses native browser
scrolling and links and runs without JavaScript.

After editing the story, run `node scripts/build-display.mjs` and commit the
regenerated `display/index.html`. Vercel serves the checked-in page directly.

## Animated upload bundle

The main page loads the checked-in `src/site.js` as a classic browser script.
After editing the JavaScript or event data, regenerate it from the project root:

```sh
npx --yes esbuild@0.25.12 src/main.js --bundle --format=iife --target=es2017 --legal-comments=none --outfile=src/site.js
```

For a file upload, package `index.html`, `display/`, `public/`, and
`src/App.css`, `src/index.css`, `src/fonts.css`, and `src/site.js`. Preserve
their paths and open the top-level `index.html`. Vercel serves these same files
from the repository root with no install or build step.
