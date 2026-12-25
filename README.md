# Furry 3D Bots

Furry 3D bot characters for the web. The fur, eyes, bodies, accessories and motion are all code: no 3D model files and no build step. Everything is in one HTML file, using [Three.js](https://threejs.org).

![Preview](images/preview.jpg)

## What it does

- 6 body shapes: Round, Pill, Cube, Drop, Cloud, Heart
- 12 fur colours, 6 eye styles, 5 eye colours
- Beards, moustaches, a bow tie, glasses, a headset, a beanie and a scarf
- 7 moods: Ready, Listening, Thinking, Working, Confused, Happy, Asleep
- Eyes follow the pointer. Drag a bot to turn it, tap to poke it
- A customizer panel, animated tool icons and a sample job where three bots work together
- Light and dark themes, phone and desktop layouts

![Shapes](images/shapes.jpg)

## Run it

Download the repository and open `index.html` in a browser. You need an internet connection, because Three.js and the font load from a CDN.

## Control it from code

```js
const [manager, scout, builder] = furryBots.bots;

manager.setLook({ shape: 'Heart', col: 'Red', eye: 'Tall', iris: 'Sky', hair: 'Moustache', acc: 'Glasses' });
manager.set('Happy');        // mood
scout.hop(scout.pos.x, 3);   // hop three times

furryBots.shapes;            // also: colors, eyes, eyeColors, hair, accessories, moods
```

## Change it

Look for these names in `index.html`:

| Name | What it controls |
|---|---|
| `COLS`, `IRIS` | Fur and eye colours |
| `EYES`, `HAIR` | Eye styles, beards and moustaches |
| `ACC` | Accessories |
| `MOODS` | Eyelids and pupils for each mood |
| `shp` | Body shapes. It exists twice, in GLSL and in JavaScript. Keep both the same |
| `bots` | Names, sizes, positions and starting looks |

## Good to know

- Needs a browser with WebGL 2.
- Quality drops by itself on slow devices. The frame rate is shown at the top right.
- The sample job is a scripted demo. No AI or store is connected.

## Licence

MIT. Free to use, change and sell, including in commercial work. See [LICENSE](LICENSE). Three.js (MIT) and the Geist font (SIL Open Font License) have their own licences.
