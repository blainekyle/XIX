# XIX (X-Input eXperiment)

[![Live Experiment](https://img.shields.io/badge/Live_App-GitHub_Pages-38bdf8?style=flat-square&logo=github)](https://blainekyle.github.io/XIX/)
[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg?style=flat-square)](LICENSE)

**Browser-based XInput gamepad synthesizer, particle visualizer, and loop sketchpad powered by Tone.js and the Web Gamepad API.**

Launch in browser: **[blainekyle.github.io/XIX](https://blainekyle.github.io/XIX/)**

---

## Overview

**XIX (`XIX.α0`)** turns any standard XInput / Xbox-compatible controller into a live polyphonic synth, percussion trigger, filter modulator, and visual neon particle emitter right inside the browser.

Connect a controller and press any button (or click anywhere) to initialize the Web Audio engine and reveal the live controller HUD, customizable metronome, and loop timeline.

## Controls & Synthesis Mapping

- **Face Buttons (`A`, `B`, `X`, `Y`) & D-Pad / Menu (`Back`, `Start`)**: Polyphonic fat-sawtooth chord & lead pads (`padSynth`) through a spacious stereo reverb bus.
- **Left Bumper (`LB`) + Right Analog Stick**: FM wobble bass (`wobbleSynth`) with live auto-filter rate & depth modulated in real time by right-stick X/Y deflection.
- **Right Bumper (`RB`)**: Wide 5-voice fat-square swell synth (`inceptionSynth`).
- **Stick Clicks (`L3` / `R3`)**: Synthesized membrane kick (`L3`) and metallic cymbal (`R3`).
- **Analog Triggers (`LT` / `RT`)**: Smooth +/-1200-cent pitch-bend detuning with live vertical HUD meters.
- **Built-In Metronome & Clip Loop Timeline**: Adjustable `40–240 BPM`, volume, pitch, and `Attack / Sustain / Release` envelope sliders, plus event recording into draggable timeline clips.

---

## License

Released under the [GNU General Public License v3.0](LICENSE).
