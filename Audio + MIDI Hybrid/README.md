# Audio + MIDI Hybrid

A lightweight **Swift Audio + MIDI hybrid engine** built with **AVAudioEngine** and **CoreMIDI**.
Designed as a clean foundation for instruments, samplers, synths, and MIDI‑driven audio apps on **macOS and iOS**.

---

## Features

- 🎧 AVAudioEngine–based audio graph
- 🎹 AVAudioUnitSampler for SoundFont playback (.sf2)
- 🔌 Automatic connection to all available MIDI inputs
- ⚡ Real‑time MIDI Note On / Note Off handling
- 🧩 Clean separation between Audio and MIDI layers
- 🛠 Easily extensible for effects, synths, and controllers

---

## Project Structure

```
Audio + MIDI Hybrid/
├── Audio/
│   └── AudioEngine.swift      # Audio engine + sampler
├── MIDI/
│   └── MIDIManager.swift      # CoreMIDI input handling
├── README.md
└── AudioMIDHybrid.xcodeproj
```

---

## Requirements

- Xcode 15+
- Swift 5.9+
- macOS 13+ or iOS 16+
- MIDI device (hardware, IAC, or virtual)

---

## Usage

### 1. Create the Audio Engine

```swift
let audioEngine = AudioEngine()
```

### 2. Load a SoundFont

```swift
audioEngine.loadSoundFont(
    url: Bundle.main.url(forResource: "Piano", withExtension: "sf2")!
)
```

### 3. Create the MIDI Manager

```swift
let midiManager = MIDIManager()

midiManager.onNoteOn = { note, velocity, channel in
    audioEngine.noteOn(note: note, velocity: velocity)
}

midiManager.onNoteOff = { note, channel in
    audioEngine.noteOff(note: note)
}
```

Plug in a MIDI controller or enable the IAC Driver and play 🎹

---

## Supported MIDI Messages

- Note On
- Note Off

(Designed to be easily extended for CC, Pitch Bend, Aftertouch, and MIDI Clock.)

---

## Roadmap

- 🎛 MIDI CC mapping
- 🎚 Effects chain (reverb, delay, filters)
- 🎹 Polyphonic synth engine
- ⏱ MIDI clock & transport sync
- 🎼 Sequencer / arpeggiator
- 📱 iOS UI bindings

---

## Philosophy

This project prioritizes:

- **Clarity over magic**
- **Low‑latency real‑time audio**
- **Explicit MIDI handling**
- **Minimal dependencies**

It is intended as a **starting point**, not a black‑box framework.

---

## License

MIT License

Use it. Modify it. Ship it.
