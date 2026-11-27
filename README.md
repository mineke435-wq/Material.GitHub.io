# Glass Sampler

A single-file Web Audio sampler (pads, felt piano, vocoder, spectral gate, granular, drums, modulation) with a 3D room visualizer that you can knead with your hands through MediaPipe Hands. Installable as a PWA.

## Hand tracking

Press **HAND** under the visualizer to start the camera and hold a hand up. A virtual glass hand appears in front of the sphere.

| Gesture | Visualizer | Default sound mapping |
|---|---|---|
| Push with fingertips / joints / palm | The surface dents and wobbles like jelly; the sphere never lets the hand pass through it | SQUEEZE -> Gate Focus, Gate Mix |
| Pinch (thumb + index) and pull | Grabs the sphere and stretches it | PULL -> Reverb |
| Stretch past the Tear limit | The sphere tears, particles burst and real grains fire | TEAR/SLICE -> Gate Boost |
| Swipe fast through the sphere | Small fragments, short grain burst | TEAR/SLICE |
| Squeeze from the sides | Width shrinks, height grows | WIDTH -> Gate Width, HEIGHT -> Filter, DEPTH -> Reverb |
| Move the hand | Hand follows the camera image | HAND X -> Gate Freq, HAND Y -> Filter, SPEED -> Pitch Bend |
| Move the hand toward the camera | The virtual hand moves toward the sphere | |

- Without a hand in view, visuals and sound are unchanged.
- **Hand Kneading** card: Finger, Push, Pull, Jelly, Damping, Smooth, Glow, Depth, Follow, Tear, Delay (0 = auto) and Pos X / Pos Y / Pos Z (shift where the virtual hand appears relative to your real hand). Every row of the HAND -> SOUND table can use any source and any destination (all modulation destinations are available, amount -1 to +1).
- Hand frames are buffered and interpolated, so motion stays smooth when inference time jitters. Camera / inference / buffer / audio latency is shown in the card and over the camera preview.
- The pinch posture calms the sphere (it no longer runs away while you reach to grab it).
- Settings are stored in localStorage (`gs_hand`) and are not part of presets.

## Modulation

S&H, LFO 1 and LFO 2 each have a **Power** switch (ON/OFF), a **Sync** switch (FREE or BPM-synced with note divisions from 4 bars to 1/32, triplets and dotted) and a destination. The BPM is the Drums BPM.
Destinations include the gate parameters, Filter, Reverb, Dynamics, Vocoder, Synth Dry, Volume, Loudness, grain density / size / pitch random / scatter / wet, EQ low / mid / high, Pitch Bend, Vibrato and Tape Speed.

## Other changes

- Keyboard: 2 to 7 octaves, shift the range with the arrow buttons, glass keys.
- Pads: WATER is replaced by SINE (near-pure sine tones, tuned by Tuning); new GLASS pad; GLITCH is the 17th pad and spans the full width; new STRINGS pad (bowed ensemble) next to the piano pads.
- PEDAL NOISE (pad and piano pedal) is heavier and binaural (interaural delay / level difference, head-shadow filtering, HRTF for the piano pedal).
- Defaults: Loud = 0, reverb time = 1.3 s.
- UI: original dark theme with simple flat faders.
- Tuning: OFF / SCALE / CHORD for grains, random pitches and hand pitch / tape control.
- Audio: spectral gate runs with a 4096 buffer and the context uses `latencyHint: 'playback'` to avoid crackles while the camera is running.
- UI is English only, with monochrome marks.

## Run

The camera and the service worker need **HTTPS or localhost** (`file://` does not work).

```sh
python3 -m http.server 8000   # http://localhost:8000
```

GitHub Pages: enable Pages for `main` / root and install it on your phone.

## Files

```
index.html      the app (HTML / CSS / JS in one file)
sw.js           offline service worker
manifest.json   PWA manifest
icon-192.png / icon-512.png
```

External libraries (CDN): three.js r128, @mediapipe/hands 0.4.1675469240, Google Fonts. They are cached by the service worker after the first load. No license is set yet; add the one you prefer.
