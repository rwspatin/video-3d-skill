# Anatomical realism: organ and joint explainers that look like a medical atlas

Canonical reference for realistic anatomical explainers (heart, lungs, eye, knee, spine). Other
files in this skill, the `premium-site` skill and the harness routing link here instead of
repeating it. Third-party skills (`teardown`, `anatomy`) are built for machines and isometric
figures; for organic subjects, this file wins.

Every claim below carries one of four labels, the rule from `metrics-and-honesty.md`
("Four layers"): **[declared]** the author said it, **[evidence]** visible in frames or code we
inspected, **[inferred]** our reading, **[proposed]** our recipe, not yet run end to end by us.

## 1. What the viral "X//LIVE" anatomy videos show (Dec 2026)

| Video | What the author declared | What we infer |
|---|---|---|
| Knee (@0x_kern) | **[declared, unverified: post URL not recorded]** Two AI images of a cross-section: a start frame, and an end frame made as an *edit* of the first so the anatomy stays identical. An open first-to-last-frame video model run on a rented cloud GPU (author cited roughly US$1.50 for the run). Claude Code then tracked the bone frame by frame (angle 108° to 134°), segmented pixels into bone / cartilage / muscle / tendon / fat, and cut a chaptered film with typed labels and a cursor. | **[inferred]** "Probably Wan FLF2V" is our guess at the model; the author did not name it. |
| Lungs (@ovrento) | **[declared, unverified: post URL not recorded]** "The model is meshy, the breathing and the sound are code." Each rib rotates about its spinal head (pump-handle motion for upper ribs, bucket-handle for lower); air in the airway is coloured by a shader (cyan in, amber out, 150 mL dead space). | **[inferred]** A Meshy-generated mesh split into parts, animated in a real-time engine. |
| Heart (@averix_official), eye (@0x_Anni) | Nothing declared about the pipeline. | **[evidence]** The same "X//LIVE" HUD template, branded @0x_Anni, appears across accounts. **[inferred]** The frames look like AI image/video or AI-generated 3D. |
| (@thegreatest_sv) | Not examined in detail. | — |

**Common pattern [inferred]:** the realism comes from generative tools (image, video, or 3D
generation); Claude writes the physics, the analysis and the HUD. In the two declared cases (knee,
lungs) "Claude made it alone" is the marketing line, not the pipeline; for the others we don't know.
Never state a video's exact pipeline without a declaration or evidence; write "inferred" next to the
guess.

Local frames we studied (third-party, not redistributed): `evidence/third-party-frames/` is
gitignored and exists only on the author's machine.

## 2. The recipe [proposed]

### 2.1 Style: medical atlas, not photograph
Colour coding (artery red, vein blue, fat yellow, tendon pearly white), wet tissue, black
background, studio light. The target is a textbook plate that moves, not an endoscope.

### 2.2 Geometry: a real anatomical model with separate parts
- Sources: Z-Anatomy and BodyParts3D (CC BY-SA, check the version and attribution terms);
  Sketchfab / CGTrader (per-model licence); generators (Meshy, Tripo, Rodin, Hunyuan3D) give one
  fused mesh that you split into parts in Blender.
- Every part that moves is its own object, with its pivot at the anatomical joint.
- Before adopting any model or checkpoint, check licence, file format, and the hardware it needs.
- Gaussian splatting is a scene representation, not an articulated mesh: splats can be segmented
  and moved as rigid chunks, but rigging deforming tissue on them is research-grade work. Use a mesh.

### 2.3 Texture: AI illustration projected back onto the mesh
1. Render depth and normal passes from the final camera.
2. Generate the illustration with the same silhouette (ControlNet depth/normal, or an image model
   given the render as reference).
3. Project it back onto the mesh from that camera (StableProjectorz, Dream Textures). Meshy's
   retexture is an alternative that regenerates the texture rather than projecting your image.

**Limits:** camera projection is bound to one viewpoint. It smears when the camera moves or the
tissue deforms; for those shots bake to UVs or use multiview generation. A generated texture
does not prove anatomical correctness: check it against an atlas.

### 2.4 Materials (starting points; depend on scale and light)
| Tissue | Starting point |
|---|---|
| Muscle | clearcoat 0.6–1 + subsurface scattering |
| Tendon, sclera | sheen + light SSS |
| Cornea | transmission 1, IOR 1.376 |
| Lung, vessels | partial transmission + `attenuationColor` |
| Fat | yellow SSS |

Without SSS tissue looks like plastic. Three.js's standard `MeshPhysicalMaterial` has **no general
physical SSS**; sheen, clearcoat and transmission do not replace it. Use Cycles SSS offline, or a
custom shader / approximation (wrap lighting, thickness map) in real time. (Our own Three.js
project hit the same wall on crystal: `threejs-teardown.md`, "Honest limits".)

### 2.5 Light and camera
Studio HDRI with a softbox (it shows as a square catchlight on the cornea), a rim light, 85–100 mm
lens, shallow depth of field.

### 2.6 Render and post
Offline for video: Cycles from a script (`blender-headless.md`), the default for tissue because of
SSS; or three-gpu-pathtracer plus frame capture (`threejs-teardown.md`), whose README (2026-12)
does not list SSS, so check before using it on organic subjects. Post: AgX or ACES, light bloom,
vignette, grain.

### 2.7 Motion: code on one clock
- Rigid parts rotate about anatomical pivots (ribs about their spinal heads, femur/tibia about the
  knee axis).
- Soft tissue through shape keys / morph targets / a vertex shader that preserves volume (a muscle
  that shortens gets thicker).
- Effects (air colour, blood flow) through uniforms.
- The HUD (ECG, pressure-volume loop, spirogram, a decorative "code" panel) reads the same clock as
  the motion; one frame index drives everything (`assembly.md`, "One clock, shot list, fixes").
- Physiology from textbook formulas, each cited before it appears on screen. Examples to verify
  against the source you cite:
  - saccade main sequence, duration D ≈ 21–23 + 2.2–2.7·A ms (A in degrees; Carpenter 1988 gives
    2.2·A + 21, other fits differ); Listing's law; Hering's law;
    vergence angle = 2·atan(ipd / 2 / distance);
  - intervertebral disc pressure ≈ 0.5 MPa standing to ≈ 1.1 MPa bent forward (Wilke et al. 1999);
  - heart: PR interval ~160 ms (AV-node delay itself ~100 ms), wall thickens ~10 → 14 mm, base
    descends ~15 mm, twist apex ~13° / base ~7° (approximate adult values; individual and source
    dependent).
- Sanity tests for motion, only where their conditions hold. Example: a 30 cm free fall from rest
  under Earth gravity takes √(2·0.3/9.81) ≈ 0.247 s ≈ 7.4 frames at 30 fps.

### 2.8 Three tracks: pick by realism vs control
| Track | What | Gives | Costs |
|---|---|---|---|
| (a) AI image + AI video + code analysis | knee pipeline above | most realistic | least control; no interactivity; cost gate (§4 of `SKILL.md`) |
| (b) generated/open 3D model + code physics | lungs pipeline above | full control, interactive, exact numbers | looks plastic without the texture/material work in 2.3–2.4 |
| (c) hybrid for sites | real-time 3D on the page + an offline cinematic version as poster/video | interactive and cinematic | two builds from one model |

For (a), see `ai-video.md` §3(a) on first/last-frame generation. For (c) on a site, see
`premium-site` → `references/cinematic-scroll-and-camera-journeys.md`.

## Sources (accessed 2026-12)
- X posts by @0x_kern (knee), @ovrento (lungs), @averix_official (heart), @0x_Anni (eye, HUD
  template), @thegreatest_sv. Pipeline claims are labelled **[declared]** only where the author
  wrote them. The individual post URLs were not captured when this was written: add them before
  quoting a declared claim publicly; until then treat those claims as reported second-hand.
- Carpenter RHS, *Movements of the Eyes*, 2nd ed., 1988 (saccade main sequence).
- Wilke H-J et al., "New in vivo measurements of pressures in the intervertebral disc in daily
  life", *Spine* 1999.
- Z-Anatomy, BodyParts3D: verify the current licence before use.
