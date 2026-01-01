# How to Play

This guide covers the web interface and command syntax for Kepler's Horizon.

## Getting Connected

### Account & Login

Visit the web portal to create an account or login with existing credentials.

![Login Screen](img/login_screen.png)

*Screenshot: The portal login page showing username/password fields and the CREATE ACCOUNT option.*

---

## Starting a Game

Games are started through the web interface:

1. **Portal** --- Login or create an account
2. **Lobby** --- View open games or create a new one
3. **Game** --- Join a game and take seat A or B (or start single-player)
4. **Start** --- When both seats filled (or single-player selected), either player can start the game

![Lobby View](img/lobby_view.png)

*Screenshot: The lobby showing available games, join buttons, and the CREATE GAME option.*

### Scenario Selection

The game host selects one of three scenarios:

| Scenario | Initial BP | BP/Turn | Ship Types | VP to Win |
|----------|------------|---------|------------|-----------|
| Learning | 40 | None | WarpShips only | 1 |
| Basic | 50 | None | WarpShips + SystemShips | 2 |
| Advanced | 20 | +10 | All rules | 3 |

---

## Game Interface

The main game screen is split into three areas:

![Game Interface Overview](img/game_interface.png)

*Screenshot: The split-view game interface showing the console panel on the left and the hex map on the right, with ships visible at star systems.*

### The Console

All commands are typed in the console input field at the bottom of the left panel. Results and messages appear in the scrolling log above.

### The Map

The hex map shows star systems, warplines (travel routes), and ship positions. Your ships appear in different colors based on ownership. Toggle between map and console log with the map button.

### Status Panel

The status panel shows current game state: round number, active player, phase, victory points, credits, and turn indicator (green = your turn, yellow = opponent's turn).

---

## Game Phases

Each player's turn follows this sequence:

1. **Count Victory Points** --- Score for occupied enemy bases
2. **Build Ships** --- Spend BP on new ships, repairs, resupply
3. **Movement** --- Move WarpShips, pick up/drop SystemShips
4. **Resolve Combat** --- Fight at contested star hexes
5. **SystemShip Shuffle** --- Free rearrangement at stars
6. **End Turn** --- Pass to opponent

---

## Command Reference

All commands are case-insensitive and have short aliases for fast input.

### Turn Flow

| Command | Alias | Description |
|---------|-------|-------------|
| `next` | `n` | Advance to the next phase |
| `done` | `ZZ` | Complete your turn |
| `quit` | --- | Save game and return to lobby |

The `quit` command auto-saves the game, clears combat state, notifies your opponent, and returns both players to the lobby. The saved game can be restored later with `load`.

### Ship Building

| Command | Alias | Description |
|---------|-------|-------------|
| `build` | `bb` | Show build usage |
| `build new <type> <name>` | `bn` | Create new ship draft |
| `build set pd=X b=X...` | `bs` | Set attributes on draft |
| `build commit` | `bc` | Commit draft (spend BP) |
| `build cancel` | `bx` | Cancel draft |
| `build drafts` | `bd` | List pending drafts |

![Build Commands](img/build_commands.png)

*Screenshot: Console showing a complete build sequence --- `bn W Vanguard`, `bs pd=5 b=3 s=2 t=1 m=6`, `bc` --- with the resulting ship confirmation.*

**Example: Build a WarpShip**
```
> bn W Vanguard
> bs pd=5 b=3 s=2 t=1 m=6
> bc
```
Cost: PD(5) + B(3) + S(2) + T(1) + M(2) + WG(5) = 18 BP

### Deployment

| Command | Alias | Description |
|---------|-------|-------------|
| `deploy <ship> <system>` | `ds` | Deploy ship to a star system |

**Example:**
```
> ds W1 ARVEN
FLEET COMMAND: Vanguard (W1) deployed to ARVEN
```

### Movement

| Command | Alias | Description |
|---------|-------|-------------|
| `move <ship> <dest>` | `m` | Move ship along warplines |
| `pick <ship>` | `pu` | Pick up a SystemShip onto a WarpShip |
| `drop <ship>` | `do` | Drop a SystemShip from a WarpShip |

![Movement on Map](img/movement_on_map.png)

*Screenshot: The hex map showing a WarpShip's path along warplines from one star system to another, with the movement command visible in the console.*

**Example:**
```
> m W1 KORAL
NAV: Vanguard (W1) transit to KORAL [1310] complete.
```

### Combat

| Command | Alias | Description |
|---------|-------|-------------|
| `combat` | `cm` | Show current combat status |
| `combat order <ship> <tactic> <target> [power]` | `co` | Queue attack order |
| `combat commit` | `cc` | Submit all orders |
| `combat cancel` | `cx` | Cancel pending orders |
| `combat drafts` | `cd` | List pending orders |
| `combat apply <ship> pd=N b=N ...` | `ca` | Assign damage to ship |
| `retreat <ship> <hex>` | `rt` | Move retreating ship to adjacent hex |

**Tactics:** `attack` (`a`) | `dodge` (`d`) | `escape` (`e`)

> **Note:** The escape tactic is the combat order to attempt withdrawal. If successful, use the `retreat` command to choose the destination hex.

![Combat Resolution](img/combat_resolution.png)

*Screenshot: Console showing a combat exchange --- both players have committed orders, the CRT displays damage dealt, and ships show updated stats.*

**Example:**
```
> co W1 a S25 d=2 b=3 s=0
> cc
```

### Repair/Resupply

| Command | Alias | Description |
|---------|-------|-------------|
| `repair <ship> <attr> <N>` | `rp` | Repair ship attribute (costs 1 BP/unit) |
| `resupply <ship> <N>` | `rs` | Resupply missiles (1 BP per 3 missiles) |

### Save/Load

| Command | Alias | Description |
|---------|-------|-------------|
| `save <name>` | --- | Save current game under a label |
| `load` | --- | List your saved games |
| `load <name>` | --- | Propose loading a saved game |
| `accept <name>` | --- | Confirm a load request from opponent |
| `reject <name>` | --- | Decline a load request |
| `delete <name>` | --- | Delete a saved game |
| `quit` | --- | Auto-save and exit to lobby |

![Save Load Commands](img/save_load_commands.png)

*Screenshot: Console showing the save/load workflow --- `save MyGame`, then listing saves with `load`, showing game names with turn numbers.*

> **Note:** Loading requires both players to agree. When one player types `load MyGame`, the other sees a prompt and must type `accept MyGame` to confirm.

> **Note:** Save names must contain only letters, digits, and dashes (e.g., `my-save-1`). The `quit` command automatically creates an auto-save named `autosaved-YYYY-MM-DD-HH-MM`.

### Information

| Command | Alias | Description |
|---------|-------|-------------|
| `status` | --- | Show game state |
| `fleet` | --- | List your ships with stats |
| `score` | --- | Show victory points, credits, tech level |
| `system <name>` | `sy` | Show star system details |
| `survey <name>` | `sv` | Show system facilities and resources |
| `cargo` | --- | Show ship cargo contents |
| `galaxy` | `gx` | Show galaxy overview |
| `recap` | --- | Recap recent game events |
| `help` or `?` | --- | Show help (or `help <topic>` for specific help) |
| `clear` | `cls` | Clear console output |

![Fleet and Status](img/fleet_status.png)

*Screenshot: Console output from `fleet` command showing a list of ships with their codes, names, locations, and current stats.*

---

## The Economy

The advanced scenario includes resource gathering, trading, manufacturing, and equipment outfitting.

### Resource Commands

| Command | Alias | Description |
|---------|-------|-------------|
| `extract scan` | `ex scan` | Scan for extractable resources (requires LRS) |
| `extract <ship> <resource>` | `ex` | Extract resource (requires TB or DRONES) |
| `market` | `mk` | Show market prices with trends |
| `trade buy <resource> <qty>` | `tr buy` | Purchase resources at market price |
| `trade sell <resource> <qty>` | `tr sell` | Sell resources (75% of market price) |
| `trade transfer <from> <to> <res> <qty>` | `ts` | Move cargo between ships |

![Market Interface](img/market_interface.png)

*Screenshot: Console showing `market` command output with resource types, current prices, and price trends (RISING/STABLE/FALLING).*

### Equipment Outfitting

| Command | Alias | Description |
|---------|-------|-------------|
| `outfit list` | `out list` | Show available equipment and prices |
| `outfit <ship> lrs` | `out` | Install Long Range Scanner (50 CR) |
| `outfit <ship> tb` | `out` | Install Transporter Beam (75 CR) |
| `outfit <ship> drones` | `out` | Install Mining/Salvage Drones (100 CR) |

Equipment enables economic operations:
- **LRS** --- Required to scan for resources and survey systems
- **TB** --- Extract resources from standard locations
- **DRONES** --- Extract from hazardous locations, conduct salvage operations

### Fabrication

| Command | Alias | Description |
|---------|-------|-------------|
| `fabricate list` | `fab list` | Show available recipes |
| `fabricate <recipe> [qty]` | `fab` | Manufacture items from raw materials |

### Salvage

| Command | Alias | Description |
|---------|-------|-------------|
| `salvage scan` | `jk scan` | Scan for salvageable wrecks (requires DRONES) |
| `salvage <ship>` | `jk` | Conduct salvage operation (requires DRONES) |

---

## Tips for New Players

1. **Balance your ships** --- Pure firepower ships are vulnerable to flanking
2. **Screen matters** --- Absorbs hits = Screen power + tech level
3. **Missiles vs Beams** --- Missiles do more damage but are consumable (cannot mix with beams in same round)
4. **SystemShips need carriers** --- They can't travel between stars alone
5. **Hit and fade** --- Don't commit everything to one battle; use escape (`e`) tactic to withdraw
6. **Invest in equipment** --- LRS and TB/DRONES open the economic game
7. **Knowledge pays** --- Survey systems to improve extraction yields and salvage odds
8. **Save often** --- Use `save` during BUILD_SHIPS phase to bookmark progress

---

## Further Reading

- [Rules](Rules) --- Complete combat resolution and game mechanics
- [Combat](Combat) --- Detailed combat stages with flow diagrams
- [Economy](Economy) --- Resources, facilities, and trading
- [The Milieu Codex](MilieuCodex) --- Star system lore and xenoform species

---

[<- Back to Home](Home) | [Rules ->](Rules)
