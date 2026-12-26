# Pearls

A granular texture effect: it records its input into a buffer and plays it back as grains, a delay or a mix of both, through a reverb.

**This is a modified copy, not the original.** Pearls is by André Michelle and comes from
[`ports/pearls` in open-webclap](https://github.com/andremichelle/open-webclap/tree/006dc71da24c7498809fed31e55fb9a16c4519d4/ports/pearls)
(commit `006dc71`). Its sound is the code of Beads by Emilie Gillet, from
[pichenettes/eurorack](https://github.com/pichenettes/eurorack/tree/f4cfa7697095a28d292bff758beb51deb49b5a86) (commit `f4cfa76`) and
[pichenettes/stmlib](https://github.com/pichenettes/stmlib/tree/e3bd7c9cc00e4364166f9905c0509b6ffd0535ec) (commit `e3bd7c9`).
All of it is under the MIT licence, see [LICENSE](LICENSE); the font Lato is under the OFL. Pearls is not affiliated with or endorsed by
Mutable Instruments.

This copy is built with [circuit-forge](https://github.com/plugin-circuit-external/circuit-forge) as a threaded WCLAP.
What was changed, and what to know: [wclap/NOTES.md](wclap/NOTES.md).

- `plugin/`, `page/`: Pearls
- `eurorack/`: the parts of Beads and stmlib it uses
- `wclap/`: the build
