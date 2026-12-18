# Sample instruments

Choose **Multi-sampler** or **Granular** from the type menu on any source. Click its waveform or source number to reopen the inspector. Switching between the two engines keeps the same bank and mapping in that slot.

## First sound

Choose **Load Halo example** in an empty inspector. Halo is a stereo mallet instrument synthesised locally with three roots and two velocity layers. Play across the keyboard and vary Strike above and below 80. The sampler sustains the body with a crossfaded loop. Env 1 controls amplitude and release.

In Granular, loading Halo adds Slide → Position and Press → Density to free matrix slots. Choose **Map MPE** to add those routes to any other bank. Glide already follows pitch bend. Existing routes are preserved. With Position at 50%, Slide can scan both ways through the sound. Try reducing Size while raising Density to hear the transition from individual attacks to a continuous cloud.

## Loading and editing

Drop a WAV, folder or SFZ in the inspector, or use **Import**. The current bank stays playable until the replacement validates. Held voices finish on the previous mapping. Play a fresh note after an edit. Mute and Solo preserve the FM and ring inputs, while Power disables them.

- Drag the upper waveform handles for playback start and end. Drag the lower handles for loop in and out. Frame ends in the editor are exclusive. Forward loops support crossfading in frames. Ping-pong alternates direction at the loop boundaries. Reverse starts at the opposite end.
- Granular uses the playback range, wrapping grain reads inside it. Loop points and crossfade apply to sampler playback. Position sets the origin and Spray randomises it. Size spans 5–500 ms, Density spans 1–100 grains per second and Jitter spans 0–24 semitones. Reverse is the probability of flipping a grain. Choose Hann, Triangle, Tukey or Gaussian for its envelope.
- Playback lines track sample heads. Grain dots show the current read position horizontally and progress through the window vertically. The editor keeps your selection while you play. Gold shows the sounding zones and the peach outline marks your selection. Enable **Follow notes** to switch to the newest held zone. This setting is separate for each source and starts off.
- In the expanded editor, use Zoom and Pan to inspect the waveform. The grid runs from low to high notes horizontally and soft to loud velocities vertically. Drag an edge to resize. The highlighted column marks the root. Use the file menu for overlapping selections. **Audition** plays a half-second note through the patch at the selected range and velocity, including normal round robin.
- Edit tuning in cents, gain in dB and pan as −100 to 100. RR step and Length are one-based. Assign consecutive steps to matching ranges. One matching zone sounds per slot and note. The first matching sequence takes priority over overlapping layers.
- Right-click the waveform to reset boundaries or replace a bank. **Done** returns to the inspector and **Back** restores the previous monitor.

## File conventions

Use mono or stereo PCM WAVs. Samples retain their original rate. In a folder without an SFZ, WAV files at the top level are mapped by note names such as `Pad_C#4_v64_rr2.wav`. Separate tokens with underscores, spaces or periods. C4 is MIDI 60. A single unlabelled file defaults to C4.

Adjacent roots divide the keyboard at their midpoint. A velocity token gives the upper limit of its layer. The highest layer extends to 127. Files sharing a root and velocity form a sequence sorted by RR number and then filename.

For SFZ, select a folder containing a single UTF-8 map and its relative WAV paths to grant sandbox access. The map can refer to subfolders within that folder. Unsupported opcodes and unresolved samples stop the import. Supported settings include

- `<global>`, `<group>`, `<region>`, `sample`, `key`, `lokey`, `hikey`, `lovel`, `hivel`, `pitch_keycenter`
- `tune`, `transpose`, `volume`, `pan`, `offset`, `end`, `loop_start`, `loop_end`, `seq_length`, `seq_position`
- `loop_mode` values `no_loop`, `loop_continuous` and `loop_pingpong`

SFZ end positions are inclusive on import. Numeric settings round to whole units. Maps are limited to 1 MiB and 512 regions. Includes, scripts and disk streaming are outside this subset.

## Project recall and limits

Banks up to 8 MiB of decoded stereo float audio are embedded in AU state. Larger banks use read-only security-scoped bookmarks. Keep the source files with your project. If a link fails, select **Relink file or folder** and choose the file or the folder containing the original relative paths. The saved mapping survives a missing link.

A WAV can contain up to 16,777,216 frames. Active banks across six slots can hold 256 MiB of decoded stereo PCM. The DSP also caps shared audio including retiring banks at 512 MiB. Import buffers, waveform peaks and state copies use additional memory. Retired clips are reclaimed on subsequent producer operations.
