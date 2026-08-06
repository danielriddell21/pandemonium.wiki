# pandemonium

> *pandemonium* — all the demons, in one place.

A procedurally-generated, Wolfenstein-3D-style raycaster FPS written in Go with [Ebiten](https://ebitengine.org/) v2, in the visual spirit of the original DOOM.

Every run generates a fresh maze of rooms and corridors — staircases, lifts, raised platforms, the odd open-sky courtyard. Walk it with `WASD`, look with the mouse, dodge the demons, and reach the exit to collapse the level and spawn a new one. Levels are deterministic from their seed.

![pandemonium gameplay](https://raw.githubusercontent.com/danielriddell21/pandemonium/trunk/docs/demos/exploration.gif)

## Documentation

| Page | Description |
|---|---|
| [Features](Features) | Worlds, arsenal, bestiary, pickups and hazards |
| [Controls](Controls) | Keyboard and mouse bindings |
| [CLI](CLI) | Flags and reproducible runs |
| [Settings](Settings) | The settings menu and where it persists |
| [Architecture](Architecture) | The layered, headless-testable design |
| [Raycaster](Raycaster) | How the column renderer works |
| [World generation](World-generation) | The generation pipeline |
| [Audio](Audio) | The procedural synthesis |
| [Demos](Demos) | A tour of the features in motion |

## Install

### Homebrew (macOS)

```bash
brew install --cask danielriddell21/tap/pandemonium
```

### From source

On Linux and Windows, build from source:

```bash
go build ./cmd/pandemonium
```

<details>
<summary>Linux: OpenGL/X11 libraries</summary>

The window needs OpenGL/X11. On Debian/Ubuntu:

```bash
sudo apt install libgl1-mesa-dev libxrandr-dev libxcursor-dev libxinerama-dev libxi-dev
```
</details>

## Links

- [GitHub](https://github.com/danielriddell21/pandemonium)
- [License](https://github.com/danielriddell21/pandemonium/blob/trunk/LICENSE)
