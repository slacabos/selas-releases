<p align="center">
  <img src="docs/media/selas.png" width="88" alt="">
</p>

<h1 align="center">Selas</h1>

<p align="center">
  An expressive synthesizer for Mac, on its own or inside Logic Pro.<br>
  <a href="https://github.com/slacabos/selas-releases/releases/latest/download/Selas.dmg"><strong>Download Selas</strong></a> ·
  <a href="docs/media/under-the-door.mp3?raw=true">Listen to Under the Door</a> ·
  <a href="#getting-started">Getting started</a>
</p>

Hold a chord. Bend the top note a little sharp, let it settle, then bring up a shimmer on just that note. The rest of the chord stays where you left it.

That's the pleasure of playing Selas with an MPE keyboard. A regular MIDI keyboard works too, and you can try pitch bends and slides with a mouse on the 88 keys along the bottom.

![Selas playing Finger Paint, with a live waveform and separate response curves for Strike, Glide, Slide, Press and Lift](docs/media/expression.png)

## One sound, start to finish

[![Listen to Under the Door, a 59-second stereo MP3](docs/media/under-the-door.svg)](docs/media/under-the-door.mp3?raw=true)

*Under the Door* starts with **First Light**, the sound you hear when you open Selas. A second oscillator sits just a little out of tune with the first. Listen around **0:34** as the filter opens, then follow the last few notes as the attack softens and the reverb takes over.

The whole piece comes from one instance of Selas. You can [open the score](docs/examples/under-the-door.json) to see every note and control movement.

## Find a sound by playing it

Click the sound name and play a short phrase. Use **↑** and **↓** to try it on another instrument. Each of the 1,500 factory presets has three named knobs you can turn while you browse. **Return** keeps the sound and your tweaks. **Escape** takes you back, right down to the edits you hadn't saved.

![The Selas sound browser showing collections, the Shout Chorus brass preset and its Shine, Section and Width controls](docs/media/sounds.png)

Try **Shout Chorus** for a brass section with an extra upper voice on the attack. Play a few short chords, then turn up **Width** and listen to the space between the players.

Or search for **Mandolin**. Tap a key for a single pluck. Hold it and the pick starts alternating across the strings. On a **Standard** preset, raise the mod wheel to speed up the tremolo. On an **MPE** preset, press into the key.

## Take a sound apart

Each sound has room for six layers. You can see them all while you play, from the wavetable carrying the melody to a quiet layer of noise giving the attack a little grain.

Try turning a mallet into a pad. Choose **Granular** in an empty source and click **Load Halo example**. Hold a note, shorten the grains and raise the density until the individual strikes blur together. On an MPE keyboard, slide to move through the recording and press to bring in more grains.

Keep the original on **A** and try the stranger idea on **B**. Each side has its own undo history.

## Getting started

[Release notes and checksums](https://github.com/slacabos/selas-releases/releases/latest) · [Audio quality](docs/QUALITY.md) · [Recording credits](docs/RecordingCredits.txt)

Selas runs on **macOS 15 or later** on Apple silicon and Intel Macs.

1. [Download the disk image](https://github.com/slacabos/selas-releases/releases/latest/download/Selas.dmg), open it and drag **Selas** into **Applications**.
2. Launch Selas once. Play the on-screen keyboard or connect a MIDI controller.
3. To use Selas in Logic Pro, open the instrument slot on a software instrument track and look for **Selas** under **AU Instruments**.

The standalone app and Audio Unit share your sound library. You can also export a sound as a single `.selas` file to send to another player.

### Go further

[Browse and save sounds](docs/PRESETS.md) · [Bring your own samples](docs/SAMPLES.md) · [Draw modulation](docs/MOTION.md) · [Explore the acoustic instruments](docs/ACOUSTIC_SOURCES.md)

For a different way to write, [pair a local assistant over MCP](docs/MCP-SETUP.md). Ask it to play a phrase, change the filter over eight bars or try a different ending. The connection stays off until you enable it and approve the pairing.
