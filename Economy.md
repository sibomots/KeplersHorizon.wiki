# Economy System

Kepler's Horizon includes an economic layer that adds resource management, trade, and manufacturing to the tactical combat gameplay.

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
extract <ship> <resource> # Requires TB or DR
```
Extract resources from the current star system. Ships need proper equipment:
- **LRS** (Long Range Scanner): Required to scan for resources
- **TB** (Transporter Beam): Extracts from standard locations
- **DR** (Drones): Extracts from hazardous locations

### Market
```
market             # Current prices with trends
market <resource>  # Price history
```
View the commodity market. Prices fluctuate each round based on:
- Player buy/sell activity (supply and demand)
- Random market forces
- Trends: ▲ rising, ─ stable, ▼ falling

### Trade
```
trade list                                      # Base prices
trade buy <resource> <quantity>                 # Buy at market price
trade sell <resource> <quantity>                # Sell at 75% of market
trade transfer <from_ship> <to_ship> <res> <qty> # Move cargo
```
Buy and sell resources. Selling is at 75% of market price (the spread).

### Fabricate
```
fabricate list              # Show recipes
fabricate <recipe> [qty]    # Manufacture items
```
Convert raw materials into components.

## Resources

| Resource | Abbrev | Uses | Notable Sources |
|----------|--------|------|-----------------|
| FERROUS | Fe | Hull construction | The Anvil, The Shatter |
| RARE_EARTH | Re | Electronics, screens | Jewel (BELIX), The Shatter |
| RADIOACTIVE | Rd | Power, weapons | Limited deposits |
| CRYSTALLINE | Cr | Beams, warp drives | Glassine (XYLEN) |
| VOLATILE | Vo | Fuel, missiles | Shepherd (ARVEN) |
| WATER | H2O | Life support | Verdance, Hanging Gardens |
| ORGANIC | Or | Food, medicine | Verdance, Dagan's Rest |
| EXOTIC | Ex | Special technology | Keplerite (QUELL) |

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

Combat-focused ships need weapons and shields. Economy-focused ships need extraction equipment:

| Equipment | Cost | Purpose |
|-----------|------|---------|
| LRS (Long Range Scanner) | 3 CR | Detect resources in system |
| TB (Transporter Beam) | 5 CR | Extract resources remotely |
| DR (Drones) | 4 CR | Extract from hazardous locations, salvage wrecks |

### Salvage
```
salvage <ship>    # At wreck sites like UMMA (The Graveyard)
```
Requires DR (Drones). 90% chance to recover 2-5 units of random resources; 10% chance of hazard encounter causing hull damage.

## Facilities

Facilities at star systems provide bonuses to the controlling player. Facilities are captured by occupying the system with no enemy ships for 2 consecutive turns.

| Facility | Effect |
|----------|--------|
| SHIPYARD | Build new ships |
| REPAIR_DOCK | Repair damaged ships |
| REFINERY | Fabrication bonuses |
| TRADE_HUB | +5 CR/turn income |
| FORTRESS | Combat defense bonus |

**Note:** LRS, TB, and DR do not affect ship destruction. A ship is only destroyed when its combat attributes (PD, B, S, T, M, SR) are reduced to zero.

---

*See also: [The Grimoire](The-Grimoire) for detailed star system information*
