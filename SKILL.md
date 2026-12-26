---
name: history-3d-reconstruction-style
description: "Builds evidence-labelled 3D reconstructions of historical sites for documentaries: procedural temples, columns, walls and terrain in Three.js, aerial-to-eye-level camera moves, measured callouts, and an \"evidence mode\" that visibly separates what survives from what is conjecture. Includes a period-accuracy checklist and a method for citing archaeological sources. Use when the user asks for an \"ancient city reconstruction\", \"3D reconstruction of a temple\", \"what X looked like\", \"History in 3D style\", \"Ancient Athens 3D style\", \"Rome rebuilt\", \"castle/fortress reconstruction\", \"archaeology video\" or \"walk through an ancient building\"."
---

# History 3D Reconstruction

Rebuilds a place in code and tells the viewer how sure we are about each part. The look is calm daylight architecture: warm sun, cool sky fill, slow aerial descent, then eye level among the columns. The signature device is **evidence mode**: conjectural parts (roofs, paint, upper storeys) turn into blue wireframe with a legend, so the film is beautiful and honest at once. `templates/scene.html` renders a 16 s sample of a hypothetical Doric temple on a hill.

## When to use

- "What did X look like" videos about buildings, sites and cities.
- Documentary chapters that need establishing shots of a historical place.
- Explaining construction (column spacing, wall thickness) with measured callouts.

## When not to use

- Battle movements and campaign arrows on maps: use `kings-and-generals-war-map-style`.
- Comedic cartoon history: use `oversimplified-style`.
- Illustrated 2D storybook history: use `ted-ed-paper-cutout-style` or `mythology-storybook-style`.
- Generative AI video of historical scenes: use `ai-video-model-prompting` (and label it as AI).
- Machine internals: use `branch-education-cutaway-style`.

## Inputs

Ask once, batched:

| Input | Default |
|---|---|
| Site, period (with date range) and the question the film answers | required |
| Sources available: excavation reports, survey plans, museum pages | the skill searches; see `references/sources-and-labelling.md` |
| Level of detail: massing only, architectural order, full polychromy | architectural order |
| Real site or hypothetical "type" model | hypothetical must say so on screen |
| Aspect and length | 16:9 + 9:16, 16 s sample |

## Workflow

1. **Evidence inventory.** For each element (plan, columns, walls, roof, paint, sculpture, surroundings) record in `research/ledger.md`: what survives, the source (report, plan, museum), and a confidence class: **A attested** (survives or measured), **B inferred** (from comparable sites or fragments), **C conjecture** (artistic choice). Hand contested rows to `source-verification`.
2. **Period checklist.** Walk `references/period-checklist.md` for the site (materials, order, proportions, roof, colour, vegetation, people). Write the decisions into `brief.md`.
3. **Block-out.** Model massing only from the plan (dimensions in metres). Check against the source plan with an orthographic top view. **Gate: massing approval** (show a top view plus one aerial still).
4. **Detail + look sample.** Add orders, mouldings, roof, terrain, trees, light. Render a 10-20 s sample in both aspects. **Gate: style + sample approval.**
5. **Evidence pass.** Assign every mesh group a class (A/B/C). Class C materials get an opacity uniform and a wireframe twin for evidence mode; class B gets a hatched legend chip if shown.
6. **Shots.** Aerial establishing, eye-level dolly, measured detail, evidence reveal (see recipes below). Write `storyboard/shots.json`.
7. **Credits and captions.** Cite sources in the description and, for key claims, on screen ("Plan after <excavator>, <year>"). Record any third-party textures or scans in `review/credits.md`.
8. Render via `deterministic-canvas-engine`; sound via `sound-design-mix`; QA via `video-quality-review`.

## Style bible

**Template map** (`templates/scene.html`):

| Constant / function | What to change |
|---|---|
| `SP`, `NX`, `NZ`, `COL_H`, `R0` | column spacing, counts, height, radius from the cited plan (metres) |
| `columnGeometry()` | flute count, taper, entasis |
| `conjParts`, `conjLine`, `evidence(t)` | class C meshes, their wireframe twins, and the evidence-mode fade |
| `heightAt()` | terrain seed, plateau radius |
| `SHOTS` | camera rails per aspect; evidence mode start time |
| legend chips, callouts | wording from `references/sources-and-labelling.md` |

**Light.** One warm sun `#FFE7C4` (intensity 2.6) from 35-50 deg elevation, behind-left of camera so façades read; cool hemisphere fill `#CFE3F5` / ground `#7A6A50`. Shadows on (PCF soft, 2048 map, frustum fitted to the site). Fog `#DCE4E6` from 120 m to 620 m.

**Palette.** Marble `#EDE6D8`; limestone `#D8CCB2`; terracotta roof `#B0553A`; soil `#9D8F75`; dry grass `#7E8450`; olive canopy `#66703F`; paint blue `#2B3F6B`; paint red `#9A3B2E`; conjecture blue `#3F7BD9` (wire) / `#5B8FD6` (legend); sky `#9FC3E6` -> `#E8EEF0`.

**Geometry.** Columns: tapered cylinder (top radius 0.79 of base), 20 flutes by radial displacement, entasis 1-2%; instanced. Steps 0.45 m. Entablature split into architrave, frieze (triglyph/metope instances) and cornice so paint can be toggled. Terrain: seeded fBm heightfield with a flat plateau under the site; vertex colours for soil and grass. Trees: instanced low-poly crowns, kept off the site.

**Camera.** Shot 1 aerial descent, 5-6 s, from 150 m to 90 m out, easeInOutQuad, aim at the building centre. Shot 2 eye level (1.7-1.8 m), dolly parallel to the colonnade, 60% linear + 40% eased so it never stops dead; columns pass in the foreground for parallax. Shot 3 frontal, slightly off-axis, slow push, evidence mode at +1.4 s. 16:9 lens 40 deg, 9:16 lens 62 deg with its own rail.

**Cuts.** Hard cut with a 0.18 s dip; no transitions inside a shot.

**Type.** Site title Georgia 700, 58-64 px, white with soft shadow, lower-left; subtitle Georgia italic 30-32 px. Callouts Helvetica Neue 600, 28-32 px on a `#14202E` 78% panel with a 5 px conjecture-blue edge. Measurements: white 3 px ruler with end ticks projected from the model, value + "(model)".

**Sound.** Wind bed -22 dB, soft title hit, a tick for each measurement, a glassy shimmer when evidence mode turns on. No fake crowd noise unless people are on screen. In scene `events`, use library names (`swell`, `tick`, `chime`, `thud`, `sub-drop`, `whoosh`, `riser`, `paper`, `click`, `pop`) with `gain_db`; `gain` is linear 0..1, so a dB value there silences the cue.

**Three classes on screen.** Keep the legend to three chips, one per class, each naming what it covers ("Evidence: plan, columns, beams", "Inferred: marble-tiled roof", "Conjecture: colour scheme"), and draw class B and C as different line colours on the model so the chip and the mesh can be matched without reading.

## Variations

1. **Golden Hour Ruin** - low sun (12 deg), long shadows, ruin state first, then reconstruction fades in over it (ruin -> restored dissolve via material opacity).
2. **Survey Plate** - top-down orthographic plan with engraved linework on parchment `#EADFC5`, then tilt up into 3D; for city layouts.
3. **Night Torchlight** - blue moonlight `#9DB6E0` fill, warm point lights in doorways, fog closer; for atmosphere chapters (label lighting as artistic).
4. **Living City** - adds low-poly figures, carts and smoke, all labelled "illustrative activity"; for daily-life episodes.
5. **Evidence First** - starts in wireframe (attested only), then adds class B and C layers one by one with a legend counter.

## Quality checklist

- [ ] Every element has an A/B/C class in the ledger and a source for A and B.
- [ ] Conjecture is visibly marked at least once (evidence mode or legend) and stated in the description.
- [ ] Dimensions on screen match the model and the cited plan; "(model)" when hypothetical.
- [ ] Period checklist passed: no anachronistic materials, plants or objects.
- [ ] No reconstruction is called a photograph or "exactly how it looked".
- [ ] Both aspects composed separately; titles in safe area; legend readable at phone size.
- [ ] Shadows stable (no acne or swimming); deterministic re-seek.

## Common mistakes

- Presenting a confident, fully painted reconstruction with no hint of uncertainty.
- Pristine white marble everywhere: many ancient buildings were painted; if you choose white, say why.
- Modern plants (e.g. species introduced centuries later) or modern road markings in landscapes.
- Uniform, perfect repetition: add slight per-instance variation in weathering, not in measured dimensions.
- Camera too fast inside colonnades: parallax at speed causes strobing. Keep <= 1.5 m/s at eye level.

## Troubleshooting

| Symptom | Fix |
|---|---|
| Shadow acne on columns | `shadow.bias -0.0005`, `normalBias 0.04`, tighter shadow frustum. |
| Wireframe hidden inside solid roof | Draw conjecture lines with `depthTest: false` and fade the solid to 10% opacity. |
| Terrain pokes through the platform | Flatten the heightfield with a plateau mask under the footprint. |
| Callout unreadable on bright sky | Use the dark panel; never pale text on sky. |
| Blank frames when capturing | WebGL needs SwiftShader in headless; see `deterministic-canvas-engine`. |
| `window.__scene` never appears (render times out) | A module error stops the page: Three.js `position`, `rotation` and `scale` are read-only, so `Object.assign(mesh, { position })` throws; use `mesh.position.set(...)`. Open the page once and read the console before a render. |
| The face the camera sees is in shadow | Put the sun on the camera's side of the building for each act (`light(t)` per act), not one global direction. |
| Titles or legend under burned-in captions | Keep all text above y 900 (16:9) / 1480 (9:16); the template's `SAFE.y1` encodes this. |

## Works with

- Receives from: `deep-topic-research`, `source-verification`, `story-architecture`, `storyboard-shot-planning`.
- Hands to: `deterministic-canvas-engine`, `sound-design-mix`, `video-assembly-render`, `video-quality-review`.
- Siblings: `kings-and-generals-war-map-style` (campaigns), `cinematic-documentary-playbook` (series structure), `camera-direction-cinematics` (move vocabulary), `lemmino-noir-style` (mystery framing).

### Demo

`examples/demo/` holds a 43 s, 16:9 film, *The Parthenon: what we know, and what we guess*. It opens on the ruin today (myth hook: "Greek temples were pure white" struck through, stamped "painted"), drops to eye level as the lost south-flank columns and beams return with a 10.4 m ruler, shows the restored temple with a three-class legend (evidence, inferred roof, conjectural colours) and callouts, then replays the 1687 explosion back to today's ruin and ends on "Show where the evidence ends." Files: `demo.html`, `cc.srt`, `demo.json`, `demo-16x9.mp4`, `preview.gif`, `poster.jpg`. Rebuild from the library root (WebGL: needs SwiftShader, run outside the sandbox):

```bash
python3 tools/make_demo.py history-3d-reconstruction-style --gl swiftshader --workers 2
```

The default encode (CRF 23) leaves this demo over the 12 MB budget, so the shipped mp4 was re-encoded at CRF 25 after `make_demo`:

```bash
ffmpeg -i examples/demo/demo-16x9.mp4 -c:v libx264 -preset slow -crf 25 -pix_fmt yuv420p -c:a copy -movflags +faststart /tmp/o.mp4 && mv /tmp/o.mp4 examples/demo/demo-16x9.mp4
```

The preview gif was also remade at 400 px, 10 fps, 96 colours (`palettegen=max_colors=96`) from `gif_start`.

References: `references/period-checklist.md`, `references/sources-and-labelling.md`. Example: `examples/hillfort-gate.md`.
