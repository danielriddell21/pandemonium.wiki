# Settings

Open settings from the title or pause menu. `←` and `→` adjust the highlighted option.

| Setting | Effect |
|---|---|
| Difficulty | Scales demon count and damage — **not** the map |
| Sound | On/off |
| SFX volume | Sound effect level |
| Ambient volume | Music/ambient bed level |
| Mouse sensitivity | Turn speed |
| Field of view | Camera FOV |
| Crosshair | Show/hide |
| Debug messages | On-screen diagnostics |
| Fullscreen | Windowed or fullscreen |

## Persistence

| File | Contents |
|---|---|
| `~/.config/pandemonium/settings.json` | Your settings |
| `~/.config/pandemonium/records.json` | Run history |

Both reload on the next run.

## Audio

The game runs silently if sound is off or no audio device is available — it does not fail to start. See [Audio](Audio) for how the sound is synthesised.

## Difficulty and seeds

Because difficulty does not alter generation, the same `--seed` produces an identical map on every difficulty. That makes it straightforward to replay a layout you liked at a harder setting. See [CLI](CLI).
