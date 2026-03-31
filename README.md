# Overtone Dashboard

An interactive browser-based tool for visualizing the harmonic overtone series of musical notes in real time.

**Live demo:** https://benedict-weiss.github.io/overtone-dashboard/

## Features

- Select multiple notes simultaneously using a clickable piano keyboard
- Real-time FFT spectrum analyzer (Web Audio API, fftSize 8192)
- Log-scale frequency display from 20 Hz to 20 kHz
- Automatic harmonic detection — identifies partials within ±5% of ideal frequencies
- Per-note color coding when multiple notes are active
- Overtone table showing harmonic number, frequency, note name, and intensity (dB)
- Waveform selector: sine, triangle, sawtooth, square
- Master volume control

## Usage

Open `index.html` in Chrome or Firefox — no build step or dependencies required.

1. Click piano keys to select notes (click again to deselect)
2. Use the octave selector to add the same note at different octaves
3. Press **Play** to synthesize and analyze
4. Switch waveforms to see how harmonic content changes (sawtooth and square are richest)

## Tech

Pure HTML/CSS/JS using the Web Audio API (`OscillatorNode`, `AnalyserNode`).
