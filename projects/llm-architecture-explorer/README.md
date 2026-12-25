# LLM architecture explorer (built site)

Live at `/Portfolio/projects/llm-architecture-explorer/`. This folder is build
output: `index.html` and `assets/` are generated, so do not edit them by hand.
Unlike the other project pages, the source (React, three.js, Vite) is not in
this repository.

To update, in the source project (Node 22 or newer):

    npm ci && npm test && npm run build

Then replace `index.html` and `assets/` here with the contents of `dist/`, and
copy `src/assets/fonts/OFL.txt` (the Instrument Sans licence) into `assets/`.
Delete the old `assets/` first: file names contain a content hash.
Paths are relative (`base: './'`), so no path setting is needed.
