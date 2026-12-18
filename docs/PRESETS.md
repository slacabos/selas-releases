# Sounds and presets

Click the sound name in the header to browse. The browser leaves the keyboard available. Click a result or use the up and down arrows to preview it. Play from the keyboard or MIDI controller. Selecting a sound never plays a note. Press Return or double-click to keep it. Escape restores the sound and unsaved edits from before browsing. The header arrows load the next or previous sound in the filtered list.

Search terms match titles, instruments, authors, collections, categories and tags. Choose Instruments or Collections in the sidebar to filter by family or collection. Use the group icon for ensembles and the Standard or MPE buttons to filter by controller. Explore shows different instruments first. Sort by name, category, collection or factory order from the sort menu. The heart toggles a favourite. Recent holds the last 30 confirmed sounds. Filters and scroll position belong to the editor instance.

Search for a title such as **Shout Chorus** to find a single preset, or **Big Band Brass** to browse that whole instrument. Use the left and right arrows beside the instrument or on the keyboard to move between related sounds that match the current filters. The description below the knobs explains how each one plays.

Each factory sound has three named controls in the browser. Try them while playing. Keep sound includes the knob changes as an undoable edit. Escape discards them. Saving the project during preview keeps the pre-browser sound. The same controls occupy slots 1–3 in Performance and Macros. The matrix shows their individual assignments.

## Editing

The asterisk marks edits. The ellipsis menu saves, duplicates, renames, deletes, imports, exports or initialises a sound. Factory sounds are read-only. Save a copy to make one your own. Enter tags separated by commas.

A and B each have their own sound and undo history. B starts as a copy of A on first use. The arrow copies the current side into the other. Switch to the destination to undo a copy. Use Command-Z and Shift-Command-Z for undo and redo when the editor owns keyboard focus. Hosts can intercept shortcuts, so both commands are also in the header. Each side retains up to 100 edits, with older undo records pruned when retained assets exceed 256 MiB. Library file changes are separate from sound edits.

Master volume, MPE bend range, Glide and Slide switches, and standalone tempo stay in place across sound changes. Projects recall those settings with the active sound. The inactive comparison and edit history are temporary. Host state restoration resets comparisons.

## Factory library

The library has 1,500 presets, plus First Light. There are 720 Standard and 780 MPE presets.

Numbers 301–1,500 cover 120 synthesised instruments and ensembles in 12 collections. Each instrument has ten variations. See the [source guide](ACOUSTIC_SOURCES.md) for the instruments behind each family. The first six variations use velocity and the mod wheel. The last four use per-note pressure, slide and pitch bend.

Search **Pure** for 595 acoustic presets with no added noise or wavetable layer audible at the default macro settings. Choose Standard for the 119 main sounds or MPE for 476 expressive variations. Raise **Warmth** to soften the upper harmonics. The [source guide](ACOUSTIC_SOURCES.md) describes the other macros, recorded sources and modelled voices.

### Resynthesis

Search **Resynthesis** for 1,090 sounds, or choose Resynthesis in any of the six source menus. Select one of 45 profiles grouped by family. Click the spectrum to edit that source. The bars show the newest sounding voice’s partials, with a reference spectrum at rest. Drag the spectrum to adjust Tone.

- **Dynamics** increases intensity and blends toward the second take where available.
- **Tone** tilts the balance between low and high partials.
- **Texture** controls the reconstructed noise, including bow friction and breath.

Try **Bridge Pressure** with an MPE controller. Press to increase dynamics, slide for brightness and bend one note in a chord. Lift changes the release. On a standard keyboard try **Cello** with the modulation wheel. The cello presets play an octave below the keyboard.

Grand, Cellos and Horn use four pitches and two dynamics. The other 38 recording sets use three pitches with one or two takes each. The Mandolin profile shares Strumstick measurements and adds alternating pick strokes. Notes outside the measured range use transposition. **Hybrid** sounds blend a profile with a custom wavetable. **Modelled vowels** use synthetic Ah, Oo or Eh formants. See the [recording credits](RecordingCredits.txt).

The 100 drum sounds use two sample layers, switching at MIDI velocity 80. Synth Bass keeps its electronic sources.

Saved patches retain their sources. Selecting a factory preset again loads its current voicing. Older builds cannot load the new resynthesis parameters.

### Other layered sounds

Try holding **Northern Silk** while you move Slide. Source 4 fades in above the pad while source 5 drifts across the stereo field. On **Arcade North**, raise Layer to bring out the lower pulse and its third harmonic. In **Full Orchestra**, solo sources 1 and 4 to hear the violin section and French horn separately. The Section macro adjusts the supporting parts.

These ten factory titles share the Big Band Brass instrument.

| Title | Controller | What changes |
| --- | --- | --- |
| Big Band Brass | Standard | The basic section tone responds to how hard you play. |
| Midnight Mutes | Standard | Darker tone, shorter notes and less reverb. |
| Brass Hits | Standard | Quick attack and decay, even with the keys held. |
| Swing Machine | Standard | A tempo-synced rhythm moves the level and brightness. |
| Shout Chorus | Standard | A higher layer accents the attack. |
| Octave Brass | Standard | A second part plays an octave below throughout the note. |
| Rising Horns | MPE | The section swells together. |
| Hot Section | MPE | Pressure brings out the upper harmonics. |
| Blue Brass | MPE | Pressure increases the depth of the pitch movement. |
| Empty Bandstand | MPE | A wide, moving sound with long release and reverb. |

Numbers 1–300 retain their original order across six collections of 50 MPE sounds.

| Collection | Playing suggestion |
| --- | --- |
| Origins | Try bass lines in the lower octaves and contrast soft and firm key strikes. |
| Aurora | Hold widely spaced chords and gradually increase pressure on one note. |
| Matter | Compare strikes below and above velocity 80. Slide to scan granular layers. |
| Pulse | Hold notes across a bar to hear the pattern. The patterns modulate sound and never generate notes. |
| Gesture | Apply pressure gradually for per-note vibrato. |
| Anomaly | Sweep slide and vary release velocity for resonant and noisy textures. |

Macros 4–8 control effect send, resonance, attack, release and pan on the 1,500 factory presets. First Light assigns Tone, Shape and Tail and leaves 4–8 free. Instrument families are independent of collections. Cedar, Copper and Steel are original stereo resonator samples synthesised at 48 kHz on first use. They do not require downloads.

## Storage and portability

Standalone and AUv3 use the same local App Group. Its library is in
`~/Library/Group Containers/466FPM4N37.com.slacabos.Selas.Library/Presets`.
The index holds user metadata, favourites and recent items. Use the editor for file management. The library stores self-contained user sounds. The AU exposes factory numbers 1 through 1,500, First Light as 0 and user sounds with stable negative numbers.

A version 1 `.selas` file is JSON containing identity and descriptive metadata, sparse parameter values keyed by stable identifiers, two Motion patterns, wavetables and sample archives. Missing controls take their factory defaults. Modulation routing uses the same IDs as the host. Unsupported versions or controls, invalid ranges, incomplete audio and invalid patterns fail before replacing a patch.

- **Export Portable** embeds the audio. Use this to share a sound or move it to a different Mac.
- **Export Referenced** retains any existing security-scoped file references. Already embedded assets stay embedded. Keep the original files accessible. If import cannot resolve a reference, restore the original files or export a portable copy on the source Mac.
- **Import** validates the document and adds a user sound. Duplicate user names require a different name. The import limit is 400 MiB including JSON encoding. Decoded audio is limited to 256 MiB across all six sources.
- Existing project files retain their original restoration rules. See [sample storage](SAMPLES.md) for relinking external audio. Project state includes embedded preset audio independently of the user library.

## Playing with expression

Click the keyboard icon in the header to open the settings panel above the keys. It temporarily replaces the modulation dock in the design workspace. Close it with the same icon or the × button. The panel lets you show or hide the piano, switch between Piano and MPE, and enable Glide and Slide independently. Turning Glide off hides both ribbons and extends the playable keys to their full height. Piano is the default for each new editor. Hold Shift at the start of a gesture to swap modes for that note.

- **Piano** plays successive notes as you move across the keys. Drag down into the bottom ribbon or up into the top one to bend the original note. Move back onto the keys while holding the pointer to keep bending without another attack.
- **MPE** bends continuously across the whole keyboard. With linear Glide, moving from the centre of C4 to the centre of G4 gives seven semitones. The bend stops at the configured range.
- Press lower on the key for a stronger Strike. Drag vertically for Slide. Scroll while holding a note to vary Press. A quick upward flick before release gives a stronger Lift. The virtual note has its own expression input, independent of connected MIDI devices.

Try Finger Paint. Play halfway down a white key, drag down into the ribbon, move sideways, then bring the pointer back up. Watch the live markers in Expression or Performance. A sound needs a matching modulation assignment for Slide or Press to change its tone.

## Editing expression

Each graph shows input horizontally and output vertically for the latest note. Lift shows the last release. The Glide graph shapes the size of a bend in both directions and keeps the centre in tune. Use the power icons on Glide and Slide to bypass those inputs without losing the assignments. With Generic selected, the default MPE range is ±12 semitones. Match the Glide range to your controller for accurate bends. The controller can also set it with RPN. Ordinary channel 1 pitch bend defaults to ±2.

Glide starts at the centre crosshair. Left and down mean negative pitch, right and up mean positive pitch. The lock mirrors edits by default. Unlock to edit either half separately, with up to six points per direction including the fixed centre. Click the half to edit or use Down and Up in the expanded editor. The shape menu applies to that side. Lock again to mirror the selected side onto the other one. Both curves and the lock are part of the sound.

Drag a point, double-click to insert one (up to six), or drag between points to bend the segment. Choose a shape from the menu or choose Linear to reset. Expand a graph for numeric percentage edits, point deletion and routing depths. Click + to add a destination. The five separate Curve generators on the Modulation tab remain available for additional shaping.

Response shapes are saved with the sound. Existing sounds start with linear responses. Glide and Slide switches and bend range stay in place across preset changes and are recalled with the host project.


### Controller calibration

Open the keyboard icon in the header and choose **Controller**. In standalone mode, Auto recognises LUMI / Piano M and Seaboard by MIDI port name on connection. With unknown or mixed controller families it uses Generic. All ports share one profile. Manual choices are remembered by detected family, with unknown and mixed inputs sharing one preference. In an AU host such as Logic select the profile manually. Auto uses Generic there. The host project saves the selection separately from sound presets.

The device name cannot reveal the controller's current settings. Match **MIDI range** to the controller's pitch bend range and **Key bend** to the amount sent at full travel. **Output** sets the maximum musical bend in semitones. Editing a range switches to Custom. Select Auto to return to the detected defaults.

For example, LUMI assumes ±48 MIDI range and ±2 key bend. A bend of 2/48 of the MIDI range reaches the end of the Glide graph and plays a whole tone with the default ±2 output and linear curve. Seaboard starts at ±48 for all three values. Calibrated profiles override member bend sensitivity messages. The virtual keyboard retains its own range, editable in the expanded Glide graph.
