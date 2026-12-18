# Motion

Open **Motion** in the lower workspace. Click the leftmost dock button to switch between the original sources and Multi, Math and Random. Touch and Macro remain available in either bank. Drag a source onto a control, or click the source and drag controls to edit depth. The Matrix also accepts the new sources as Via multipliers.

Use the sliders icon beside a module's number for secondary controls. Select **Examples** to configure a module and add a route. Examples change the named modules in the current sound. An existing direct route keeps its depth. A full matrix needs a free slot first.

- **Rhythmic cutoff** uses Multi 1 to move filter 1 over a bar.
- **Evolving position** uses smooth Random 2 on the first granular source. Load a bank first.
- **Pressure vibrato** multiplies Press by LFO 3 in Math 1 and moves source 1 fine pitch.
- **Per-note pan** sends Random 1 in Strike mode to source 1 pan.

## Multi-Mod

Each Multi keeps a curve and a step pattern. Switching between them preserves the other drawing. Both use the same clock, loop, sustain, amount and offset. Expand to edit across the upper workspace and compare both outputs below. The gold cursor tracks the engine's pattern level before scaling. Histories show scaled outputs from the newest displayed voice or a shared signal.

Double-click to add or remove a point. Drag the large handles to move points and the smaller handles vertically to bend segments. Up to 32 points including the two fixed time endpoints are available. Grid snaps horizontal edits. In Steps, choose 1–32 steps and drag across several bars to paint. Glide sets the fraction of each step spent approaching its level. Drag the mint markers above the graph to change loop bounds or sustain. Use the sliders icon for exact values. Time and level span 0–1 and bend spans −1 to 1.

- **Note** restarts on every note. **Free** runs independently of notes. **Host** follows the host beat, including seeks and cycle restarts, and holds position while stopped. Without beat and transport data, Host runs at the synced rate. Standalone tempo defaults to 120 BPM.
- **Once** holds the final level. **Loop** starts at zero then repeats the marked interval. **Sustain** always runs per note, pausing at the marker until release. The amp envelope still determines voice lifetime.
- Rate spans 0.01–40 Hz. A synced division sets the duration of the complete pattern. One bar is four quarter notes. Dotted and triplet divisions follow the LFO conventions.
- Uni maps the drawing to 0–1 and Bi to −1…1. Amount multiplies the result by 0–2 before adding Offset and clamping to −1…1.

## Math and Random

Math reads A and B with independent scales from −2 to 2. Choose Add, Multiply, Minimum, Maximum, Crossfade (Mix from A to B) or Lag (one-pole smoothing of A with a 1 ms–5 s time constant). Gain and offset apply before clamping to −1…1. Each module can read earlier Math modules. Invalid forward or self inputs from host automation contribute zero.

Hold draws a new value each interval. Smooth interpolates between values. Strike draws one value per note and holds it. Timed modes support shared and independent note clocks. Low and High set the range before polarity conversion. Seed selects an independent deterministic sequence for each module. A new seed restarts that sequence. Reproducing a note sequence requires the same note order from reset.

## Routing and recall

Free and Host patterns, shared timed Random, macros, mod wheel and free-running LFO signals can drive shared effects. Direct LFO routes to effects always use the free-running signal. Math follows the voice's LFO, so Retrigger or an active unsynced rate route makes that Math chain per-note. Math is shared when all used inputs are shared. Lag ignores B. Shared generator controls also require shared inputs. Changing scope can pause a route. A warning in the Matrix identifies it, and restoring compatibility resumes it. The 32-slot matrix evaluates generators, then ordered Math, then destinations. Generator controls use the preceding control block's modulation, normally 16 samples.

The host stores controls and routes as AU parameters. Version 1 motion state stores the two drawings together in a bounded property list. Missing or invalid drawings restore defaults. Earlier sessions reset the new controls without changing older parameter IDs. Live phase, random stream position, editing selections and clipboard are transient.
