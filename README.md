# Srinath Komanduri Website — Version 5

Fixes the invisible scaffold in Version 4 by explicitly aiming the Three.js camera at the model origin with `camera.lookAt(0, 0, 0)`.

## Deploy
1. Upload this `index.html` to the root of the GitHub Pages repository, replacing the existing file.
2. Commit to `main`.
3. Wait for the Pages workflow to finish.
4. Hard refresh the live site with Ctrl+Shift+R.

This viewer displays a conceptual procedural lattice, not the user's actual CAD geometry.
