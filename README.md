# The Lost Relic

A 2D platformer where you explore a jungle temple looking for a lost relic, built from scratch in C++ on top of our own entity-component-system engine. No Unity, no Godot, just SFML for the window, graphics, and audio, with everything else written by us for CMPUT 350.

**Team:** Bader Al Qasem and Aarman Dhal

[Watch the gameplay video](https://drive.google.com/file/d/1YpRZO1mXYz23ws_IdjEeIVrE8rthD0GB/view?usp=drive_link)

## Screenshots

| | |
|---|---|
| ![Main menu](screenshots/menu.png) | ![Exploring the temple](screenshots/exploring.webp) |
| ![Jumping past a hazard](screenshots/second-key.webp) | ![Opening the chest](screenshots/chest.webp) |
| ![Relic found](screenshots/victory.webp) | ![Pause menu](screenshots/pause.png) |

## The game

You explore a jungle temple split into three sections, each ending in a key. Every key you pick up is also a checkpoint, so if a hazard or a trap gets you afterward, you're sent back to that key instead of all the way to the start. The hazards speed up and turn redder with every key you collect, so the level gets harder the further in you go.

The treasure chest only opens once you're holding all three keys. Opening it wins the game. There's no health bar and no game-over screen, just a level that gets less forgiving the closer you get to the end.

### Controls

**Menus**
- Up / Down or W / S: move the selection
- Enter or Space: choose
- Escape: resume (pause menu)

**In game**
- Left / Right: run
- Z: jump (hold for a higher jump, let go early for a short hop)
- Z while on a wall: hop up the wall (up to 2 hops)
- Hold the away arrow + Z: wall jump off the wall you're sliding on
- Down: fall faster
- C: dash in the direction you're facing (once per second)
- Escape or P: pause
- F1: show or hide collision boxes (debug)

## Building and running

```
cmake -S . -B build
cmake --build build
./build/platformer/platformer -path ./assets/
```

Needs a C++20 compiler and CMake 3.28 or newer. SFML gets pulled in automatically by CMake's FetchContent, so there's nothing extra to install on most setups.

## How it's built

The engine underneath the game is an entity-component-system we wrote ourselves. Entities are just IDs, components are plain data (location, sprite, collision, and so on), and systems are the logic that runs over whichever entities have the components they care about each frame.

On top of that there's a scene stack: the main menu, gameplay, pause, and victory screens are each their own scene with their own entities and camera. Pause and victory sit on top of gameplay as overlays instead of replacing it, so the game freezes in place underneath them rather than disappearing.

For rendering, every sprite gets copied once into a single texture atlas at startup, and the sprite system batches everything by layer so a busy frame still costs only a handful of draw calls. The background uses that same layer system for parallax, so the jungle has some depth to it without any special-cased code for backgrounds. A couple of small shaders handle the glow on the keys and the chest, and the flicker on the torches, and a basic particle system handles embers and sparkles.

More detail on the design decisions and who worked on what is in [ABOUT.TXT](ABOUT.TXT).

## Result

Aarman and I got 100% on this project, and 100% on the class presentation for it too.

## License

MIT, see [LICENSE](LICENSE).
