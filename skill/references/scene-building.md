# Scene building: interactive Blender, 2.5D, real places, sound

Recipes for building a scene that the other references don't cover. All **[proposed]** (labels
as in `metrics-and-honesty.md`, "Four layers") unless marked otherwise: none of this has been run
end to end in this skill's measured project.

## 1. Interactive Blender through an MCP, alongside headless scripts
- Headless scripts (`blender-headless.md`) stay the way to render: resumable, logged, one process.
- An MCP connection to a running Blender suits look-dev: block the geometry, then the light, then
  dress the set, inspecting a viewport capture between passes instead of guessing from code.
- Don't assume the API: check which tools the installed MCP actually exposes (there may be no
  "look" or screenshot tool) before writing a plan around one. The one-Blender-at-a-time rule
  still applies: an MCP session counts as a Blender process.
- Installing an MCP or add-on is the user's decision; this file never installs one.

## 2. 2.5D: flat characters in a 3D set
- Characters as flat cards in a real 3D set; emission material when they should ignore scene
  light (graphic look), lit material when they should sit in it.
- A contact shadow under every card, or it floats.
- Expressions and poses swapped per story beat, not tweened continuously; acting is motivated by
  the narrative beat, not added for motion's sake.
- The hero object is validated with a turntable render before it goes in a shot.

## 3. Real places
- Building footprints from OpenStreetMap (OSM) or GeoJSON, elevation from SRTM, imagery only with
  a compatible licence. BlenderGIS is a tool to evaluate for the import (GPL-3.0, see list below).
- Web: instancing, LOD and tiles. Film: offline render.
- Credits on screen show where the data came from (OSM, imagery provider, NASA SRTM). That
  supports the *data's* origin only. Example: a Rome flyover crediting OSM, Esri/Maxar/Earthstar
  and NASA SRTM tells you the sources **[evidence]**, not the rest of the pipeline **[inferred]**.

## 4. 3D model sources
Same rules as anatomy: `anatomical-realism.md` §2.2 (separate parts, licence/format/hardware
check, Gaussian splats are not articulated meshes).

## 5. Sound and voice on the frame clock
- Sound events keyed to frame numbers from the same clock as the picture (`assembly.md`, "One
  clock, shot list, fixes"); the procedural score in `threejs-teardown.md` is one worked case.
- Leonxlnx/earshot is an option to evaluate for sound design; nothing is installed automatically.
- Voice-over plus subtitles from word-level timestamps, so captions land on the word.

## Evaluate later (accessed 2026-12-04)
Verify identity, content, licence and version before adopting any of these. Licences below are
GitHub's own detection via `gh api`, not a reading of every file.

| Repo | Licence (gh) | Note |
|---|---|---|
| ahujasid/mcp-for-blender | GPL-3.0 | `ahujasid/blender-mcp` redirects here (renamed) |
| arjun988/blender-skills | MIT | |
| domlysz/BlenderGIS | GPL-3.0 | real-place import |
| yunfanye/openhouse-3d | MIT | architecture |
| Leonxlnx/earshot | MIT | sound |
| greensock/gsap-skills | MIT | |
| remotion-dev/skills | none detected | check before reuse |
| LottieFiles/motion-design-skill | MIT | |
| JohnHeibel/ClaudeAnimationBase | MIT | |
| angrypenguinpng/blender-claymation-skill | MIT | |
| lemomo-ai/lemo-opuscar | not detected (NOASSERTION) | read the licence file |
| zhuyansen/awesome-claude-video-skills | not detected (NOASSERTION) | a list, not a tool |

Where these came from (X posts, Dec 2026): Blender/architecture list
x.com/hoodiefade_/status/2127495114603843732; video list
x.com/y0urdumble/status/2128196093523771648; 2.5D course
x.com/y0urdumble/status/2115164938884862375; Rome flyover
x.com/itsawful911/status/2127762935154151579.
