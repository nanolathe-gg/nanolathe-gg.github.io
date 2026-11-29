# Asset provenance

## Brand geometry

The segmented N, assembly squares, avatar frame, ten utility icons, and layout geometry were authored
for Nanolathe. They are distributed under this repository's MIT license.

Palette and font metadata live in `data/brand.json`. The reusable design language,
artwork prompts, and page patterns live in `brand/`. SVG source geometry is in
`scripts/brand.py`; `scripts/export-brand.cjs` exports the raster variants.
The same assets and guides are available in the site's downloadable brand kit.

The wordmark is set in Chakra Petch SemiBold and exported to outlined SVG paths.
The source font is from the [Google Fonts Chakra Petch directory](https://github.com/google/fonts/tree/main/ofl/chakrapetch).
Its SIL Open Font License is included at `static/fonts/OFL.txt`. Both text and
font assets are served locally; the website makes no Google Fonts requests.

## Construction illustration

`static/images/construction.webp` is original conceptual artwork created with
the built-in OpenAI image generation tool on 2026-09-07. It is not a screenshot,
retail asset, or statement of implemented game behavior. The production image
is a WebP encoding of the generated 1536×1024 PNG. No retail references were
supplied to the generator.

Prompt:

> Use case: stylized-concept. Asset type: wide landscape editorial hero image for an open-source real-time strategy engine website, 1536x1024 or larger. Primary request: Original conceptual artwork of a large dark steel robotic construction gantry on a rugged charcoal basalt planetary surface, assembling a compact angular tracked combat machine from a pale green luminous lattice. Scene/backdrop: Dusty rocky basalt ground fading into a moody near-black background. Far left is dark open smoky terrain with generous clean negative space for website copy. Edge areas softly disappear into black. Subject: Dramatic angular industrial gantry, with an arm directing tiny crisp square green nano particles into the unfinished tracked machine. Restrained square particles in seven shades of green; no rounded sparks. Fresh original machine silhouettes and original scene. Style/medium: Elevated isometric-like three-quarter view, evocative of late-1990s pre-rendered real-time strategy art, tactile rendered game aesthetic, highly legible geometry with intricate miniature detail. Sophisticated technical open-source meets vintage RTS, not glossy blockbuster concept art. Composition/framing: Wide landscape. Main machinery occupies the right half and center; keep the left third open and dark. All machinery and the construction process clearly visible in a cohesive scene. Lighting/mood: Restrained lime-green construction light as the sole saturated hue, subtle directional light to clarify angular massing. Color palette: Weathered dark olive and gray metal, charcoal ground, small ivory identification stripes, pale green luminous construction lattice. Materials/textures: Tactile weathered steel, rugged dusty rocks, intricate miniature machine details. Text: None. Constraints: This is original conceptual art, not a game screenshot. No existing Total Annihilation or Cavedog models, logos, or copyrighted artwork. No text, letters, watermark, logos, orange glow, planets in sky, human figures, modern neon sci-fi city, or rounded sparks.

## README illustration and banner

`brand/sources/readme-construction.png` is a new 2048 × 768 original fabrication
scene generated with the built-in image generation tool on 2026-09-07. No retail
image inputs were supplied. It depicts a concept reactor core and fabrication
cradle; it is not an engine screenshot or evidence of an implemented feature.

`static/brand/readme-header.svg` combines that image layer with the existing
outlined wordmark and outlined Chakra Petch lettering. PNG and WebP exports
are provided for embedding. The original master, composition script, and
exports are included in the downloadable kit. The complete prompt and usage
instructions are in [brand/README_HEADER.md](brand/README_HEADER.md).

## Reddit showcase button

`brand/sources/reddit-button-construction.png` is original concept artwork
generated with the built-in OpenAI image generation tool on 2026-09-26, using
the homepage construction illustration as a style reference. It is not an
engine screenshot or retail artwork.

`scripts/reddit-button.cjs` crops the illustration and combines it with the
existing outlined logo and wordmark, a charcoal gradient, and a subtle frame.
The self-contained SVG and opaque 288 × 32 and 576 × 64 PNG exports live in
`static/brand/`. The full prompt, source dimensions, crop, and usage instructions
are recorded in [brand/REDDIT_BUTTON.md](brand/REDDIT_BUTTON.md).

## Technical content

Engine commands and status were checked against `cmd/nanolathe/flags.go`,
`go.mod`, `README.md`, `docs/DESIGN_SESSIONS_AI_SAVE.md`, and
`docs/DESIGN_GPU_RENDERER.md` in the public engine repository at commit
`dd9cd05` on 2026-09-09. These describe Nanolathe's implementation, not independent
retail evidence. The modern renderer is experimental.

Desktop build prerequisites were rechecked on 2026-09-12 against published
engine commit `ae25af2e2a0d2f557ed0b4862e3907c16f034bb0`, whose `go.mod` requires
Go 1.25.0 and Ebitengine 2.10.1, and the
[Ebitengine 2.10 release notes](https://ebitengine.org/en/documents/2.10.html).
`CGO_ENABLED=0 go build -mod=readonly ./cmd/nanolathe` succeeded for
`darwin/arm64`, `linux/amd64`, and `windows/amd64` with outputs written outside
the checkout. These are compile checks, not gameplay or Linux runtime checks.
Linux still requires the window-system, graphics, and audio runtime libraries.
The engine README and Linux CI dependency installer still describe older C
compiler/development-header requirements; the website no longer presents that
installer as a prerequisite for source builds.

The GAF format page adapts `research/formats/gaf.md` at engine commit
`23332234bf03c8f0fd9a90d6b12b03323fbd3a13`. Its complete plain-text source snapshot
is included beside the page; all research links use that pinned revision.
The other 14 format pages also include complete pinned source snapshots;
behavior entries remain a directory of the owning references.

## GAF teaching assets

The files in `content/docs/gaf/` named `pulse-*.svg`, `mask-*.svg`,
`composition-*.svg`, `contact-sheet.svg`, `example.gaf`, `example.json`, and
`example-palette.json` are original MIT-licensed teaching fixtures, authored in
`scripts/gaf-example.py`. They contain no retail art or extracted palette. The
sprite SVGs and offset manifest are generated by decoding the authored binary.
The composition images are schematic illustrations of ordinary child ordering
and clipping, not decoded fixture frames or ALP blend simulations. The worked
RLE row is a separate authored example using the same custom palette.

Run `python3 scripts/gaf-example.py` to regenerate or add `--check` to verify
without writing. Python's standard library is the only dependency.


## 3DO teaching assets

The 3DO guide adapts `research/formats/3do.md` at engine commit
`1ef7b9193452752fca3e8ea75da8c38dfa318268`, with the complete source snapshot in
`content/docs/3do/research-source.txt`. Runtime texture-corner and span-writer
claims also use the rendering specification at that same revision.

`content/docs/3do/example.3do`, `model.json`, `model.svg`, `exploded.svg`, and
`texture.svg` are original MIT-licensed teaching assets, authored by
`scripts/3do-example.py` without retail geometry, textures or palette inputs.
The 3,750-byte crawler contains 5 pieces, 85 vertices and 61 flat-color
primitives. The inspector and model illustrations use geometry independently
decoded from that fixture. Projection, neutral face contrast, depth ordering,
origin markers, selection overlay and exploded separation are explanatory
presentation, not a recreation of retail rasterization. The separate corner
texture is a schematic of UV assignment; the fixture itself has no textures.

Run `python3 scripts/3do-example.py` to regenerate, or use `--check` to validate
committed outputs and signed fixed-point quantization without writing. The
Python standard library is the only authoring dependency; the viewer uses
native WebGL depth testing with Canvas 2D annotations and ships no third-party
rendering library. The static SVG remains available when WebGL is unavailable.

## Additional format teaching assets

PAL, PCX and WAV adapt their corresponding `research/formats/<slug>.md`
documents at engine commit `c1b934071e15fc3156d9aa92ba91db26368768ac`.
FBI, OTA and TAD use `72dcc024de8e6abb3b2f83137a292f566f13b63f`.
HPI, COB, GUI, TDF, TNT and FNT use `23332234bf03c8f0fd9a90d6b12b03323fbd3a13`.
Each bundle contains the exact pinned document as `research-source.txt`.
The COB instruction and scheduler traces reflect that revision's receiver-only
return pop; a released slot without a receiver retains its unpopped value.

All teaching fixtures, diagrams and audio in these bundles are original,
MIT-licensed assets, generated by `scripts/<slug>-example.py`. They contain no
extracted game art, palettes, scripts, recordings or audio. Schematic diagrams
and isolated reader fixtures are labeled on their pages; they are not claims of
playable game content or retail rendering.

| Format | Original assets and derivation |
| --- | --- |
| PAL | Two 1,024-byte palettes, palette grid and day/night beacon comparison using the same procedural pixel indices. SVG colors come from the authored palette bytes. |
| FNT | A 468-byte font containing space, A and B; diagrams show the decoded continuous bitstream, a deliberately incorrect row-aligned interpretation, and pen advances. |
| PCX | Two calibration images and palettes encoded as PCX. Decoded SVGs compare stored row stride with the retail visible-width walk; the padded example intentionally exposes divergence. |
| WAV | A mathematically synthesized 400 ms chirp in 8-bit and 16-bit RIFF, raw and DIGI containers. The waveform comes from the 8-bit samples. The DIGI reader fixture intentionally leaves unused size fields zero. |
| HPI | Plain and obfuscated stored-file archives, decoded pointer diagram and byte decryption inspector. The required trailing copyright literal is a format marker, not attribution for the original payload. |
| COB | A hand-assembled 110-byte program, illustrative equivalent BOS, decoded manifest and instruction/stack walkthrough. No compiler provenance is claimed. |
| GUI | Authored GUI text, parsed manifest and interactive 640 × 400 panel schematic with original gadget labels. |
| TDF | Original schema snippets and duplicate-key fixture, with parsed insertion states and typed-value comparisons. |
| FBI | Original unit-definition text, decoded yard maps and resource-contract schematic. The linked resource names are illustrative. |
| TNT | Original binary island, procedural tiles and palette, heights, feature words and decoded layer diagrams. The example does not supply the external feature catalog. |
| OTA | Original two-schema text, parsed positions and resource settings over a schematic basin; no paired playable map. |
| TAD | Original 20-byte Smartpak stream, 26-byte match-record wrapper and 29-byte reconstructed stream, with JSON and diagram. These are isolated protocol fragments, not a complete recording. |

Run a generator without arguments to regenerate its assets, or with `--check`
to verify them without writing. `python3 scripts/check-format-examples.py`
checks all completed pages; the same checks run in `make check`.

The COB page also contains three original runtime laboratories: a schematic
turret/beacon, an eight-slot thread display and a signal-mask comparison.
`motion-demo.bos` and `thread-demo.bos` are illustrative source, not claimed
compiler output. `laboratory.json` contains bounded motion and scheduler traces
generated and checked by `scripts/cob-example.py`, using the page's pinned
runtime specification (§4.2, §4.3 and §4.6). They do not interpret arbitrary
scripts or use retail geometry. Playback is an explicitly slowed presentation
of normal delta-1 drains; the diagram uses the positive encoded angle.

## Modern renderer feature captures (2026-09-12 local review)

`static/images/renderer/` contains actual Nanolathe screenshots and silent clips
rendered with the user's original Total Annihilation installation. The user
explicitly requested retail-data scenes for a visual features page, with review
before publication. These are not AI illustrations or retail-executable captures.
The screenshots contain underlying game artwork belonging to its respective
owners; that artwork is not covered by this website's MIT code license. No raw game archives, palettes, sprite banks, or playable game files are included.
The live material study also includes a flattened presentation mesh and RGBA
atlas for one frozen unit pose; see the live-viewer provenance below.

The opening shows a live Great Divide benchmark battle from the initial review.
Approved terrain, camera, shockwave and tree-fire captures remain at `9e61946`.
SSAA, lighting, water, reflection and ground-mark captures use `774f79c`.
The current metal/paint finish and smoldering-wreck examples use `801c8b2`. Their sources and validation evidence are under
`scripts/renderer-capture/v2/` and `v3/`; the root media manifest hashes the
actual files shipped by the page.

SSAA now compares the genuine classic indexed CPU framebuffer with modern GPU
geometry for four mobile units and one building. Lighting compares the same
paths without distortion, with optional bloom. The coast has no units; a separate
tall transport shows reflections. A staged mobile Annihilator rotation shows native metal/paint finishes and
glints. Real ARM Hammer and Bulldog movement lays footprints and tracks. A real
Stumpy corpse shows cooling glow and heat fading over its committed lifetime.
Captions identify staging, normal simulation, controls and renderer differences.

Still images are lossless WebP. Documented native crops and nearest-neighbor
enlargement make small effects readable; no colors or renderer effects are
altered. Terrain's 4× inspection enlarges the original 2× captures in the browser;
it is explicitly separate from engine camera zoom. Silent clips play on request
at normal speed. Superseded media is removed, with earlier capture provenance
retained. No raw playable retail data is included.

Renderer explanations in `data/renderer.json` link to the owning sources at each
capture revision. The gameplay guide in `data/gameplay.json` retains its pinned
`9e61946` sources and is server-rendered both in the features popup and at
`/gameplay/`, providing direct links and a no-JavaScript fallback.


## Announcement reel ribbon (2026-09-20)

`static/images/reel/battle.webp`, `water.webp`, `heat.webp`, `build.webp` and
`strategic.webp` are actual Nanolathe frames from a caption-free 1280 × 720 pass
of the engine's `films/announce.json` at engine revision `68a43d9d`, rendered
with the user's original Total Annihilation installation through the offline
`--film` capture route. Four are a centered 960 × 540 crop; the strategic view
is the whole frame. All are resampled to 640 × 360 and stored as WebP; no colors
or renderer effects are altered. The homepage dims them in CSS until hover.
`poster.jpg` is the Lava Run frame with the reel's own display type and a play
mark, for the engine README's link to the video. The reel itself is hosted on
YouTube and is loaded only after a visitor opens it, from
`youtube-nocookie.com`; without JavaScript the ribbon is a plain link.

These frames contain underlying game artwork belonging to its respective
owners; that artwork is not covered by this website's MIT code license. No raw
game archives, palettes, sprite banks, or playable game files are included.

## About page research captures

`static/images/about/retail-geometry-tests.png` and `retail-shading-tests.png`
are unmodified screenshots supplied by Daniel Taylor for the About page on
2026-09-12. Their original filenames are `Screenshot 2026-08-19 at 00.02.56.png`
and `Screenshot 2026-08-19 at 09.21.39.png`.

The creator identifies these as generated test data loaded into retail Total
Annihilation during research into the original engine’s algorithms. They show
controlled geometry, orientations, colors, and shading. No exact executable
revision or fixture source was supplied; they illustrate the research process
and are not Nanolathe renderer captures or proof of a particular parity result.
Underlying Total Annihilation artwork remains the property of its respective
owners and is not covered by this repository’s MIT license.

The About narrative, project history, AI involvement, and development priorities
are based on the creator’s interview on 2026-09-12.

## Live materials viewer

`static/models/materials/annihilator.json` and `annihilator.png` are a single-pose
ARM mobile Annihilator presentation mesh and atlas derived from the same original
assets as the recorded comparison. They retain no game model hierarchy, COB
script, animation, or unit definition. Original artwork remains the property of
its respective owners and is not licensed under the website's MIT code license.

The browser viewer adapts revision `801c8b2`'s material/glint formulas and curated
face annotations, with WebGL projection, depth testing, and antialiasing. Its
neutral backdrop and shadow are browser presentation choices. Its optional
light orbit rotates the normally fixed highlight direction for inspection; reset
restores the engine direction. Source, conversion
commands, differences, and asset hashes are recorded in
`scripts/renderer-capture/live-materials/`. The in-game comparison remains
available below the viewer.

## ZRB cinematic teaching assets

The ZRB guide adapts `research/formats/zrb.md` at engine commit
`23332234bf03c8f0fd9a90d6b12b03323fbd3a13`, with an exact source snapshot in
`content/docs/zrb/research-source.txt`.

`scripts/zrb-example.py` independently authors two silent SMK2 clips, each with
16 frames, 64 × 32 stored pixels, 125 ms cadence, and no ring packet:

- `rectangle.zrb` (970 bytes): a 16 × 12 rectangle moves out and back, changing
  between three palette indices. Its palette stays fixed; display flags are 0.
  `rectangle.json` and `rectangle-frame-*.svg` / `rectangle-blocks-*.svg` supply
  the hero animation and optional instruction view.
- `example.zrb` (990 bytes): an original signal sweep uses the repeated-row
  display flag. Frame 8 changes the palette while retaining all indices.
  `example.json`, `frame-*.svg`, and `blocks-*.svg` supply the separate palette
  comparison, initially showing frame 7.

No retail video, audio, extracted colors, or decoder implementation source is
used. The generator reads the authored bytes to produce the JSON and SVGs;
the browser displays these decoded assets. The instruction map's colors and
dashes are explanatory overlays, not video pixels. All visual assets are
original website material under the MIT license.

Run `python3 scripts/zrb-example.py --check` for a standard-library verification
of both decoded scenes, motion, color changes, palette transition, packet
boundaries, and generated assets. The optional `--verify-ffmpeg` black-box check
matched all 32 stored RGB24 frames (196,608 bytes) during authoring. FFmpeg is
not needed to build or use the page. The website generator intentionally
decodes only these fixtures' solid/retain subset; it is not the engine's
general Smacker reader.

## Strategic icon player reference

- **Files:** `static/images/strategic-icons/*.png` (49 examples, 24×24 pixels).
- **Source:** Nanolathe engine commit `58397146593069d7f8ca50f3f371bc816d04e796`,
  `internal/client/strategic_icon_art.go`, icon vocabulary revision 6. These use
  the existing MIT-licensed engine geometry and bilinear preview sampler; they
  are not game screenshots, retail artwork, or AI-generated approximations.
- **Rendering:** `scripts/strategic-icon-examples.py` adapts only package/type
  names so the exact geometry and sampler run with the Go standard library.
  Cyan `(75,215,240)` is a sample owner tint on the website surface color.
  The page displays each PNG at native size and enlarged 3×.
- **Descriptors:** `data/strategic-icons.json` contains comparison families,
  every weapon glyph and role glyph, level samples, and nine named examples.
  Named examples were verified using the engine's `strategic-icon-sheet` tool
  against the local 278-definition reference catalog. Retail names are factual
  labels; no retail art or binary game data is distributed with these samples.
- **Reproduction:** run the generator with `--engine` pointing to the pinned
  checkout; `--check` compares all checked-in PNGs without changing them. A
  SHA-256 guard rejects changed geometry until its source is reviewed.

## October 3, 2026 beta redesign capture update

The new homepage and Features comparison uses actual Classic CPU / Modern GPU
output from engine `ac32756e0caffbc37e0fb80b21c03d3c641f1d21` and local diagnostic
harness `0ff16de52f9bdae852b2a128bd5cc59dd8ac9233`, on an Apple M3 Pro Metal
context. Both use the same committed tick 132, ordinary staged Great Divide
session, production presentation CRT binding, and 2× camera. Modern terrain
uses 64×64 synthesized tiles from the map's original 32×32 artwork, with
lighting, glow and default modern presentation effects. Foliage uses the
nearest-doubled fallback.

`static/images/renderer/v4/` contains native 960×640 lossless WebP captures
and 2-second, 30 FPS H.264 clips. WebP decoded pixels exactly match the raw
PNG captures. No screenshot cropping, resizing, recoloring, invented lighting
or compositing was used. These are Nanolathe outputs using separately installed
retail game data, not captures of the retail executable. Staging, exact
controls, cold/warm synthesis evidence, source hashes, provenance and
reproduction commands are in `scripts/renderer-capture/v4/README.md` and its
JSON evidence. Retail archives and derived tile caches are excluded.

## October 4, 2026 feedback captures and documentation icons

`static/images/renderer/v6/` contains 43 native lossless WebP images and 11 native
H.264 movies from production engine `617540c587e1b75d6d8ba7bf5243d24bea3f3bc2`,
The initial diagnostic harness is `33ee2ed83a21763f58668c39a2b4709e62179cb3`;
corrected camera and aircraft exports use local follow-up
`6c0cfd983f2d082b69fbdda0027811432a07a10f`.
They use original separately installed Total Annihilation data on actual Metal.
Greenhaven comparisons use healthy native trees and real synthesized 2× terrain
and feature sprites. Camera stops, transport/submarine water, nine-model edges,
fire and actual cooling wrecks are identified as staged engine scenes.
No images are composited, retouched or resampled. Lossless exports have matching
RGBA hashes; all 11 native-size clips fully decode at their expected frame counts.
Exact settings, source/binary hashes and reproduction are in
`scripts/renderer-capture/v6/README.md`, `verification.json`, and
`website-media.json`. Raw sequences, caches, executables and retail archives are
excluded. These game-art captures are separate from the MIT-licensed code.
The restored interactive material viewer keeps its existing 801c8b2 provenance.

The documentation directory uses original inline SVG category icons in
`layouts/partials/format-icon.html`, with texture and terrain thumbnails reused
from the existing authored 3DO/TNT example guides. No retail art is added to
these documentation icons; they remain original website illustration assets.

## Follow-up: corrected zoom, live water and aircraft shadows

All26 zoom views were recaptured after moving the extractor down one16-world-pixel
map cell to align its base with the actual metal patch. Native pixels remain
unchanged by export; revised source/binary hashes are in the v6 evidence.

`static/models/water/` contains two frozen presentation meshes and original palette
atlases, Blue-table variants, native terrain/poster and the engine’s projected
shoreline field. The browser study adapts617540c5 water equations at native
strengths; its WebGL raster, flat SHD bake, reflection occlusion/height fading and
filtering differ from the engine. It animates only presentation, with fixed wind
and poses; the separate native recording retains session movement and COB wakes.
Exact source, limitations, hashes and reproduction are in
`scripts/renderer-capture/live-water/README.md` and `manifest.json`. These original
game-art derivatives have the same separate ownership as the existing engine
captures; they are not covered by the website code’s MIT license. No retail
archive, complete unit/script bundle or terrain cache is included.

`shadows-off.webp`/`shadows-on.webp` are native617540c5 Metal captures of two
original Hurricane bombers at staged60/180-world-unit clearances, with only
SoftShadows toggled. Source/drawlist/setting/restoration and PNG↔WebP pixel proof
are in `scripts/renderer-capture/aircraft-shadows/`. They are a frozen altitude
study, with native100% shadow softness; they are not simulated flight footage.

## October 4, 2026 animated homepage hero

`static/images/renderer/hero-living-base-e2ac78cd.mp4` and its lossless WebP still
replace the previous static homepage hero. This is a 12-second, 720-frame, 60 FPS
production `--film` capture from engine
`e2ac78cda2a19ff77fb8ee04a6ed32fc8f2e8819`, with actual Metal execution, AA,
lighting, glow and genuine synthesized 2× terrain and feature sprites.

The capture-only fixture spaces original ARM buildings and units on Greenhaven,
queues ordinary patrols and construction, and prepares small footprint clearings
through the feature lifecycle, preserving indestructible map features. The Kbot
Lab produces Peewees; the commander builds an original wind generator. Movement,
COB animation, projectiles, combat and effects follow normal engine paths.
Production simulation, rendering controls, coefficients and defaults are unchanged.

The film copies the native 1280×880 world viewport from its 1408×944 surface,
removing interface chrome and messages through existing capture controls. There
is no further crop, resize, retouching, synthetic motion, compositing or optical
frame interpolation. H.264/yuv420p encoding compresses the recording with normal
lossy video compression, at native size and frame rate; there is no audio track.
The lossless WebP still exactly matches decoded RGBA of native frame 120 (2 seconds).

The separately installed game-art content is outside the website code’s MIT
license. Retail archives, synthesis caches, capture binaries and raw sequences
are excluded. Exact source/script, native frame hashes, export, settings and
local browser evidence are in `scripts/renderer-capture/home-hero-video/`.
The prior still's provenance is retained in `home-hero/` and Git history; its
unused served image has been retired. Earlier hero metadata remains in
`initial-review/media-manifest.json`.

## October 5, 2026 community map previews

`static/maps/previews/*.png` contains twenty minimaps extracted from the exact
community-map ZIPs identified by `static/maps/manifest.json`. The engine's
`tools/map-previews` verifies each source ZIP's size and SHA-256, parses its
authored TNT minimap, removes the same padding rectangle as the map chooser,
and resolves its palette indices through the reference install's base palette.
It preserves native pixels without resampling or synthesized terrain.

The twenty PNGs total 191,537 bytes. The manifest records every image hash,
size and published URL. Map ZIPs remain unchanged. Original map credits,
notices and source identities are preserved in the release packages and
`inventory.json` at the [Maps release](https://github.com/nanolathe-gg/nanolathe-gg.github.io/releases/tag/maps).
These previews retain the underlying assets' terms and are outside the website
code's MIT license.

## October 5, 2026 second community map batch

Ten additional authored minimaps accompany the expanded thirty-map catalogue:
Beta Tropics (Coasts), Blazters Beach, Center Command, PRO54 Tempest, Sail Here,
The Pass II, Capricorn Isles, Micro-TA-Machines, Crooked Creek and Thin Air.
They use the same verified TNT export described above. The new PNGs total
70,610 bytes; all thirty total 262,147 bytes. Existing map ZIPs and previews
retain their exact identities.

The new maps add 35,770,658 download bytes and 99,931,386 expanded bytes, with
no new shared feature dependency. The combined release inventory records
172,388,149 download bytes and 424,034,275 expanded bytes. Historical popularity
and recommendation sources, edition uncertainties, original notices and
engine acceptance are recorded in the engine's
`research/extensions/community-map-packages.md` and release provenance files.
The PNGs retain the original maps' asset terms; they are not website MIT assets.

## October 16, 2026 Cavedog bonus content

The `cavedog-bonus-units` add-on (`static/addons/manifest.json`) holds six
original archives from the reference install, byte for byte, with an
identity-only `nanolathe-mod.json`: `AFark.ufo` (FARK), `AFlea.ufo` (Flea),
`AScarab.ufo` (Scarab), `Cormabm.ufo` (Hedgehog), `CorNecro.ufo` (Necro) and
`corplas.ufo` (Immolator). The manifest's `contents` list records each
archive's size and SHA-256. None of the archives carries a readme. Every unit
definition carries Cavedog's copyright line. That these are the units Cavedog
released for download after patch 3.1 is a supported inference from published
accounts, not an established record.

Four map catalogue entries expand the reference install's bonus map archives,
their OTA/TNT bytes unchanged: Comet Catcher (`Cometctr.ufo`, also part of
The Core Contingency), Luschinfloggen (`floggen.ufo`), Mounds of Mars
(`Mndsmars.ufo`) and PC Games' Evad River Delta (`Evadrivd.ufo`). Their
authorship and release are unknown. Their minimaps under
`static/maps/previews/` come from the same verified TNT export as the
community maps and total 26,903 bytes. The engine repository's
`research/extensions/community-map-packages.md` records the source archives'
hashes and the packages' acceptance. These assets keep their original terms
and are outside the website code's MIT license.

## October 18, 2026 faction add-ons

Five packages under the add-on manifest's `factions` key carry third-party
factions and unit packs converted by the engine's `cmd/factionpack` from the
community releases as their authors published them, with no balance change:

- Argon 2.6 beta;
- Rhyoss as TA: Chaos Space 0.8 carries it (BlueBurst, 2005, from
  TAUniverse's `Chaos Space.zip`; the race is Monolithic Inc.'s), and Chaos
  Space's 45 Arm and Core units, which its credits attribute to M.A.D. TA,
  Creation Matrix, Aftermath Design, Mayhem Inc. and Scientific Design;
- The Lost Legacy 1.0 and its 35 Arm and Core units.

Each holds one converted `*.UFO` archive (the release's own units, weapons,
models, scripts, art and sounds, renamed into the package's tag where they
would meet a base game name), `FACTION-NANOLATHE.txt` naming the release's
SHA-256, the engine recipe and every rename, and the release's own readmes as
`RELEASE-<name>`: Argon's readme, The Lost Legacy's two, and Chaos Space's
about, mod and credits pages. The content keeps its authors' terms and is
outside the website code's MIT license. Talon and Mynn are not published.

## October 18, 2026 Switeck's TA Bugfix

The `switecks-bugfix` add-on (the manifest's `fixes` key) holds Switeck's
(David Sellick's) 1.7b6 build, the last one, from the TA Archive's mirror of
the release (`TA_Bugfix_v1-7b6.zip`, MD5
`190c96c16904b8fe2408e910ef9ac161`; ModDB's copy is byte-identical). The
package's only archive is the release's own `][BF17b6.ORG` renamed
`rev31.gp3` exactly as the release's installer renames it — 3,009,142 bytes,
SHA-256 `ff05c360172c88ec02253a371c1d4c4515c75fc586de4029b55fab324ea537f3` —
and the release's readme rides as a root document. The engine mounts it at
the patch tier, replacing the base install's patch archive. The readme's
Legalese grants distribution ("You may distribute this file in any way that
is legal … I relenquish all ownership of this file"); the archive contains
modified Cavedog data, and hosting it is the maintainer's 2026-10-18 decision
(engine DESIGN_MODS_MUTATORS D22, §5.7), with the Cavedog bytes staying
Cavedog's.

## October 18, 2026 curated community map batch

262 additional community maps join the catalogue from the TA Archive r2010
collection (the FileUniverse re-release of the TAMEC-era map corpus), selected
by a reviewable recipe in the engine repository (`tools/map-lab`): author
curated packs, AI-ready maps, era classics and unusual world families. Every
package keeps its source credits (`CREDITS.txt`) and the TA Archive page as its
homepage; the manifest records the author, players, map size, year and world
kind where the source carries them, and the browser shows them. All 262
packages were admitted by the engine's own map validator against the reference
install before upload.

The new maps add 777,170,411 download bytes. Their 262 previews total
2,971,892 bytes and are annotated minimaps: yellow marks metal deposits
(indestructible metal-bearing features, the engine's extractor-seed rule) and
green reclaimable ground, with the key recorded in the manifest. Thirty-five
of the maps reference a new shared package, `community-features`
(46,172,961 bytes), which carries the TAMEC2004 and TA Features 2013 feature
definitions and sprites those maps need; the engine installs it once for every
map that requires it. Two lab duplicates (`coast-to-coast-2`, `the-pass-ii`)
were skipped in favour of the published editions.

The combined catalogue is 296 maps and two shared packages, 1,001,273,458
catalogued bytes. The merged release inventory now records all 298 packages,
1,001,273,458 download bytes and 2,897,721,636 expanded bytes, including the
four Cavedog bonus maps the earlier record missed. These assets keep their
original terms and are outside the website code's MIT license.

## November 29, 2026 Centre Citadel compatibility package

`centre-citadel-v2-2@r2010-compat1` keeps the original OTA, TNT and credits
and includes the map's required community feature definitions and art. The
feature definitions are fallbacks so an installed mod keeps its existing
definitions. The new archive uses an immutable release filename and the
same minimap bytes. See the engine's
[community map package research](https://github.com/nanolathe-gg/nanolathe/blob/main/research/extensions/community-map-packages.md)
for the source identities and compatibility evidence.
