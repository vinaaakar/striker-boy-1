# Technical architecture

The film is drawn live in the browser. There is no video file in it.

**Stack:** React 19, TypeScript, Vite, three.js, React Three Fiber, GSAP, AnimationMixer, Web Audio. Models are GLB files with lossless meshopt compression. Light in the places is calculated in Blender Cycles and stored as light maps; sun, lamps and shadows are live.

| Part | File | What it does |
|---|---|---|
| Director | `src/cinema/Director.ts` | Runs the 25 chapters, both modes, pause, jumps, choosing objects |
| Stage | `src/cinema/Stage.ts` | Loads the places of this chapter and the next, and throws the others away |
| Sound | `src/cinema/Sound.ts` | Voice, score, places, effects; lowers music under the voice |
| Performance | `src/cinema/perform.ts` | His movement, eyes and face |
| Camera | `src/cinema/shots.ts` | Keyed shots with a light hand-held movement; the curves cannot overshoot |
| Picture | `src/film/Film.ts` | Depth of field, bloom, colour, grain |
| Places | `src/places`, `src/environments` | College, hostel, library, hall, land, Earth |
| Chapters | `src/scenes/s01.ts` to `s25.ts` | One file each |
| Words and times | `src/scenes/script.json` | Made by `audio/build/narrate25.py` |

**Timing.** The audio clock is the story clock. When it pauses, everything pauses, so picture and sound cannot drift apart.

**Memory.** At most two chapters' places are held at once. Shared materials stay; everything else is freed.

**Speed.** Three picture settings (720, 1080, 1440 lines). If the computer falls behind, the picture size is lowered on its own and raised again when you choose a setting.

**Not used.** KTX2 textures: the encoder is not available here, so textures are JPEG. 