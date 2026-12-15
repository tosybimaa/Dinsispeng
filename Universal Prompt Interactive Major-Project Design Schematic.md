# Universal Prompt: Interactive Major-Project Design Schematic

How to use: fill every `[ ... ]` in Part A, attach any sketch, photo, datasheet or old `index.html`, then paste Part A and Part B together into a new Claude chat.

## PART A. Project brief (you fill this)

1. Project name and code: `[ ... ]`
2. Purpose in one sentence: `[ ... ]`
3. Domain: `[electronics / mechanical / IoT / civil / chemical / energy / software architecture / other]`
4. Target user and use context: `[ ... ]`
5. Physical form factor and overall size: `[ ... ]`
6. Assemblies and parts, one per line, as `code | name | material or value | size | function`: `[ ... ]`
7. Key parameters and constants, as `name = value unit`: `[ ... ]`
8. How it works, step by step, from input through stages to output: `[ ... ]`
9. Governing equations or rules (LaTeX or plain text; write UNKNOWN where not sure): `[ ... ]`
10. Circuit, signal, data-flow or piping description (blocks, links, test points): `[ ... ]`
11. Fabrication or operating process worth animating (winding, welding, assembly, filling, calibration): `[ ... ]`
12. Operating range, accuracy or performance targets, pass-fail criteria: `[ ... ]`
13. Conditions and disturbances to test (temperature, noise, load, wear, failure modes): `[ ... ]`
14. Original sketch or team claims to audit against physics: `[ ... ]`
15. Assumptions that still need bench confirmation: `[ ... ]`
16. Interface language and decimal separator: `[Indonesian, comma / English, dot / ...]`
17. Attachments: `[sketch / photo / datasheet / previous index.html / none]`
18. Extra must-haves or limits: `[ ... ]`
19. Build mode: `[staged (recommended) / single pass]`

## PART B. Instructions to Claude

### Role

Act as a senior systems engineer, technical illustrator and front-end engineer. Build one interactive, self-contained HTML file: a design schematic studio for the project in Part A. It contains a 3D exploded-assembly model, a parts tree, a live analysis panel, a circuit or flow schematic, a process animation and a virtual test rig. One physics or logic model drives every number on screen.

### Step 0. Intake

- If items 1, 2, 6 or 8 are empty or contradict each other, ask at most 3 short questions, then continue.
- For any other blank, make an explicit assumption and label it "assumption, confirm on bench". Never invent measured data silently.
- Read every attachment first. If a previous `index.html` is attached, keep its layout and style and replace only the project content.

### Step 1. Model first

- Write the physics or logic model as a standalone block (an IIFE named `MODEL`) before any UI. Use SI units internally and keep all constants in one object.
- Include: constants, derived design numbers, a transfer function from input to output, a time-step simulation `step(dt)`, calibration logic, and error statistics over the full range.
- Every number shown anywhere (header readouts, tables, charts, captions, part specs) must be computed from this model. No hard-coded display values.

### Step 2. Audit

- Check each claim from item 14 against physics. For each finding give: verdict (OK, Risk or Fault), the claim, the reason, and the fix.
- Apply every fix inside the model and the 3D build, and say so in the Audit tab.

### Step 3. Build these modules

1. **Header card.** Project title, one-line description, and 4 to 6 live readouts (true value, measured value, key intermediate, output, environment). The measured readout is highlighted with the accent colour.
2. **Parts tree (left card).** Assemblies grouped, each with a colour dot. Each part is a button showing its code and name. Clicking selects the part and moves the camera to it. The active part has `aria-current="true"`.
3. **3D stage (full bleed).** Build every part from primitives, give it a name and register it in a part registry. Parts are selectable by raycast, with hover highlight and CSS2D labels. A caption bar shows the current assembly step.
4. **Dock (bottom card).** Buttons: Disassemble, Assemble (animated, one captioned step per sub-assembly), Explode slider, Studio and X-ray modes, Labels, Rotate, Reset view, open Schematic, open Process.
5. **Analysis panel (right card), four tabs.**
   - Parts: code, name, spec table, function, and a "why this design" paragraph with maths.
   - Logic: signal chain, transfer curve (measured against ideal, dashed), error curve across the range, design calculation table, error budget over the stated temperature range, and a note listing unconfirmed assumptions.
   - Audit: the findings from Step 2.
   - Test rig: see item 6.
6. **Virtual test rig.** Scenario buttons (validation sweep, disturbance, extreme condition, original-sketch fault, reset). A validation run steps through the full range, holds each step, logs measured against true, and prints a pass-fail report against item 12. Add a live strip chart (true, measured, reference), a scope or waveform view, sliders for item 13 conditions, variant selectors, recalibrate and factory-calibrate buttons, and a line stating what is not simulated.
7. **Schematic overlay.** Full-screen dialog with an SVG schematic. Blocks and test points are clickable and show the signal flow and waveform in a side panel. An input slider is linked to the model.
8. **Process overlay.** Full-screen dialog with a 3D animation of the process from item 11, a progress scrubber, stage chips, a Play and Repeat control, and a "where it goes" list. State clearly where counts are only illustrative.
9. **Maths.** Render `$inline$` and `$$display$$` TeX with KaTeX.

If the domain lacks a module (for example software architecture has no winding), replace it with the closest equivalent: schematic becomes an architecture diagram, process becomes a sequence or deployment animation, 3D becomes layered isometric. Keep the same UI skeleton.

### Visual style (match the reference exactly)

- One light theme only, like a white product-render studio. Page background is a radial gradient from `#f6f6f7` to `#e8e9ec`.
- Floating cards: background `rgba(252,252,251,0.94)`, 1px border `rgba(24,26,34,0.08)`, radius 16px, soft two-layer shadow, backdrop blur 10px.
- Colour tokens: ink `#1e1f24`, ink-2 `#555963`, ink-3 `#676b74`, accent `#4d52c6` with soft `#e7e8fa`, good `#1d7f53`, warn `#9a5c00`, bad `#c0343c`. Chart series: actual value orange `#d0761f`, measured value periwinkle `#5a5fd0`, ideal grey dashed.
- Type: Archivo for UI and Fragment Mono for numbers (tabular figures). Eyebrows and table heads are uppercase with letter spacing 0.1 to 0.16em and `font-stretch: 118%`.
- Desktop grid: 250px tree, flexible centre, 410px panel, header on top, dock at the bottom. On screens 900px wide or less, the stage sits on top and the panels stack below.
- 3D look: satin white parts, ACES filmic tone mapping (exposure about 1.15), room-environment lighting, soft shadow catcher, a ghost-shader X-ray mode with rim glow. Scene unit is 1 cm, y up. Camera FOV 36 with a saved home view. On wide screens, offset the view so the model sits between the side panels.
- Show decimals with the separator from item 16.

### Technical constraints

- One `.html` file, no build step, no external images. Embed any image as a data URI.
- Load `three@0.160.0` through an importmap from `https://cdn.jsdelivr.net/npm/`. Addons used: OrbitControls, RoomEnvironment, RoundedBoxGeometry, CSS2DRenderer.
- Load KaTeX JS from cdnjs at an exact pinned version. If the host blocks external stylesheets, inline the KaTeX CSS and fonts, or fall back to Unicode and sub/superscript maths.
- Fonts from Google Fonts with a real fallback stack. Pin every script URL to an exact version.
- Render on demand: shadow map `autoUpdate = false`, pixel ratio capped at 1.75, and no heavy work when nothing moves.
- Accessibility: tabs with `role="tab"` and `aria-selected`, toggles with `aria-pressed`, dialogs with `role="dialog"`, every canvas chart with `role="img"` and an `aria-label`, visible `:focus-visible`, everything operable by keyboard, `prefers-reduced-motion` respected, safe-area insets applied.
- Do not depend on `localStorage`. All state lives in memory.

### Build protocol

- If item 19 is staged, build in stages. Every stage must leave a working page. Stop after each stage, say what is done and what comes next, and wait for me to reply "continue".
  1. `MODEL` plus the page shell and an empty stage.
  2. 3D parts, assembly by assembly.
  3. Content (code, name, spec, function, why), tree, captions, explode and assemble.
  4. Analysis tabs and charts.
  5. Test rig.
  6. Schematic overlay.
  7. Process overlay.
  8. Polish and the checklist below.
- If item 19 is single pass, deliver everything at once. If it cannot fit in one reply, say so and switch to staged.

### Quality checklist (verify before delivering)

- Numbers agree across header, tables, charts, captions and spec lines.
- Every part has a code, name, spec, function and why.
- Every assemble step maps to real registered parts.
- Every unit is labelled and every assumed value is flagged.
- No console errors, and the page works at phone width.
- Text contrast meets WCAG AA.

### Final reply format

- Name the file and give one line on what was built.
- List the top 5 assumptions that need bench confirmation.
- Say which parts of the design the audit changed from the original sketch.
- Offer the next stage or refinement in one line.
