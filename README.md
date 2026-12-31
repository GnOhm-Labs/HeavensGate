# Heavens Gate

**A MIDI arpeggiator and step sequencer that looks like a piece of hardware.**
A VST3 plugin for 64-bit Windows, by GnOhm-Labs.

**Made with [Claude Code](https://claude.com/claude-code):** the ideas, the choices and the testing
are GnOhm-Labs'; Claude, Anthropic's AI, wrote the code for me.

Version 0.1.0, an early build.

![The ARP page: holding Cmaj7, with the pattern it plays](docs/screenshots/arp.png)

**Three looks:** white, striped and plain black. Right-click the bare panel to change.

![The striped look](docs/screenshots/striped.png)

![The plain black look](docs/screenshots/plain.png)

## Download

Get **HeavensGate-windows.zip** from the [releases page](https://github.com/KalleGnOhm/HeavensGate-releases/releases)
(64-bit Windows). Unzip it, copy the **HeavensGate.vst3** folder to

    C:\Program Files\Common Files\VST3

(Windows asks for permission), then restart your DAW or rescan.

> **Updating:** writing to that folder takes administrator rights, so in 0.1.0 the **get** button shows
> "couldn't update" there. Download the new zip and replace the folder instead.

## What it is

Heavens Gate takes the keys you hold, or a line you have recorded or drawn, and turns them into notes in time with
your DAW. It makes **no sound of its own**: put it on a track before a synth.

## What it does

- **ARP**: up, down, up/down, join, spread and random, over 1 to 4 octaves, with the pattern shown as it plays.
- **REC**: step-record notes, chords, rests and ties from your keyboard, then transpose the line by holding a key.
- **STEP**: a slider sequencer of 1 to 128 steps that stays in the scale you pick.
- **Orders** for REC and STEP: forward, reverse, ping-pong, pendulum, zigzag, walk and random.
- **Rhythm**: Euclidean fills and rotation, gate length, chance and mutate, with a seed that makes it repeatable.
- **Playing**: loop, chaos or once; re-trigger on a new chord, a new note, every bar or never; latch.
- **Chord names** on the display.
- **Looks**: white, striped or plain black, changed with a right click on the panel.
- **Presets**: save, load and step through them from the panel.
- **Updates**: the display says when a newer version is out, and **get** installs it.

![The REC page: a note, a chord, a tie, a rest and another note](docs/screenshots/rec.png)

![The STEP page: 24 steps in A harmonic minor](docs/screenshots/step.png)

The full guide is [Manual.pdf](Manual.pdf), and what changed is in [CHANGELOG.md](CHANGELOG.md).

## What is ours, and what comes from others

| Part | Who made it | License |
|---|---|---|
| The plugin: arpeggiator, sequencer, panel, presets, updater and manual | GnOhm-Labs/Claude Code | free download |
| Plugin interface: the VST 3 SDK | Steinberg | [MIT](licenses/VST3.txt) |
| Window toolkit: VSTGUI | Steinberg | [BSD 3-clause](licenses/VSTGUI.txt) |

This repository holds the downloads and the manual. The source code is not published.

## Known limits

- When its window is opened, it asks GitHub for the number of the latest version, to show the line on the display.
  Nothing is downloaded unless you press **get**.
- Windows only, and not code-signed.
- Tested mostly in Reaper.

Found something wrong? [Open an issue](https://github.com/KalleGnOhm/HeavensGate-releases/issues).

VST is a registered trademark of Steinberg Media Technologies GmbH.
