# Air Synth

Air drums, air keys and a hand-controlled synth. It runs in the browser on laptops and phones.

**Live:** https://kalpanikp.github.io/Air-Synth/

## Modes
**Drums**: strike downward into a pad, like hitting a drum, and stop sharply.
- Top row: Crash · Tom 1 · Tom 2 · Ride. Middle row: Hi-hat · Snare · Clap · Open hat. Bottom strip: Kick
- A harder strike plays louder. Both hands drum
- Sounds play the moment your hand stops, with no grid snapping

**Keys**: strike to play notes, always in key.
- Left ↔ right picks the note. The upper half plays an octave higher
- Left hand plays chords, right hand plays single notes. Lift your hand to release held notes
- Instruments: piano, acoustic and electric guitar, electric bass, violin, cello, flute, saxophone, trumpet, harp, organ, xylophone, harmonium

**Synth**: continuous control.
- Open your right hand to play, close it to stop. Left ↔ right = pitch, up ↕ down = filter
- Left hand height sets wobble speed (Wobble bass) or vibrato. Open left hand = more reverb. Moving your hands apart widens the sound
- Sounds: Supersaw lead, Acid, Wobble bass, Warm pad, Reese bass, Theremin

## Sound library (🎛 Sounds)
- **19 kits:** Acoustic, LinnDrum, CR-78, KPR-77, Roland R-8, Techno, three Breakbeats, Kit 3, Kit 8, Stark, 4-Op FM, Bongos, Cheebacabra 1–2, plus TR-808 style, 909 style, and Dhol & Tabla (synthesized in the browser)
- Any sound can go on any pad
- **Upload your own** WAV/MP3 samples. They're saved in your browser
- **Backing grooves:** House, Techno, Trap, Boom Bap, Bhangra, Reggaeton, Drum & Bass, Afro. They play with your chosen kit. Drop cuts the beat, and it returns on the next bar
- **4-bar looper** with overdub, plus optional snap to 1/16. **Rec** saves the mix as .webm

## Tips for reliable tracking
- **Light your hands well.** In dim light the camera drops below 20 fps and misses strikes. The fps and tracking time are shown bottom-right
- **Hit setting:** if hits are missed, use "Light touch". If it triggers when you don't mean it to, use "Hard hits"
- **Calibrate** once: sweep both hands across your comfortable reach for 6 seconds
- **On a phone:** use a stand, landscape, 60–80 cm away. On iPhone, turn the silent switch off

## Keyboard
`1 2 3` modes · `Space` beat · `D` drop · `L` loop · `K` clear loop · `R` record · `P` panic · `H` help · test pads: `A S J U I O`

## Credits
- Hand tracking: Google MediaPipe Hands. Audio engine: Tone.js
- Drum samples: Tone.js audio repo, from cwilso/web-audio-samples
- Instrument samples: nbrosowsky/tonejs-instruments (MIT). Its sources are VSCO2 CE, Karoryfer, University of Iowa MIS and Freesound contributors

The camera video never leaves your device.
