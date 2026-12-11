# How I made Anthony's Puzzle

## The idea

I started from the p5.js [Orbit Control example](https://p5js.org/examples/3D-Orbit-Control/), where you hold the mouse and drag to orbit a 3D scene. I wanted to turn that interaction into a game: scatter the pieces of a picture (like a strawberry) as shards in 3D, and make the player orbit around until the shards connect into the finished object. Each level should be harder than the last.

## How I built it

I built the game with an AI assistant (Claude, by Anthropic). I came up with the concept and directed the design; the assistant wrote much of the code, and I playtested each version and asked for changes. This note records the decisions I made along the way.

## Design decisions (from playtesting)

1. **The core mechanic.** Shards are placed along lines of sight from one hidden camera position, so they only line up into the picture from that exact angle. Orbiting to find that angle is the whole game.
2. **No hints while playing.** The first version showed an alignment meter and "getting warmer" text, which made it too easy. I removed the meter, the text, the edge glow that brightened near the answer, and the sound cue.
3. **Plain white background.** I replaced the starry space background with a simple white stage.
4. **Better, more random shards.** Grid triangles were replaced with irregular glass-like pieces cut along random lines. Shards also tilt and wobble in 3D, which makes them harder to read from the wrong angle.
5. **Removed decoy shards.** Decoys (pieces that never fit) didn't add anything, so I took them out.
6. **Fixed shards blocking the camera.** On hard levels some shards floated right in front of the camera and filled the screen. Their depth and tilt are now limited so no corner gets too close.
7. **Random angles in 3D.** I noticed I could solve levels just by dragging left and right. Now every level starts from a random view, and the hidden angle always requires real up/down movement as well.
8. **Fixed a camera glitch.** Dragging all the way up or down made the view flicker as the camera flipped over the top. The camera now stops just short of straight up or down.
9. **More objects.** I expanded from 8 to 28 objects, dealt in a shuffled order so you don't see repeats.
10. **Removed lag.** p5.js was re-uploading the picture to the GPU for every shard on every frame. Drawing all shards in one batch and freezing the textures cut the per-frame work about 4×.
11. **Tried, then removed, a zoom requirement.** I tested making the scroll-wheel distance part of the answer, but it was frustrating (the picture looked right but wouldn't lock), so I removed it.
12. **Precise locking.** The game used to lock while the picture was still clearly broken, and pulled the camera onto the answer. Now the lock window is much tighter and there's no auto-pull, so you have to line the picture up yourself.
13. **Mystery mode.** The target is hidden behind a "?" so you don't know what you're building, with a **Show shape** button that reveals the black silhouette if you're stuck.

## Code map (`index.html`)

| Part | What it does |
|---|---|
| Styles and HTML | Layout of the title box, target box, buttons, start menu and win card |
| Object drawings | 28 functions that draw each object with the Canvas 2D API |
| `pickObj` | Deals objects from a shuffled deck so none repeat |
| `params` | Difficulty curve: shard count, scatter, tilt, wobble, lock window |
| `shatter` | Cuts the picture into random convex glass pieces |
| `build` | Creates a level: hidden angle, shard placement, textures |
| `p.draw` | Main loop: orbiting, lock check, drawing shards, confetti |
| Controls | Nudge, Show shape, sound toggle, keyboard shortcuts |
