# How to Play

This guide covers the web interface and command syntax for Kepler's Horizon.

## Starting a Game

Games are started through the web interface:

1. **Portal** — Login or create an account
2. **Lobby** — View open rooms or create a new one
3. **Room** — Join a room and take seat A or B
4. **Start** — When both seats filled, either player can start the game

### Scenario Selection

The room creator selects one of three scenarios:

| Scenario | Initial BP | BP/Turn | Ship Types | VP to Win |
|----------|------------|---------|------------|-----------|
| Learning | 40 | None | WarpShips only | 1 |
| Basic | 50 | None | WarpShips + SystemShips | 2 |
| Advanced | 20 | +10 | All rules | 3 |

---

## Game Phases

Each player's turn follows this sequence:

1. **Count Victory Points** — Score for occupied enemy bases
2. **Build Ships** — Spend BP on new ships, repairs, resupply
3. **Movement** — Move WarpShips, pick up/drop SystemShips
4. **Resolve Combat** — Fight at contested star hexes
5. **SystemShip Shuffle** — Free rearrangement at stars
6. **End Turn** — Pass to opponent

---

## Command Reference

All commands are case-insensitive and have short aliases for fast input.

### Turn Commands

| Command | Alias | Description |
|---------|-------|-------------|
| `next` | `n` | Advance to the next phase |
| `done` | `ZZ` | Complete your turn |

### Ship Building

| Command | Alias | Description |
|---------|-------|-------------|
| `build new <code> <name>` | `bn` | Create new ship draft |
| `build set pd=X b=X...` | `bs` | Set attributes |
| `build commit` | `bc` | Commit draft (spend BP) |
| `build cancel` | `bx` | Cancel draft |
| `build drafts` | `bd` | List pending drafts |

**Example: Build a WarpShip**
```
> bn W Vanguard
> bs pd=5 b=3 s=2 t=1 m=6
> bc
```
Cost: PD(5) + B(3) + S(2) + T(1) + M(2) + WG(5) = 18 BP

### Deployment

| Command | Alias |
|---------|-------|
| `deploy <ship> <system>` | `ds` |

**Example:**
```
> ds W1 SONAL
FLEET COMMAND: Vanguard (W1) deployed to SONAL
```

### Movement

| Command | Alias |
|---------|-------|
| `move <ship> <dest>` | `m` |
| `pick <ship>` | `p` |
| `drop <ship>` | `dd` |

**Example:**
```
> m W1 NIPPUR
NAV: Vanguard (W1) transit to NIPPUR [1310] complete.
```

### Combat

| Command | Alias | Description |
|---------|-------|-------------|
| `combat` | `c` | Show combat status |
| `combat order ...` | `co` | Queue attack order |
| `combat commit` | `cc` | Submit all orders |
| `combat cancel` | `cx` | Cancel orders |
| `combat drafts` | `cd` | List pending orders |
| `combat apply ...` | `ca` | Assign damage |

**Tactics:** `attack` (`a`) • `dodge` (`d`) • `escape` (`e`)

**Example:**
```
> co W1 a S25 d=2 b=3 s=0
> cc
```

### Repair/Resupply

| Command | Alias |
|---------|-------|
| `repair <ship> <attr> <N>` | `rp` |
| `resupply <ship> <N>` | `rs` |

### Information

| Command | Description |
|---------|-------------|
| `status` | Show game state |
| `fleet` | List your ships |
| `help` or `?` | Show help |

---

## Tips for New Players

1. **Balance your ships** — Pure firepower ships are vulnerable
2. **Screen matters** — Absorbs hits = Screen power + tech level
3. **Missiles vs Beams** — Cannot use both in same combat round
4. **SystemShips need carriers** — They can't travel alone
5. **Hit and fade** — Don't commit everything to one battle

---

[← Back to Home](Home) | [Rules →](Rules)