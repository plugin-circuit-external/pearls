# Pearls

WCLAP of [Pearls](https://github.com/andremichelle/open-webclap/tree/006dc71da24c7498809fed31e55fb9a16c4519d4/ports/pearls) by André Michelle (MIT),
built from the original's sources with threads. Its sound is the code of Beads by Emilie Gillet (MIT). Not an official build, and not
affiliated with or endorsed by Mutable Instruments.

Build: `scripts/build-port.sh ../pearls` in `circuit-forge`.

## Sound

The DSP code is untouched. Compared with the author's own bundle at 44.1 and 48 kHz, 16 s each in 4 scenes with a transport that starts, stops, jumps
and changes its tempo, and with moving parameters (all qualities, freeze, sync): all output is the same to the bit, and so are the saved states. The
author's own 11 tests pass, too.

## What was changed

- `eurorack/stmlib`: `dsp/dsp.h` and `stmlib.h` take their portable code for WebAssembly, as the original's patch does for Emscripten.
- A new latency (after a change of Quality) is told to the host as CLAP asks for: the plugin requests a restart and reports it there. The original calls
  the host from the audio thread. A host that ignores restarts keeps the old latency, the sound changes all the same.
- What the page and the audio both use is atomic, and a state is loaded as a whole or not at all. The original is made for hosts with one thread.
- An input sample that is not a number counts as silence. Before, a single one muted the plugin until the next activation.
- A parameter value that is not a finite number is ignored. Before, one for Output muted the plugin until the next activation.
- The font Lato is in the bundle. The original loads it from Google with every opening of the editor.

## What to know

- A change of Quality or Record empties the recording, as in the original.
- Not tested: in a DAW, in openDAW, and with a host that really restarts the plugin for a new latency (only in a small test host of our own).
