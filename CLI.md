# CLI

```
pandemonium [flags]
```

---

## Flags

| Flag | Default | Description |
|---|---|---|
| `--seed <n>` | `0` | World seed. `0` picks a random seed, printed on start |
| `--width <n>` | `48` | Level width in tiles |
| `--height <n>` | `32` | Level height in tiles |

---

## Reproducible runs

The chosen seed and the current level number are printed to stdout on start and whenever a new level is generated, so a run can be replayed exactly — useful when capturing demos or chasing a generation bug.

Levels are deterministic from `--seed`, `--width` and `--height` together; changing the dimensions changes the maze even at the same seed.

Difficulty scales demon count and damage but **not** the map, so the same seed gives the same layout across all four difficulty levels.

---

## Examples

```bash
# A specific level, reproducibly
go run ./cmd/pandemonium --seed 42

# A larger maze
go run ./cmd/pandemonium --width 64 --height 48

# Replay a run you captured
go run ./cmd/pandemonium --seed 1755201 --width 48 --height 32
```

---

## Development

```bash
just build    # compile the binary into ./bin
just run      # build and run
just test     # run all tests
just lint     # golangci-lint
```
