# Collaborative Perception Atlas (built site)

Live at `/Portfolio/projects/collaborative-perception-atlas/`. This folder is
build output: everything except this README and `assets/OFL.txt` is generated,
so do not edit it by hand. The source (React, three.js, Vite) is not in this
repository.

To update, in the source project (Node 22.12 or newer):

    npm ci && npm test && npm run build

Then replace the contents of this folder with `dist/`, keeping this README and
`assets/OFL.txt` (the Instrument Sans licence). Remove the old files first:
names contain a content hash. Paths are relative, so no path setting is needed.
