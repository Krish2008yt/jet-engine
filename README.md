# Web viewer

An interactive version of the engine that runs in any phone browser at about 7.5 MB.

| File | What it is |
| --- | --- |
| `index.html` | The whole page: viewer, orbit controls, spin and explode buttons |
| `engine.glb` | The model, one mesh per part, 75 parts, 225,264 triangles |
| `vendor/` | three.js r160 and its four addons, copied in so there is no CDN dependency |

Live: https://krish2008yt.github.io/jet-engine/

No build step and no account needed to run it locally:

```bash
cd "Projects/Jet Engine CAD/web"
python3 -m http.server 8712
# open http://localhost:8712
```

Opening `index.html` straight off disk will not work, because the browser blocks the GLB fetch
from `file://`. Always serve the folder.

## Publish it

GitHub Pages, free and permanent:

```bash
cd "Projects/Jet Engine CAD/web"
git init
git add index.html engine.glb
git commit -m "Jet engine viewer"
gh repo create jet-engine --public --source=. --push
gh api -X POST repos/:owner/jet-engine/pages -f source[branch]=main -f source[path]=/
# https://<user>.github.io/jet-engine/
```

Netlify Drop and Cloudflare Pages also work: drag the folder, no config, the entry point is
`index.html`.

## Regenerate the model

The GLB comes from the saved STEP, not from Onshape, so this costs no API calls:

```bash
~/onshape-tools/.venv-cad/bin/python ~/onshape-tools/step_to_glb.py \
  step/Jet-Engine-Final-Assembly.step --out web/engine.glb --defl 1.1 --min-volume 400
```

`--defl` is the meshing deflection in mm: 1.1 keeps the file near 7.5 MB, 0.5 roughly doubles the
detail and the size. `--min-volume` drops parts below that volume in mm3, which currently keeps
everything because the smallest hardware is still above it.

## Notes

- Part names come through with underscores (`Compressor_casing`) because glTF strips spaces, so the
  explode mapping normalises them before matching.
- Explode moves each part along a radial or axial axis from a table in `index.html`; rotor parts
  stay put so the drum reads as one assembly.
- three.js is vendored rather than loaded from a CDN (`esm.sh`), so the page cannot break because
somebody else's server is down, and after one visit the whole thing works offline. The `importmap`
in `index.html` maps the bare `three` specifier that the addons import.
