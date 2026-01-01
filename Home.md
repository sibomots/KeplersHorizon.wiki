# Kepler's Horizon

Welcome to the **Kepler's Horizon** wiki!

![Hero Banner](img/hero_banner.png)

*Banner: The Kepler's Horizon title screen showing warring fleets across a star map backdrop.*

Kepler's Horizon is a tactical space combat game where players build individualized ships, navigate a hex-based star map, manage interstellar economies, and resolve combat through strategic decision-making---without dice. Play against another human or challenge the AI in single-player mode.

## Quick Links

### Core Gameplay
- [How to Play](How-to-Play) --- Getting started, interface, and basic commands
- [Rules](Rules) --- Complete game rules
- [Combat](Combat) --- Combat mechanics and resolution
- [Economy](Economy) --- Resources, trading, and manufacturing

### Modules
- [Module: Kepler's Horizon](Module-KeplersHorizon) --- The default universe (Alpha/Beta factions)
- [The Milieu Codex](MilieuCodex) --- Detailed star system lore (**Kepler's Horizon Module**)
- [Module Authoring](ModuleAuthoring) --- Create your own universes
- [Next Steps](Next-Steps) --- Upcoming features and known limitations

## Game Overview

In a distant future, interstellar travel is possible through "warplines"---stressed space channels between stars that allow nearly instantaneous travel. Wars among the stars last generations, with huge advances in technology giving newer ships advantages over older ones.

The destructive power of weapons has become so great that space combat is a tactical guessing game. A clear hit will wreck or cripple all but the most powerful ships. The goal is to outguess your enemy---using weapons optimally where defenses are weakest, while avoiding a killing counterblow.

Beyond combat, players manage an interstellar economy: extracting resources from planets and asteroids, trading on fluctuating commodity markets, fabricating advanced components, and outfitting ships with specialized equipment. Knowledge of the star systems---tracked through the Milieu Codex---directly affects extraction yields, salvage success, and strategic options.

![Gameplay Sample](img/gameplay_sample.png)

*Screenshot: A mid-game view showing the hex map with fleet positions and the console displaying recent commands.*

## Game Modes

| Mode | Description |
|------|-------------|
| **Two-Player** | Two human players compete head-to-head |
| **Single-Player** | One human player vs. the AI Autonomy Agency |

In single-player mode, the AI controls the opposing faction using a Common Lisp decision engine that evaluates strategy, builds ships, maneuvers fleets, and fights battles autonomously.

## Modules

A **Module** defines a complete game universe. The game engine is universal; only content varies between modules.

| Module | Description |
|--------|-------------|
| **Kepler's Horizon** | The original frontier universe --- 28 star systems across Alpha and Beta territories |
| *Custom Modules* | Create your own using the [Module Authoring](ModuleAuthoring) guide |

When creating a game, the host selects which module to use.

## Victory Conditions

Accumulate Victory Points by occupying enemy base stars at the start of your turn. First to **3 VP** wins (Advanced scenario). Alternatively, destroy all enemy ships for an elimination victory.

## Ship Types

| Type | Code | Description |
|------|------|-------------|
| **WarpShip** | W1-W9 | Can travel between stars via warplines, may carry SystemShips |
| **SystemShip** | S01-S99 | Cannot travel between stars alone, must be carried by WarpShips |

## Resources

Eight types of raw materials power the economy:

| Resource | Abbrev | Uses |
|----------|--------|------|
| FERROUS | Fe | Hull construction, fabrication |
| RARE_EARTH | Re | Electronics, screens, advanced components |
| RADIOACTIVE | Rd | Power systems, weapons, missiles |
| CRYSTALLINE | Cr | Beams, warp drives |
| VOLATILE | Vo | Fuel, missiles, propulsion |
| WATER | H2O | Life support, coolant |
| ORGANIC | Or | Food, medicine, biological systems |
| EXOTIC | Ex | Special technology, warp-enhancing crystals |

Use `extract` (`ex`) to gather resources, `market` (`mk`) to check prices, and `trade` (`tr`) to buy/sell.

## Getting Started

1. Login at the web portal
2. Join or create a game in the lobby (or start a single-player game)
3. Select a module (universe) and scenario
4. Build your fleet and begin operations!
5. Use `quit` to save and exit at any time

![Getting Started Flow](img/getting_started_flow.png)

*Diagram: Flow from Portal login -> Lobby -> Game join -> Game start.*

---

*Kepler's Horizon (c) 2025 sibomots --- Licensed under BSD 3-Clause*
