# Jamogan

A church pipe organ that runs in Chrome (or any modern browser) using the Web Audio API. Everything is one file, `index.html`, with no samples or build step. It is a sister project to [Jamotron](https://github.com/Howesabout/jamotron).

Open `index.html` in Chrome, click **Click to switch the blower on**, and play.

## Features

- 15 drawknob stops: a Great division (Bourdon 16′, Open Diapason 8′, Stopped Diapason 8′, Salicional 8′, Voix Céleste 8′, Principal 4′, Harmonic Flute 4′, Twelfth 2⅔′, Fifteenth 2′, Mixture III, Oboe 8′, Trumpet 8′) and a Pedal division (Subbass 16′, Octave 8′, Trombone 16′)
- Great to Pedal coupler and a tremulant
- Each pipe is additive synthesis with its own harmonic recipe, a breathy "chiff" as flue pipes speak, slower speech in big bass pipes and a slight random tuning per pipe
- A "Blower noise" switch (off by default) adds the low rumble of the organ's blower whenever it's switched on
- Stops can be drawn or pushed in while notes are held
- A 49-note manual (C2–C6) and a 32-note pedalboard (C2–G4)
- Swell pedal (volume and brightness of the manual), volume, and reverb with a chapel, church or cathedral building
- Five general pistons (`1`–`5`): Quiet, Celestes, Flutes, Hymn and Full organ; `0` is general cancel
- Mouse and multi-touch play, computer keyboard (`A`–`'` white keys, `W E T Y U O P` black keys, `Z`/`X` to move an octave), and Web MIDI input: channel 1 is the manual, channel 2 the pedals, and CC 7/11 work the swell
