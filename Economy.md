# Economy System

Kepler's Horizon includes an economic layer that adds resource management, trade, and manufacturing to the tactical combat gameplay.

![Economy Overview](img/economy_overview.png)

*Screenshot: Console showing `score` command output with credits balance, resources in cargo, and active fabrication jobs.*

## Currency: Stellar Credits (CR)

All economic transactions use **Stellar Credits (CR)**. Players start with credits based on scenario and can earn more by:
- Selling extracted resources
- Controlling systems with trade bonuses
- Winning battles (future feature)

## Commands

### Score
```
score
```
Display current game status: turn, phase, credits, tech level, and victory points.

### Extract
```
extract scan              # Requires LRS
extract <ship> <resource> # Requires TB or DRONES
```
Extract resources from the current star system. Ships need proper equipment:
- **LRS** (Long Range Scanner): Required to scan for resources
- **TB** (Transporter Beam): Extracts from standard locations
- **DRONES**: Extracts from hazardous locations

Aliases: `ex scan`, `ex <ship> <resource>`

![Extraction Commands](img/extraction_commands.png)

*Screenshot: Console showing `extract scan` output listing available resources at current star, then `extract W1 FERROUS` extracting resources.*

### Market
```
market             # Current prices with trends
market <resource>  # Price history
```
View the commodity market. Prices fluctuate each round based on:
- Player buy/sell activity (supply and demand)
- Random market forces
- Trends: RISING, STABLE, FALLING

Alias: `mk`

![Market Prices](img/market_prices.png)

*Screenshot: Console showing `market` output with all resource types, current prices in CR, and trend indicators.*

### Trade
```
trade list                                      # Base prices
trade buy <resource> <quantity>                 # Buy at market price
trade sell <resource> <quantity>                # Sell at 75% of market
trade transfer <from_ship> <to_ship> <res> <qty> # Move cargo
```
Buy and sell resources. Selling is at 75% of market price (the spread).

Aliases: `tr buy`, `tr sell`, `ts` (transfer)

### Cargo
```
cargo              # Show all ship cargo contents
```
Display what resources each of your ships is carrying.

### Fabricate
```
fabricate list              # Show recipes
fabricate <recipe> [qty]    # Manufacture items
```
Convert raw materials into components.

Alias: `fab list`, `fab <recipe>`

![Fabricate Commands](img/fabricate_commands.png)

*Screenshot: Console showing `fabricate list` with available recipes and their costs, then `fabricate missiles` to queue production.*

### Outfit
```
outfit list              # Show available equipment and prices
outfit <ship> lrs        # Install Long Range Scanner
outfit <ship> tb         # Install Transporter Beam
outfit <ship> drones     # Install Mining/Salvage Drones
```
Purchase and install equipment on ships using Stellar Credits.

Alias: `out list`, `out <ship> <item>`

### Salvage
```
salvage scan          # Scan for salvageable wrecks (requires DRONES)
salvage <ship>        # Conduct salvage operation (requires DRONES)
```
Requires DRONES. Salvage operations allow recovery of resources and equipment from wreck sites.

Alias: `jk scan`, `jk <ship>`

## Resources

| Resource | Abbrev | Uses | Notable Sources |
|----------|--------|------|-----------------|
| FERROUS | Fe | Hull construction | The Anvil (ARVEN), The Shatter (CAYRU) |
| RARE_EARTH | Re | Electronics, screens | Jewel (BELIX), The Shatter (CAYRU) |
| RADIOACTIVE | Rd | Power, weapons | Limited deposits |
| CRYSTALLINE | Cr | Beams, warp drives | Glassine (XYLEN) |
| VOLATILE | Vo | Fuel, missiles | Shepherd (ARVEN) |
| WATER | H2O | Life support | Verdance (ARVEN), Hanging Gardens (ASTREX) |
| ORGANIC | Or | Food, medicine | Verdance (ARVEN), Dagan's Rest (BRION) |
| EXOTIC | Ex | Special technology | Keplerite (QUELL) |

### Extraction Yield Modifiers

Your faction's knowledge level at a system (via the Milieu Codex) directly affects extraction yields:

| Knowledge Level | Yield Modifier | Explanation |
|-----------------|---------------|-------------|
| Unknown | 25% | Prospectors operate blind, missing most deposits |
| Charted | 50% | Basic geological data improves targeting |
| Surveyed | 100% | Precision extraction with detailed surveys |
| Intimate | 100% | Deep knowledge confers no additional yield bonus |

Use `survey` (`sv`) to upgrade knowledge levels at star systems.

## Fabrication Recipes

| Recipe | Output | Time | Cost |
|--------|--------|------|------|
| missiles | 4 missiles | 1 rd | 2 Fe, 1 Rd, 1 Vo |
| adv_missiles | 4 missiles (+dmg) | 2 rd | 2 Fe, 2 Rd, 2 Vo, 1 Re |
| tubes | +1 tube | 3 rd | 5 Fe, 3 Re, 2 Cr |
| beams | +1 beam | 3 rd | 8 Fe, 4 Re, 3 Cr |
| screens | +1 screen | 3 rd | 6 Fe, 2 Re, 4 Cr |
| tech | +1 tech level | 5 rd | 10 Re, 5 Cr, 2 Ex |

## Ship Equipment

Equipment is purchased with Stellar Credits using the `outfit` (`out`) command. Equipment enables economic operations but does not affect combat destruction---a ship is only destroyed when its combat attributes (PD, B, S, T, M, SR) are reduced to zero.

| Equipment | Cost | Purpose |
|-----------|------|---------|
| LRS (Long Range Scanner) | 50 CR | Detect resources, enable surveys |
| TB (Transporter Beam) | 75 CR | Extract resources remotely |
| DRONES (Mining/Salvage Drones) | 100 CR | Extract hazardous resources, salvage wrecks |

## Salvage Mechanics

### Discovery Phase

When scanning with `salvage scan`, your knowledge level at the system modifies discovery chance:

| Knowledge Level | Discovery Modifier |
|-----------------|-------------------|
| Unknown | 50% of base chance |
| Charted | 75% of base chance |
| Surveyed | 100% of base chance |
| Intimate | 125% of base chance |

Discovered salvage sites are remembered---no need to re-scan.

### Hazard Phase

Each salvage operation has a hazard chance (varies by site, typically 5-25%). Knowledge level modifies hazard:

| Knowledge Level | Hazard Modifier |
|-----------------|-----------------|
| Unknown | +20% hazard chance |
| Charted | +10% hazard chance |
| Surveyed | +0% hazard chance |
| Intimate | -10% hazard chance |

**Hazard Types:**
- **Unstable Reactor**: 2-4 PD damage from radiation
- **Booby Trap**: 1-3 PD damage from defensive measures
- **Structural Collapse**: 1-2 PD damage from debris impact
- **Hostile Salvager**: Variable damage from faction defense

**If PD reaches 0, the ship is destroyed.**

### Yield Phase

Successful salvage produces resources based on site type:

| Site Type | Typical Yields |
|-----------|---------------|
| Military Wreck | Missiles, rare electronics, exotic materials |
| Commercial Wreck | Common resources, credits, equipment |
| Ancient Derelict | Exotic materials, unknown artifacts |
| Debris Field | Ferrous, basic materials |

Sites become depleted after multiple salvage operations.

### Notable Salvage Sites

- **The Graveyard (SYDRA)**: Dense wreck field from ancient battles. High yields but dangerous.
- **The Scrapyard (SYDRA)**: Battle debris with powered wreckage---some still have weapons.
- **Remnant Hulks (VARYN)**: Ancient machine civilization remnants. High exotic yields.

## Hex Events

Dynamic events affect specific hexes, modifying gameplay:

| Event Type | Effect |
|-----------|--------|
| NAVIGATION_HAZARD | +N movement cost through hex |
| COMBAT_INTERFERENCE | -N beam damage in hex |
| SALVAGE_OPPORTUNITY | +25% salvage yields |
| EXTRACTION_BONUS | +N extraction yield |

Use `hex <location>` to view active events at a hex. Events spawn and expire based on turn count.

## Facilities

Facilities at star systems provide bonuses to the controlling player. Facilities are captured by occupying the system with no enemy ships for 2 consecutive turns.

![Facility Display](img/facility_display.png)

*Screenshot: Console showing `survey ZAREK` command listing facilities at the star system --- Shipyard, Trade Hub, etc. --- with their effects.*

| Facility | Effect |
|----------|--------|
| SHIPYARD | Build new ships |
| REPAIR_DOCK | Repair damaged ships |
| REFINERY | Fabrication bonuses |
| TRADE_HUB | +5 CR/turn income |
| FORTRESS | Combat defense bonus |

---

*See also: [The Milieu Codex](MilieuCodex) for detailed star system information*

---

[<- Combat](Combat) | [Milieu Codex ->](MilieuCodex)
