# Local MCP preview

Access starts off for each standalone or AU instance. Pairing enables all MCP tools for that client on the selected instance.

## Connect

1. Open the gear in the Selas window you want to pair. Turn on **Enable MCP** in the Control Panel.
2. In standalone Selas, click **Copy URL**. Add a **Streamable HTTP** server named **Selas** to your local assistant and paste `http://127.0.0.1:8765/selas/mcp`. Save the connection. The assistant must run on this Mac. For clients that only support stdio, expand **Use a local command instead** and paste **Copy Path** into **Command** with no arguments.
3. Click **Copy Request** and paste it into your assistant’s chat. This calls `request_access` for this window. Each time you enable MCP, Selas creates a new instance ID.
4. Compare the six digits in both places before clicking **Pair**. The displayed client name is self-reported. Deny unexpected requests. The request expires after one minute.
5. Ask your assistant to inspect the current sound. Closing the panel keeps MCP active. Turn off **Enable MCP** to revoke access and disable discovery.

One client can hold separate connections to several instances. Each instance accepts one connection. Closing an editor preserves basic inspection and playback while its Audio Unit stays loaded. Editor tools require the paired window. Re-pair if the host destroys and recreates the editor. Closing the instrument invalidates access. The HTTP listener runs only while standalone MCP is enabled. It binds to IPv4 loopback only. The Audio Unit never opens a TCP port. Use its stdio command directly or select its instance ID through the enabled standalone server. An approved client can pass returned data to its model provider.

## Local HTTP transport

The endpoint uses JSON responses to POST requests. Clients retain the returned `Mcp-Session-Id` after initialization and can DELETE the session to disconnect. Each session requires its own approval for each instrument. Idle HTTP sessions expire after 30 minutes. Requests need a Content-Length and JSON payload of at most 64 KiB. There is no SSE stream. Foreign browser origins and other Host values are rejected.

If port 8765 is busy, use the bundled stdio command or free the port and toggle MCP off and on. Only use the URL shown when the server is ready. Turning off standalone MCP closes HTTP sessions, including any access they hold to other instances. Independent stdio connections to those other instances stay active.

## Editing from an assistant

A paired assistant can inspect the instrument, library and devices, play notes, edit sounds and the workspace, change favourites and save new presets. File access, destructive changes and device changes still require local confirmation. Always use a trusted local client. Changing a sound can increase its level during performance.

1. Call `editor_state` with the paired `instance`. Check the current patch, dirty flag, active comparison side, `loading`, `browser` and `revision`.
2. Discover IDs with `inspect` using `section: "parameters"`. Use native units. Choices are indexed. The optional `prefix` matches the beginning of the exact parameter ID.
3. Supply the exact `instance`, latest `revision` and a unique string `requestID` with each editor mutation. Use the returned revision for the next edit. On a stale revision, read the current state and reconsider the edit. Host automation may change values between calls.
4. For a lost reply, retry the identical request with the same ID. Each connection caches the last 64 successful editor requests. Reusing an ID with different arguments fails. Playback, pairing and disconnect are separate from editor transactions.

Example arguments to `set_parameters` after substituting the current instance and revision:

```json
{
  "instance": "<instance>",
  "revision": "<revision>",
  "requestID": "opening-pad-01",
  "values": { "slot2Type": 1, "slot2Power": 1, "filterCutoff": 2400, "macro1": 35 }
}
```

The editor validates a complete batch before writing. A batch is one undo step. Writes use AU parameters, so normal host automation remains in effect. The reply contains actual changed values. The audio thread can see individual parameter writes within an edit. Split payloads above 45,000 JSON bytes. Use `undo` and `redo` on the current A/B side. Neither restores library, device or window preferences.

### Editor actions

| Task | Tools and scope |
| --- | --- |
| Sound design | `set_parameters` exposes the generated AU catalog, including master gain, all six sources, resynthesis, sampling, granular controls, filters, sends, returns, tuning and envelope settings. Values outside the declared range and fractional indexed values are rejected. |
| Modulation | `modulation_catalog` lists numeric IDs. `set_modulation` replaces one matrix slot (1–32). Use source and destination 0 and depth 0 to clear. `set_macro` targets macros 1–8. LFOs, curves, Math, Random and Multi-Mod settings use `set_parameters`. |
| Motion drawing | `get_pattern` returns the current pattern for module 1 or 2. Edit its points, 32 stored step values, active length, loop and sustain positions and return the complete pattern with `set_pattern`. |
| Expression | `set_expression` accepts 2–6 [x, y, bend] points for strike, press, glide, slide or lift. For independent negative glide use downward true and symmetry false. |
| Effects | `edit_effect` replaces, moves or copies processors using the same routing cleanup as the editor. Slots and positions are 1–12. Set type 0 to clear. For individual settings and effect preset values use `set_parameters`. Named effect preset menus remain local. |
| Samples | `get_zones` pages through 32 zones at a time. `edit_zone` duplicates, removes or updates a zone by zero-based index. Source numbers are 1–6. Update mapping, sequence, tuning, gain, pan, reverse, boundaries, crossfade and loop settings. File references are read-only. |
| Library | `search_presets` searches factory and user sounds without changing the browser filters. `load_preset` takes the returned ID. Set preview true to audition, poll `editor_state` until loading finishes, then use `browser` with commit or cancel. Commit or cancel before editing. `favourite` sets the star explicitly. |
| Saving and comparison | `save_preset` creates a new user sound and rejects name collisions. `compare` selects A or B or copies the current version across. Each side has independent `undo` and `redo`. |
| Workspace | `workspace` selects Synth, Routing, Effects, lower tabs, modules, effect or source inspectors, expanded editors, follow notes, monitor and pre-FX, dock bank, performance and virtual keyboard modes. Source 0 closes the source inspector. Mouse gestures, view zoom, clipboard and shortcut remapping stay local. |
| Audio and MIDI | `list_devices` lists available standalone device IDs and current preferences. The Audio Unit host owns hardware selection. |

### Protected actions

Send `request_local_action` with one action. The user reviews it in **Control Panel → MCP Agent**. A pending reply indicates a request only. Read `editor_state.localAction` for the outcome. Declining, disconnecting or changing the patch invalidates pending confirmation.

- `overwrite`, `delete` and `rename` apply to the current user sound. Rename opens the local metadata editor.
- `import_preset`, `export_preset`, `export_referenced`, `import_wavetable` and `import_sample` open a native picker. Supply a 1–6 source for WAV tables or WAV, SFZ and folder imports. The client cannot specify a path, enumerate the filesystem or run shell commands.
- `controller` selects a profile. Custom uses midi, travel and output bend ranges. `audio_output` and `midi_input` require a device ID from `list_devices`. These selections apply to the standalone session only. Use default to follow macOS output or all to receive all MIDI sources. `retry_audio` retries the current output. Stop playing before switching devices.

Recording, offline rendering and MIDI export are separate workflows.

## Playback

Use `play_phrase` with the paired instance ID and a `notes` array. Each item contains start time in milliseconds, duration in milliseconds, MIDI note and velocity. For example, `[[0,500,60,60],[0,500,64,50],[500,750,67,65]]` plays a dyad followed by G4.

The current patch plays a single score of up to 256 notes over 60 seconds, with a minimum duration of 10 ms per note and up to 12 simultaneous pitches. Overlapping notes of the same pitch are rejected. Wait for `inspect` to report `playing` false before starting another score. Playback requires an active audio render clock. Use `stop_phrase` to cancel the remaining notes without disconnecting. Disconnecting or revoking access also releases agent notes. Normal release envelopes and effects may still ring out.

## Expressive performances

Send `play_performance` once with the editor transaction fields (`instance`, `revision`, `requestID`) and a score. [Under the Door](examples/under-the-door.json) contains the full 147-note example for First Light. A shorter score looks like this.

```json
{
  "bpm": 80,
  "notes": [[0, 3, 60, 71], [1, 2, 67, 58]],
  "automation": [
    {"time": 0, "values": {"filterCutoff": 480, "press:60": 0.1}},
    {"time": 1.5, "values": {"filterCutoff": 1850, "press:60": 0.8}},
    {"time": 2.75, "curve": "linear", "values": {"filterCutoff": 600, "glide:67": -0.2}}
  ],
  "duration": 4
}
```

- Times are milliseconds unless `bpm` is supplied (10–400). In that case all times are beats at that fixed tempo. Optional `transpose` shifts notes in semitones. Rests are gaps between notes. Duration defaults to the last note-off or automation point. Leave time for the release before restoring a layered sound.
- Use native parameter IDs and units. Each point sets the incoming segment shape. `smooth` eases in and out, `linear` moves at constant speed and `hold` steps at the point. Lanes start at the current value unless explicitly set at zero. Indexed parameters may only appear at zero. FX order, response point counts and MPE bend range stay in the editor.
- Strike is note velocity. Use `press:60`, `slide:60` and `lift:60` for values in 0–1 and `glide:60` for semitones (±96). Keys use the pitch before transposition. Repeated strikes of a key share its timeline. Set a fresh point at each attack when needed.
- The renderer schedules note boundaries on the audio clock and evaluates curves every 16 samples or sooner at an event. The view samples live values at about 30 Hz. `inspect` and `editor_state` include `performance` with progress and temporary controls. The patch, host state and undo stack retain their base values.
- `ramp_parameter` takes `parameter`, `value` and `durationMs`. During a performance it replaces the remainder of an active continuous lane. At rest it starts a temporary ramp and holds. A manual edit or host automation takes that control back for the rest of the performance.
- By default the performance restores the patch automatically. With `hold: true` the last values stay active until **Keep Sound** (`keep_performance`, one undo step), **Stop & Restore** (`stop_phrase`) or disconnect. Keep can also capture a sound partway through. The agent's notes release on stop. Workspace navigation remains available while performing.
- One score at a time, up to 60 seconds, 256 notes, 12 simultaneous keys, 128 lanes and 1024 points within the 45,000-byte transaction limit. Times round to milliseconds. A host stop or seek during transport cancels the score. Playback needs an active renderer.

## Musical transport and live accompaniment

Use `play_performance` with `"clock": "transport"` to follow the host or standalone tempo. The same tool still accepts the fixed-time performances above. Use the usual `instance`, `revision` and unique `requestID` on each edit.

Try [Night Shift](examples/night-shift.json) on First Light. It starts on the next bar and repeats a four-bar bass line in 4/4. In standalone, adjust **Motion → BPM** while it plays. In an AU, start the host transport first. Then send the following part with a fresh revision to change the line on the next loop.

```json
{
  "clock": "transport",
  "replace": "nextLoop",
  "passes": 2,
  "duration": 4,
  "notes": [[0, 1.5, 40, 92], [2, 0.5, 47, 72], [3, 0.75, 43, 80]]
}
```

- **Clock** — omit `bpm` and `hold`. Times and durations are quarter-note beats with 9,600 ticks per quarter. A part lasts up to 256 beats. Minimum note and part length is 1/240 beat. The same note, automation, polyphony and request size limits apply per part. Set tempo externally, outside the automation lanes.
- **Start** — choose `now` (default), `nextBeat` or `nextBar`. Standalone uses a continuous 4/4 audio clock. Host beat starts use the meter denominator. Bar starts need the host meter and downbeat. Missing tempo, a stopped host or unavailable host timing can prevent playback.
- **Repeat** — `passes` counts total plays, defaults to 1 and accepts 0 for continuous looping or 1–65,535 for finite playback. Set `duration` explicitly to include rests at the end. At each pass the engine releases outstanding agent notes and rewinds the automation. A recognized host cycle restart also ends the current pass. A seek or stop cancels the performance.
- **Replace** — omit `start` and send `replace` as `nextLoop` or `nextBar` after playback begins. One replacement can wait at a time. The original part keeps playing until the requested boundary. When a finite part ends before a queued bar, Selas drops the replacement and reports `missedReplacement`. A stale edit cannot start a new part after the performance ends.
- **Monitor** — read `performance` in `editor_state` or `inspect` for the clock, local beat in the part, one-based iteration, pass count, waiting state and queued change. `boundaryBeat` gives the clock position of a pending grid start or bar change. `inspect` also reports host meter, position and cycle bounds when available. Read the revision again after a part change.
- **Take over** — editing an automated knob gives it back to the player for the rest of the session, including replacements. A live `ramp_parameter` uses milliseconds and lasts only through the current pass. **Stop & Restore**, `stop_phrase` and disconnect drop the queue and release agent notes. **Keep Sound** captures the current automation in one undo step and ends the performance.

## Read operations

- `inspect` with `section` set to `state` returns a versioned snapshot with patch identity, modulation routes, tempo, voices, expression and envelope levels. Host transport, standalone MIDI input names and the pairing editor's selection appear when available. The same snapshot is exposed at `selas://<instance>/v1/state`.
- Set `section` to `parameters` for generated identifiers, units, limits, choices, defaults and live values. An optional case-sensitive `prefix` filters IDs. Start with offset 0 and advance by the returned page size until reaching `total`. Each page has at most 32 entries.
- Leave at least 50 ms between inspect calls per instance. Each accepted read increments `sequence`. Snapshots are independent. Read again to refresh. The sequence is a request counter, not a patch revision.
- `disconnect` releases one target. If the app has restarted, rediscover the instance and request fresh approval.

## Standalone keyboard commands

Use **Control Panel → Keyboard Shortcuts** or the **Instrument** menu to see the current shortcuts. Press **⌘/** to search, edit or restore the bindings. Selas checks assignments against its other commands and common macOS shortcuts. The menu belongs to the standalone app so the AU leaves host key bindings alone.

| Default | Action |
| --- | --- |
| ⌘B / ⌘F | Browse sounds / start typing a search |
| ⌘S / ⇧⌘S | Save sound / save as |
| ⌘1–3 | Synth, Routing, Effects |
| ⌥1–6 | Modulation, Motion, Filters, Matrix, Expression, Macros |
| ⌘P / ⌘K | Performance / show or hide the piano |
| ⇧⌘A | Open Control Panel → MCP Agent |
| ⌘. | Stop Agent and disable pairing. This binding is fixed. |

Use the arrow keys in the sound list, Return to keep a preview and Escape to cancel. The existing undo and redo shortcuts remain ⌘Z and ⇧⌘Z.
