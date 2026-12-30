# WebTracker

An attempt to get FamiTracker modules (.ftm / .0cc / .dnm) playing in the browser.

Right now there isn't a UI yet, its just the engine. But effects and instruments *should* behave how they do in any other tracker build.

You can hear it by rendering a song to a wav:

```sh
cd packages/webtracker
node scripts/render-wav.mjs ../../examples/assets/rainbow.0cc rainbow.wav
```
 `npm test` checks every chip plays at the right pitch.

## future roadmap

- [x] module parser (.ftm, .0cc, .dnm)
- [x] 2A03 + all other expansion chips
- [ ] live row viewer? (gui)
- [ ] skins
- [ ] easily embedable
- [ ] npm

The example song is Rainbow Tylenol by [em](https://msx.horse) (Kitsune²).
