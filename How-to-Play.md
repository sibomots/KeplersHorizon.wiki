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

### Turn Commands

| Command | Description |
|---------|-------------|
| `next` | Advance to the next phase |
| `done` | Complete your turn |

### Ship Building

```
build new <code> <name>     Create new ship draft
build set pd=X b=X s=X t=X m=X sr=X     Set attributes
build commit                Commit draft (spend BP)
build cancel                Cancel draft
build drafts                List pending drafts
```

**Example: Build a WarpShip**
```
> build new W1 Vanguard
> build set pd=5 b=3 s=2 t=1 m=6
> build commit
```
Cost: PD(5) + B(3) + S(2) + T(1) + M(2) + WG(5) = 18 BP

### Deployment

```
deploy <ship> <system>      Deploy ship to base star
```

**Example:**
```
> deploy W1 SONAL
FLEET COMMAND: Vanguard (W1) deployed to SONAL
```

### Movement

```
move <ship> <destination> [waypoints...]
```

**Example:**
```
> move W1 NIPPUR
NAV: Vanguard (W1) transit to NIPPUR [1310] complete. Power expended: 3 PD
```

### Combat

When ships occupy the same star hex, combat is triggered automatically.

```
combat order <ship> <tactic> <target> <allocation>
combat commit               Submit all orders
combat cancel               Cancel and rewrite
```

**Tactics:**
- `attack` — Aggressive offense
- `dodge` — Defensive maneuvering
- `retreat` — Escape attempt (WarpShips only)

**Example:**
```
> combat order W1 attack S25 d=2 b=3 s=0
> combat commit
```

### Information

```
status      Show game state
fleet       List your ships
```

---

## Tips for New Players

1. **Balance your ships** — Pure firepower ships are vulnerable
2. **Screen matters** — Absorbs hits = Screen power + tech level
3. **Missiles vs Beams** — Cannot use both in same combat round
4. **SystemShips need carriers** — They can't travel alone
5. **Hit and fade** — Don't commit everything to one battle

---

[← Back to Home](Home) | [Rules →](Rules)