# Anthony's Puzzle

A 3D perspective puzzle game made with [p5.js](https://p5js.org/).

A picture has shattered into glass shards floating in space. Hold the left mouse button and drag to orbit the camera. From exactly one hidden angle every shard lines up again. Find it, hold it, and the pieces snap together into the finished object.

**Play it:** https://anthonyvalladares.github.io/anthonys-puzzle/

## How to play

1. Hold the left mouse button and drag to orbit the scene.
2. Hunt for the one angle where every shard fits. There is no meter and no hint arrow; trust your eyes.
3. Hold that angle for a moment and the shards lock together into the object.

- **Show shape** reveals the mystery object's silhouette if you're stuck.
- **Nudge** (or the `H` key) turns you part of the way toward the answer, but costs a star.
- Faster solves earn more stars (up to 3 per level).

## Features

- 28 hand-drawn objects (strawberry, owl, guitar, hot air balloon, and more), dealt in a shuffled order with no repeats until you've seen them all
- Irregular glass-like shards that tilt and wobble in 3D
- A random starting view and hidden angle each level, so solving needs both up/down and left/right movement
- Difficulty that ramps up every level: more shards, wider scatter, more tilt, and a tighter lock window
- Mystery mode: you don't know what you're building until it locks
- Assemble animation, confetti, and sound effects made with the Web Audio API
- Progress is saved in the browser, so you can continue where you left off

## Run it locally

It's a single HTML file with no build step. Open `index.html` in a browser (it needs an internet connection to load p5.js from a CDN), or serve the folder:

```bash
python3 -m http.server 8000
```

then visit http://localhost:8000.

## How it works

The game uses p5.js in WEBGL mode with `orbitControl()` for the camera.

- **Drawing the objects:** each object is drawn with the Canvas 2D API onto a hidden 512×512 image, which becomes the texture the shards are cut from.
- **Shattering:** the image is split by repeatedly slicing pieces along random lines, producing convex, glass-like polygons of varied sizes.
- **The perspective trick:** each level picks a hidden camera position. Every corner of every shard is placed somewhere along the line of sight from that hidden camera through its spot in the picture. From that one viewpoint the picture looks whole; from anywhere else the shards sit at different depths and tilts and look scattered. Shards can tilt and wobble freely as long as their corners stay on those lines, which is why they still fit perfectly from the right angle.
- **Locking:** every frame the game measures the angle between the current camera direction and the hidden one. Staying inside the lock window for half a second triggers the snap and assemble animation.
- **Performance:** all shards are drawn in a single batched draw call, with textures frozen as images so they are uploaded to the GPU only once per level.

See [HOW_I_MADE_IT.md](HOW_I_MADE_IT.md) for the design process.

## Credits

Created and designed by Anthony Valladares. Built with the help of Claude, an AI assistant by Anthropic, which wrote much of the code under my direction.

Built with [p5.js](https://p5js.org/), inspired by the p5.js [Orbit Control example](https://p5js.org/examples/3D-Orbit-Control/).
