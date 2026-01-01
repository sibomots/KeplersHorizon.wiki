# Rules

Complete rules for Kepler's Horizon.

## Map Components

| Element | Description |
|---------|-------------|
| **Star Hex** | Hex containing a star (large or small) — graph node |
| **Base Star Hex** | Hex containing a large star (6 total, 3 per player) |
| **Space Hex** | Hex without a star or warpline |
| **Warp Line** | Bi-directional edges connecting stars for instant travel |

![Hex Map Overview](img/hex_map_overview.png)

*Screenshot: The game map showing star hexes (with star icons), warplines connecting them, and the hex coordinate overlay.*

---

## Ship Attributes

| Attribute | Code | Cost | Description |
|-----------|------|------|-------------|
| Power/Drive | PD | 1 BP/unit | Engine strength; movement + combat power allocation |
| Warp Generator | WG | 5 BP | Enables warpline travel (WarpShips only) |
| Beam | B | 1 BP/unit | Energy weapon; damage = power + tech level |
| Screen | S | 1 BP/unit | Absorbs hits = power + tech level |
| Tube | T | 1 BP/tube | Launches 1 missile/round; requires 1 PD |
| Missiles | M | 1 BP/3 | Projectile weapons; damage = 2 + tech level |
| SystemShip Racks | SR | 1 BP/rack | Carries 1 SystemShip per rack (WarpShips only) |

![Ship Stats Panel](img/ship_stats_panel.png)

*Screenshot: Console output from `fleet` command showing ship attributes — PD, B, S, T, M, SR values for each ship.*

---

## Technology Levels (Advanced Scenario)

Ships retain their original tech level permanently.

| Turns | Tech Level |
|-------|------------|
| 1-4 | Level 0 |
| 5-8 | Level 1 |
| 9-12 | Level 2 |
| 13-16 | Level 3 |
| ... | +1 per 4 turns |

Tech level adds to:
- Beam damage when hitting
- Missile damage (2 + tech level)
- Screen absorption when powered

---

## Movement Rules

1. WarpShips **must stop** at star hexes occupied by enemy ships
2. WarpShips may move **through** space hexes with enemy ships
3. Warplines are treated as space hexes for movement
4. Ships with PD=0 cannot move
5. PD used for movement is **not expended** — full PD available for combat
6. Cannot move onto enemy base star hex during turn 1

### Movement Costs

| Action | Cost |
|--------|------|
| Move to adjacent hex | 1 PD |
| Enter warpline at star hex | 1 PD |
| Travel full warpline | 1 PD |
| Pick up one SystemShip | 1 PD |
| Drop off one SystemShip | 1 PD |

![Movement Path](img/movement_path.png)

*Screenshot: Map view showing a WarpShip's movement path highlighted along warplines, with PD cost annotations at each stop.*

---

## Combat System

Combat occurs when enemy ships occupy the same star hex at the end of movement.

![Combat Engagement](img/combat_engagement.png)

*Screenshot: Two opposing fleets at the same star hex, console showing "COMBAT DETECTED at KORAL" message.*

### Combat Tactics

| Tactic | Code | Description |
|--------|------|-------------|
| **Attack** | `a` | Aggressive offense; best at 0 to +2 drive advantage |
| **Dodge** | `d` | Defensive; good at +1/+2 drive, hard to hit at 0/-1 |
| **Escape** | `e` | Withdrawal attempt (WarpShips only); must get "Escapes" vs all enemies |

> **Note:** The `escape` tactic is issued via `combat order`. If the escape succeeds, use the `retreat` (`rt`) command to choose the destination hex.

### Power Allocation

Each combat round, allocate PD to:
- **Drive (D)** — Maneuver for CRT row/column
- **Beam (B)** — Cannot exceed built capacity
- **Screen (S)** — Cannot exceed built capacity
- **Tubes (T)** — 1 PD per tube to fire missiles

**Constraint:** Beams/Screens and Missiles cannot be used in the same round.

![Power Allocation](img/power_allocation.png)

*Screenshot: Console showing a `combat order` command with power allocation — `co W1 a S25 d=2 b=3 s=0` — and the confirmation message.*

### Damage Resolution

1. Calculate hits from all weapons that hit
2. Subtract Screen power + tech level (if powered)
3. Apply remaining "effective hits" to ship attributes (owner chooses)
4. Ship destroyed when all attributes except WG reduced to 0

![Damage Application](img/damage_application.png)

*Screenshot: Console showing `combat apply` command allocating damage to ship attributes, with before/after ship stats.*

---

## Repair and Resupply (Advanced Scenario)

Ships must start their turn at a friendly base star hex.

- **Repair:** 1 BP repairs 1 unit of any attribute (up to original max)
- **Resupply:** 1 BP restores up to 3 missiles (up to original max)
- Tech level never changes
- SystemShips can be repaired/resupplied while loaded on a WarpShip

---

## Victory Conditions

| Condition | Description |
|-----------|-------------|
| **Dominance Victory** | Accumulate required VP (1/2/3 by scenario) |
| **Elimination Victory** | Destroy all enemy ships |
| **Draw** | Neither player has effective ships remaining |

---

## Combat Results Table (CRT)

The CRT determines hit/miss based on:
- Firing ship's tactic
- Target ship's tactic
- Drive difference (Firing Drive - Target Drive)

![CRT Diagram](img/crt_diagram.png)

*Diagram: Visual representation of the Combat Results Table showing hit/miss outcomes based on tactic combinations and drive differential.*

### Reading the CRT

| Firing Tactic | Drive Diff | vs Attack | vs Dodge | vs Escape |
|---------------|------------|-----------|----------|-----------|
| Attack | -3 or less | Miss | Miss | Escapes |
| Attack | -1, -2 | Hit | Miss | Escapes |
| Attack | 0, +1 | Hit+2 | Miss | Miss |
| Attack | +2 | Hit+1 | Hit+1 | Miss |
| Attack | +3, +4 | Miss | Hit | Hit |
| Attack | +5+ | Miss | Miss | Miss |
| Dodge | -4 or less | Miss | Miss | Escapes |
| Dodge | -2, -3 | Miss | Hit | Escapes |
| Dodge | 0, -1 | Hit | Hit | Escapes |
| Dodge | +1, +2 | Hit | Miss | Escapes |
| Dodge | +3+ | Miss | Miss | Escapes |
| Escape | -2 or less | Miss | Miss | Escapes |
| Escape | -1, 0 | Hit | Miss | Escapes |
| Escape | +1+ | Miss | Miss | Escapes |

---

[<- How to Play](How-to-Play) | [Combat ->](Combat)
