# Srinath Komanduri Website — Version 4

This version removes the `OrbitControls` dependency that caused the browser error:
`Failed to resolve module specifier "three"`.

The viewer imports only the Three.js module from jsDelivr and implements pointer-drag rotation and wheel zoom directly. It renders a conceptual procedural porous lattice; it is not the user's actual CAD model.

## Deploy
1. Open the GitHub repository.
2. Add file → Upload files.
3. Upload this `index.html` to the repository root, replacing the old file.
4. Commit to `main`.
5. Wait for GitHub Pages deployment to complete.
6. Open the site and hard-refresh with Ctrl+Shift+R.

An internet connection is required to load Three.js from the CDN.
