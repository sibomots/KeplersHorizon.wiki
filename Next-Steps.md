# Next Steps

Features planned for future development in Kepler's Horizon.

---

## Features In Progress

The following features are documented in the manual but not yet fully implemented:

### Session Management Commands

| Command | Status | Notes |
|---------|--------|-------|
| `save <name>` | Planned | Save game state by name |
| `load` / `load <name>` | Planned | List/load saved games |
| `delete` / `delete <name>` | Planned | Delete saved games |
| `quit` | Planned | Auto-save as 'lastgame' |
| `reset` | Planned | Reset current game |

### Information Commands

| Command | Status | Notes |
|---------|--------|-------|
| `crt` | Planned | Display Combat Results Table in-game |
| `hex <location>` | Planned | Show hex spatial information |
| `online` | Partial | Player connection status |
| `stats` | Planned | Game statistics overview |
| `system <name>` | Planned | Star system environmental info |
| `galaxy` | Planned | Overview of all systems and ships |

### Advanced Combat

| Feature | Status | Notes |
|---------|--------|-------|
| `combat apply` | In Progress | Damage allocation (defender chooses) |
| Retreat mechanics | Planned | Escape validation against all enemies |

---

## Environmental Features (Planned)

These features add tactical depth to star systems:

### Star System Constraints

- **Large Stars** — Base stars with construction/repair capability
- **Small Stars** — Regular star hexes, no special properties
- **Nebula Hexes** — Could affect sensor range or movement
- **Asteroid Fields** — Potential cover or movement hazard

### Environmental Effects

- **Radiation zones** — Damage over time
- **Gravity wells** — Movement cost modifiers
- **Sensor interference** — Hidden ship positions

---

## UI Enhancements (Planned)

### Status Display

- **Combat Chyron** — Scrolling status text in combat area
- **Enhanced VP Display** — Show player names and scores

### Map Features

- **Ship position overlays** — Visual fleet positions
- **Movement path preview** — Show planned routes
- **Combat zone highlighting** — Contested hexes

---

## Game Balance (Under Review)

- Missile drive constraint (max = PD + Tech)
- SystemShip combat effectiveness
- BP distribution in Advanced Scenario
- 3-round stalemate withdrawal rule

---

## How to Contribute

Found a bug or have a feature suggestion?

- Check the [bug tracker](https://github.com/sibomots/KeplersHorizon/issues)
- Review the [contribution guidelines](https://github.com/sibomots/KeplersHorizon/blob/main/CONTRIBUTING.md)

---

[← Rules](Rules) | [Home](Home)
