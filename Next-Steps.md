# Next Steps

Features planned and known issues for Kepler's Horizon.

---

## Implemented Features

All core systems are functional:

| System | Status | Commands |
|--------|--------|----------|
| Combat | Complete | `combat` (`cm`), `co`, `cc`, `ca`, `cx`, `cd`, `retreat` (`rt`) |
| Movement | Complete | `move` (`m`), `pick` (`pu`), `drop` (`do`), `deploy` (`ds`) |
| Building | Complete | `build` (`bb`), `bn`, `bs`, `bc`, `bx`, `bd` |
| Economy | Complete | `extract` (`ex`), `market` (`mk`), `trade` (`tr`), `cargo` |
| Fabrication | Complete | `fabricate list` (`fab`), `fabricate <recipe>` |
| Equipment | Complete | `outfit list` (`out`), `outfit <ship> <item>` |
| Salvage | Complete | `salvage scan` (`jk`), `salvage <ship>` |
| Survey | Complete | `survey` (`sv`) |
| Sessions | Complete | `save`, `load`, `accept`, `reject`, `delete` |
| Quit/Exit | Complete | `quit` (auto-save, combat cleanup, opponent notify, lobby redirect) |
| Environmental Effects | Complete | `hex_events` system |
| Single-Player AI | Complete | Autonomy Agency (Common Lisp decision engine) |

### Quit/Exit Cascade

The `quit` command and EXIT button perform a full shutdown cascade:
1. Auto-save with lexer-safe name (`autosaved-YYYY-MM-DD-HH-MM`)
2. Nullify combat state (ships remain, combat re-triggers on reload)
3. Notify opponent via telemetry
4. Clear session game_id for all players
5. Update room status to 'finished'
6. Reset AI game context (thread stays alive for future games)
7. Redirect both players to lobby

### Single-Player AI (Autonomy Agency)

The AI opponent uses a multi-layered decision architecture:
- **C++ AASlate**: Gathers game state into a structured slate
- **ECL Bridge**: Marshals data to Common Lisp
- **Lisp DSL**: 8 modules (core, strategy, combat, movement, build, goals, economy, util)
- **Strategy Ontology**: 11 axioms (A1-A11) governing posture, theater coordination, and resource allocation
- **Mealy State Machine**: GATHER -> CALC -> RENDER loop with configurable tick interval

### Equipment Outfitting (Credits Sink)

The `outfit` command allows purchasing equipment with Credits:

| Item | Cost | Description |
|------|------|-------------|
| LRS | 50 CR | Long Range Scanner |
| TB | 75 CR | Transporter Beam |
| DRONES | 100 CR | Mining/Salvage Drones |

### Environmental Effects (hex_events)

The `HexEventEngine` provides modifiers for hexes:

| Effect Type | Function | Impact |
|-------------|----------|--------|
| NAVIGATION_HAZARD | `get_movement_modifier()` | +N PD cost to move |
| COMBAT_MODIFIER | `get_combat_modifier()` | CRT adjustment |
| EXTRACTION_MODIFIER | `get_extraction_modifier()` | Extraction rate change |
| SALVAGE_MODIFIER | `get_salvage_multiplier()` | Salvage yield change |

Effects are stored in `hex_events` table with expiration turns.

---

## Known Issues

### Fabricate Facility Check Not Enforced

The `fabricate` command should require presence at a SHIPYARD or REFINERY, but this check has a TODO comment and is not yet enforced.

**Location:** `fabricate_command.cpp:163`

### Stub Commands

These commands have tokens defined but only log to console without actual implementation:

| Command | Alias | Current Behavior |
|---------|-------|-----------------|
| `crt` | --- | Logs only |
| `hex <loc>` | --- | Logs only |
| `galaxy` | `gx` | Logs only |

---

## Planned Features

### UI Enhancements

- Combat chyron (scrolling status)
- Movement path preview
- Combat zone highlighting

---

## How to Contribute

Found a bug or have a feature suggestion?

- Check the [bug tracker](https://github.com/sibomots/KeplersHorizon/issues)
- Review the [contribution guidelines](https://github.com/sibomots/KeplersHorizon/blob/main/CONTRIBUTING.md)

---

[<- Module Authoring](ModuleAuthoring) | [Home](Home)
