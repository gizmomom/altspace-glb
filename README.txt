MINIMAL MODERN VILLA — ALTSPACEVR WORLD PAGE

For a new world on altvr.app, use index.html as the world page.
If the form accepts an HTML upload, upload index.html by itself.
It creates the ground, places the local player at a spawn point and
loads the villa with colliders from the public GitHub GLB URL:

https://raw.githubusercontent.com/gizmomom/altspace-glb/main/Minimal_Modern_Villa.glb

If the form requires a URL instead of an HTML file, use the GitHub
Pages URL after Pages has been enabled for main / (root):

https://gizmomom.github.io/altspace-glb/index.html

Do not use a GitHub blob/preview URL as the world page. The GLB is
self-contained and does not need separate textures or a ZIP upload.

Version 3: HTML-only startup. Does not request a missing asset.world bundle; creates geometry at bs-loaded, and places the player at unity-loaded.

The page requires Altspace's injected window.BS runtime. An ordinary
browser won't render the villa. No Unity installation or external SDK
script is required for using the page by itself with a compatible
Altspace world-page loader.

Defaults: 80 x 80 m solid ground at Y=0; villa at (0,0,18), original
scale; local arrival near (0,0,0); non-convex static model colliders.
Uses world lighting. Glass can block passage; doors aren't animated.
No edge barriers. Not tested in the live Altspace client.

Docs: https://altvr.app/docs/
