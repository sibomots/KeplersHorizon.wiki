# Combat

Complete combat mechanics for Kepler's Horizon.

## Combat Stages

Combat proceeds through four stages:

| Stage | Name | Description |
|-------|------|-------------|
| 0 | ORDERS | Both players issue orders for their ships |
| 1 | RESOLVE_READY | System resolves combat (automatic after both commit) |
| 2 | DAMAGE_PENDING | Players assign damage to their ships |
| 3 | RETREAT_PENDING | Stalemate resolution (after 3 rounds no damage) |

---

## Combat Commands

| Command | Alias | Description |
|---------|-------|-------------|
| `combat` | `cm` | Show current combat status |
| `combat order <ship> <tactic> <target> [power]` | `co` | Queue attack order |
| `combat commit` | `cc` | Submit all orders |
| `combat cancel` | `cx` | Cancel pending orders |
| `combat drafts` | `cd` | List pending orders |
| `combat apply <ship> pd=N b=N ...` | `ca` | Assign damage to ship |
| `retreat <ship> <hex>` | `rt` | Move retreating ship to adjacent hex |

### Tactics

| Tactic | Code | Description |
|--------|------|-------------|
| Attack | `a` | Aggressive offense; best at 0 to +2 drive advantage |
| Dodge | `d` | Defensive; good at +1/+2 drive, hard to hit at 0/-1 |
| Escape | `e` | Withdrawal attempt (WarpShips only); must evade all attackers |

> **Note:** The `escape` tactic (`e`) is issued as a combat order. If the CRT result is "Escapes" against every enemy that fires at the escaping ship, the escape succeeds and the player must then use `retreat <ship> <hex>` to choose a destination hex.

### Power Allocation

Each combat round, allocate PD to subsystems:

```
combat order <ship> <tactic> <target> d=<drive> b=<beam> s=<screen> t=<tubes>
```

**Constraint:** Beams/Screens and Missiles **cannot** be used in the same round.

---

## Scenario 1: Normal Combat Round (Damage Dealt)

```mermaid
sequenceDiagram
    participant A as Player A
    participant B as Player B
    participant CE as CombatEngine
    participant DB as Database

    Note over CE: Stage 0 (ORDERS)
    A->>CE: co W1 a S20 d=3 b=2
    CE->>DB: INSERT combat_orders (committed=0)
    A->>CE: cc
    CE->>DB: UPDATE committed=1
    CE-->>B: "Player A committed"

    B->>CE: co S20 a W1 d=4 b=1
    CE->>DB: INSERT combat_orders (committed=0)
    B->>CE: cc
    CE->>DB: UPDATE committed=1

    Note over CE: all_orders_committed() = true
    CE->>CE: resolve_round()
    CE->>CE: Beam fire loop (CRT calc)
    CE->>CE: Missile fire loop
    CE->>DB: UPDATE missiles (deduct fired)
    CE->>CE: Calculate net damage

    Note over CE: total_net_damage > 0
    CE->>DB: UPDATE stage=2
    CE-->>A: "DAMAGE REPORT: W1 took 3 damage"
    CE-->>B: "DAMAGE REPORT: S20 took 2 damage"

    Note over CE: Stage 2 (DAMAGE_PENDING)
    A->>CE: ca W1 pd=2 b=1
    CE->>CE: Validate (assigned==needed)
    CE->>DB: UPDATE ships SET pd=pd-2, beam=beam-1

    B->>CE: ca S20 pd=2
    CE->>DB: UPDATE ships SET pd=pd-2

    Note over CE: All damage assigned
    CE->>DB: UPDATE stage=0, round++
    CE-->>A: "Round 2 begins"
    CE-->>B: "Round 2 begins"
```

---

## Scenario 2: Successful Escape

```mermaid
sequenceDiagram
    participant A as Player A
    participant B as Player B
    participant CE as CombatEngine
    participant MG as MapGraph
    participant DB as Database

    Note over CE: Stage 0 (ORDERS)
    A->>CE: co W1 e S20 d=5
    Note right of A: Tactic 'e' = Escape
    A->>CE: cc

    B->>CE: co S20 a W1 d=2 b=3
    B->>CE: cc

    CE->>CE: resolve_round()
    CE->>CE: Beam fire: S20 fires at W1
    CE->>CE: CRT result: W1 ESCAPES (drive diff favorable)
    Note over CE: escape_attempts=1, escape_successes=1

    CE->>CE: Escape Logic: W1 tactic='e'
    Note over CE: escape_successes == escape_attempts
    CE->>DB: UPDATE ships SET escape_pending=1 (W1)
    CE->>MG: get_adjacent_hexes("0505")
    MG-->>CE: ["0504", "0506", "0405"]
    CE-->>A: "W1 successfully escapes!"
    CE-->>A: ">> Issue 'retreat W1 <hex>'"
    CE-->>A: "Valid destinations: 0504 0506 0405"

    Note over A: USER MUST ACT (turn blocked until complete)
    A->>CE: retreat W1 0504
    CE->>MG: Validate 0504 is adjacent
    CE->>DB: UPDATE ships SET at_hex='0504', escape_pending=0
    CE-->>A: "RETREAT: W1 withdraws to 0504"
```

---

## Scenario 3: Failed Escape

```mermaid
sequenceDiagram
    participant A as Player A
    participant B as Player B
    participant CE as CombatEngine
    participant DB as Database

    Note over CE: Stage 0 (ORDERS)
    A->>CE: co W1 e S20 d=2
    Note right of A: Low drive power
    A->>CE: cc

    B->>CE: co S20 a W1 d=5 b=4
    Note right of B: High drive power
    B->>CE: cc

    CE->>CE: resolve_round()
    CE->>CE: Beam fire: S20 fires at W1
    CE->>CE: CRT result: W1 HIT (drive diff unfavorable)
    Note over CE: escape_attempts=1, escape_successes=0
    CE->>CE: W1.damage_received += damage

    CE->>CE: Escape Logic: W1 tactic='e'
    Note over CE: escape_successes != escape_attempts
    CE-->>A: "W1 failed to escape."
    CE-->>A: "Ship remains in combat."

    Note over CE: W1 still in hex, participates in Round 2
```

---

## Scenario 4: Stalemate (3 Rounds No Damage)

```mermaid
sequenceDiagram
    participant Init as Initiative Player
    participant CE as CombatEngine
    participant MG as MapGraph
    participant DB as Database

    Note over CE: Round 1: stalemate_counter=1
    Note over CE: Round 2: stalemate_counter=2
    Note over CE: Round 3: stalemate_counter=3

    CE->>CE: resolve_round()
    CE->>CE: total_net_damage = 0
    CE->>CE: stalemate_counter >= 3

    CE->>DB: UPDATE stage=3 (RETREAT_PENDING)
    CE-->>Init: "STALEMATE: 3 rounds with no damage!"
    CE-->>Init: "You must withdraw all ships from hex"

    Note over CE: Stage 3 (RETREAT_PENDING)
    Note over Init: USER MUST retreat ALL ships

    Init->>CE: retreat W1 0504
    CE->>MG: Validate adjacent
    CE->>DB: UPDATE at_hex, escape_pending=0

    Init->>CE: retreat W2 0506
    CE->>MG: Validate adjacent
    CE->>DB: UPDATE at_hex, escape_pending=0

    Note over CE: All initiative ships retreated
    CE->>DB: DELETE combat_state
    CE-->>Init: "Combat ends - opponent controls hex"
```

---

## Scenario 5: Ship Destruction (Overkill)

```mermaid
sequenceDiagram
    participant A as Player A
    participant CE as CombatEngine
    participant DB as Database

    Note over CE: Stage 2 (DAMAGE_PENDING)
    Note over A: W1 has 5 HP, took 8 damage

    A->>CE: ca W1 pd=3 b=2
    Note right of A: assigned=5, needed=8

    CE->>CE: Validate assignment
    CE->>CE: assigned(5) < needed(8)
    CE->>CE: BUT: assigned(5) >= current_hp(5)
    Note over CE: Ship will be destroyed - VALID

    CE->>DB: UPDATE ships SET pd=0, beam=0
    CE->>CE: Check destruction: pd=b=s=t=0
    CE->>DB: UPDATE ships SET destroyed_at=NOW()
    CE->>DB: UPDATE games SET vp_B += 1
    CE-->>B: "VICTORY: +1 VP for destroying W1"
    CE-->>A: "Damage Applied. W1 destroyed."
```

---

## Scenario 6: Turn Blocked by Pending Retreat

```mermaid
sequenceDiagram
    participant A as Player A
    participant Done as DoneCommand
    participant DB as Database

    Note over A: Has escape_pending=1 ships

    A->>Done: done
    Done->>DB: SELECT ships WHERE escape_pending=1
    DB-->>Done: [W1, W2]

    Done-->>A: "TACTICAL: Retreat pending!"
    Done-->>A: "2 ship(s) must complete withdrawal:"
    Done-->>A: "  - W1"
    Done-->>A: "  - W2"
    Done-->>A: "Use: retreat <ship> <hex>"

    Note over A: Turn NOT advanced
```

---

## Decision Tree

```
+---------------------------------------------------------------------------+
|                     COMBAT TRIGGERED                                      |
|  System: create_combat() inserts combat_state with stage=0               |
|  System: Notifies both players of combat in hex                          |
+---------------------------------------------------------------------------+
                                  |
                                  v
+---------------------------------------------------------------------------+
|                     STAGE 0: ORDERS                                       |
+------------------------------------------------------- ------------------+
|  USER A: 'co <ship> <attack|dodge|escape> <target> [PD=n B=n S=n T=n]'  |
|  USER A: 'cc' (marks orders committed)                                   |
|  USER B: 'co <ship> <attack|dodge|escape> <target> [PD=n B=n S=n T=n]'  |
|  USER B: 'cc' (marks orders committed)                                   |
+---------------------------------------------------------------------------+
|  System checks: all_orders_committed()?                                   |
|    NO  -> Stay in Stage 0, notify waiting player                         |
|    YES -> Call resolve_round()                                            |
+---------------------------------------------------------------------------+
                                  |
                     all_orders_committed() == true
                                  |
                                  v
+---------------------------------------------------------------------------+
|                     resolve_round() EXECUTION                             |
+---------------------------------------------------------------------------+
|  Ship Loading: SELECT ... WHERE escape_pending=0                         |
|  (Ships pending retreat are EXCLUDED from combat)                        |
+---------------------------------------------------------------------------+
|  1. BEAM FIRE LOOP (for each ship in hex)                                |
|     +- IF power_b > 0 AND has target:                                    |
|     |     System: Calculate CRT result                                   |
|     |     System: Track escape_attempts/escape_successes on TARGET       |
|     |     System: Apply damage to target.damage_received                 |
|     +- ELSE IF tactic == 'e' (escape):                                   |
|     |     System: Log "holds fire (Escaping)"                            |
|     +- ELSE:                                                             |
|           (ship not attacking, no special action)                        |
+---------------------------------------------------------------------------+
|  2. MISSILE FIRE LOOP (for each ship in hex)                             |
|     +- IF missiles_data not empty AND power_t >= count:                  |
|     |     System: Calculate CRT for each missile                         |
|     |     System: Track escape_attempts/escape_successes on TARGET       |
|     |     System: Apply damage to target.damage_received                 |
|     |     System: DEDUCT missiles from ships.missiles                    |
|     +- ELSE:                                                             |
|           (no missiles fired)                                            |
+---------------------------------------------------------------------------+
|  3. NET DAMAGE CALCULATION (for each ship)                               |
|     System: net = damage_received - (power_s * shield_absorb)            |
|     System: Sum total_net_damage                                         |
+---------------------------------------------------------------------------+
|  4. ESCAPE LOGIC (for each ship with tactic == 'e')                      |
|     +- IF escape_attempts == 0 (unopposed):                              |
|     |     escape = true                                                  |
|     +- ELSE IF escape_successes == escape_attempts (eluded all):         |
|     |     escape = true                                                  |
|     +- ELSE:                                                             |
|           escape = false                                                 |
|                                                                           |
|     +- IF escape == true:                                                |
|     |     System: SET escape_pending=1                                   |
|     |     System: Use MapGraph to list valid hexes                       |
|     |     System: Log "successfully escapes! Issue 'retreat...'"         |
|     |     --> USER MUST: 'retreat <ship> <hex>'                          |
|     |         (Turn blocked until complete - enforced in Turn.cpp)       |
|     |                                                                     |
|     +- ELSE (escape == false):                                           |
|           System: Log "failed to escape. Ship remains in combat."        |
|           (Ship continues in next round)                                 |
+---------------------------------------------------------------------------+
                                  |
                                  v
+---------------------------------------------------------------------------+
|                     BRANCH: total_net_damage > 0?                         |
+------------------------------+--------------------------------------------+
|           YES                |              NO                            |
|    Stage -> 2 (DAMAGE)       |    stalemate_counter++                     |
|    Reset stalemate           |                                            |
|                              |    IF stalemate >= 3:                      |
|                              |       Stage -> 3 (RETREAT_PENDING)         |
|                              |       System: Notify initiative            |
|                              |         player must withdraw all           |
|                              |    ELSE:                                   |
|                              |       next_round++                         |
|                              |       Stage -> 0 (back to ORDERS)          |
|                              |       System: Broadcast next round         |
+------------------------------+--------------------------------------------+
                |                              |
                v                              |
+-------------------------------+              |
|  STAGE 2: DAMAGE_PENDING      |              |
+-------------------------------+              |
|  USER A (if has damage):      |              |
|    'ca <ship>                 |              |
|     pd=N b=N s=N t=N m=N'    |              |
|                               |              |
|  USER B (if has damage):      |              |
|    'ca <ship>                 |              |
|     pd=N b=N s=N t=N m=N'    |              |
+-------------------------------+              |
|  VALIDATION:                  |              |
|  +- assigned > needed:        |              |
|  |   +- assigned >= HP: OK    |              |
|  |   |   (overkill accepted)  |              |
|  |   +- assigned < HP: ERROR  |              |
|  |                            |              |
|  +- assigned < needed:        |              |
|  |   +- assigned >= HP: OK    |              |
|  |   |   (ship destroyed)     |              |
|  |   +- assigned < HP: ERROR  |              |
|  |                            |              |
|  +- assigned == needed: OK    |              |
+-------------------------------+              |
|  System: Apply to attributes  |              |
|  System: Check destruction    |              |
|    IF pd=b=s=t=0:             |              |
|       destroyed_at=NOW()      |              |
|       Award VP to enemy       |              |
+-------------------------------+              |
|  All damage assigned?         |              |
|    NO  -> Stay Stage 2        |              |
|    YES -> Check combat end    |              |
|      +- One side eliminated:  |              |
|      |   DELETE combat_state  |              |
|      |   Combat ENDS          +--------------+----> EXIT
|      +- Both sides remain:    |              |
|          next_round++         |              |
|          Stage -> 0           |<-------------+
+-------------------------------+

                                  |  (from stalemate >= 3)
                                  v
+---------------------------------------------------------------------------+
|                     STAGE 3: RETREAT_PENDING (Stalemate)                   |
+---------------------------------------------------------------------------+
|  Initiative player MUST retreat ALL ships from hex                        |
|                                                                           |
|  USER (initiative): 'retreat <ship> <hex>' for EACH ship                 |
|                                                                           |
|  System: Validates via MapGraph::get_adjacent_hexes()                    |
|  System: Moves ship, clears escape_pending                               |
+---------------------------------------------------------------------------+
|  All initiative ships retreated?                                          |
|    YES -> Combat ENDS (other player controls hex)                        |
|    NO  -> Turn blocked (enforced in DoneCommand)                         |
+---------------------------------------------------------------------------+
```

---

## Combat Results Table (CRT)

The CRT determines hit/miss based on:
- Firing ship's tactic
- Target ship's tactic
- Drive difference (Firing Drive - Target Drive)

| Firing | Drive Diff | vs Attack | vs Dodge | vs Escape |
|--------|------------|-----------|----------|-----------|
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

### Reading the CRT

- **Hit** --- Damage = Beam power + Tech level
- **Hit+N** --- Bonus damage added
- **Miss** --- No effect
- **Escapes** --- Target successfully evades (escape succeeds)

---

## User vs System Responsibilities

| State | User Action | System Action |
|-------|-------------|---------------|
| Combat Triggered | --- | create_combat(), notify players |
| Stage 0 | `co`, `cc` | Validate, store, check all committed |
| Resolution | --- | CRT, damage calc, escape detection |
| Stage 2 | `ca <ship> <assignments>` | Validate assignment, apply, check destruction |
| Escape Success | `retreat <ship> <hex>` | Validate hex (MapGraph), move ship |
| Stage 3 | `retreat <ship> <hex>` (all ships) | Validate, end combat |
| Turn Advance | `done` or `next` | **BLOCK if escape_pending** |

---

[<- Rules](Rules) | [Economy ->](Economy)
