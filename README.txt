MINIMAL MODERN VILLA — ALTSPACEVR CREATOR SDK

Included:
  index.html                 Altspace world page
  Minimal_Modern_Villa.glb   Villa model (original embedded textures)

HOW TO USE
Unzip this package. Keep both files in the same directory.
Option A: In a configured Creator SDK Unity project, put both files
in Assets/WebRoot/ (back up any existing index.html before replacing it).
Use the Creator SDK setup and Play mode to test, then publish the world.
Option B: If you use an externally hosted Altspace world page, serve both
files at the same HTTPS directory and use that index.html URL as the page.
The GLB URL must return the actual binary GLB, not a login page.

The HTML requires the Altspace Creator SDK runtime; opening it in an
ordinary browser will not display a 3D scene. No external SDK script is
needed: the space browser injects BS.

Defaults:
- 80 x 80 m ground with a static BoxCollider, top at Y=0.
- Villa centered at (0,0,18), original scale; origin remains clear.
- Non-convex static model mesh colliders follow the architecture.
- Uses existing world lighting and spawn settings.
- Glass and architectural meshes may block passage. Doors aren't animated.
- No edge barriers. Stay within the ground area.

Edit the constants near the top of index.html to change scale, location,
ground dimensions, color, or the GLB URL. Use a public HTTPS GLB URL
if the model is hosted separately.

The page is syntax-checked and tested against a mock SDK; it has not
been run in the actual Altspace client. Test colliders and spawn before
publishing. If replacing an existing world page, preserve other scripts
or settings you still need.

Docs: https://altvr.app/docs/

GITHUB HOSTING
The HTML loads the GLB directly from the public main branch of gizmomom/altspace-glb. Enable GitHub Pages from main / (root) to host the scene page.
