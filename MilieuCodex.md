# The Milieu Codex of Stars

The Milieu Codex is the compendium of known space in Kepler's Horizon, containing detailed information about each star system in the game.

![Milieu Codex Star Map](img/codex_star_map.png)

*Diagram: Full star map showing all systems, warpline connections, and territory boundaries for Western Alliance, Eastern Powers, and Contested Reach.*

## Knowledge Levels

Each system has a knowledge level indicating how much is known. **Knowledge directly impacts gameplay outcomes at that system—not just what you see, but what you can achieve.**

| Symbol | Level | Description |
|--------|-------|-------------|
| ⬛ | Unknown | Name only |
| ⬜ | Rumored | Basic characteristics |
| 📖 | Charted | Direct observation |
| 🔍 | Surveyed | Detailed analysis |
| 💎 | Intimate | Complete secrets |

### Intel/Action Integration

Your faction's knowledge level at a system directly modifies gameplay outcomes:

#### Extraction Yield Modifiers
| Level | Yield | Explanation |
|-------|-------|-------------|
| Unknown | 25% | Prospectors operate blind, missing most deposits |
| Charted | 50% | Basic geological data improves targeting |
| Surveyed | 100% | Precision extraction with detailed surveys |
| Intimate | 100% | Deep knowledge confers no additional yield bonus |

#### Salvage Discovery Modifiers
| Level | Discovery Chance | Explanation |
|-------|------------------|-------------|
| Unknown | 50% of base | Wreck locations unknown, searching blind |
| Charted | 75% of base | General debris fields mapped |
| Surveyed | 100% of base | Precise wreck catalogs available |
| Intimate | 125% of base | Insider knowledge of concealed salvage |

#### Salvage Hazard Modifiers
| Level | Hazard Modifier | Explanation |
|-------|-----------------|-------------|
| Unknown | +20% | Operating blind in debris fields |
| Charted | +10% | Partial hazard mapping |
| Surveyed | +0% | Standard risk assessment |
| Intimate | -10% | Know which wrecks are dangerous |

### Gaining Knowledge

Use the `survey` command to upgrade knowledge levels:
```
survey scan               # List systems available for survey (alias: sv scan)
survey <ship> <system>    # Begin survey operation (alias: sv)
survey <system>           # View detailed system info (alias: sv)
```

Surveys require:
- Ship with Long Range Scanner (LRS)
- Ship must remain in target system for survey duration
- Each level upgrade requires a separate survey operation
- Knowledge is faction-wide—all your ships benefit immediately

## Territories

### Western Alliance
Home territory of the Terran alliance.

![Western Alliance Territory](img/western_alliance.png)

*Map excerpt: Western Alliance space showing ARVEN (capital), BELIX, and CAYRU with connecting warplines.*

| System | Hex | Star | Key Features |
|--------|-----|------|--------------|
| **ARVEN** | 0307 | G2V Yellow | Capital. Garden world Verdance. The Anvil shipyards. |
| **BELIX** | 0606 | Binary K1V+M4V | Ancient system. Haven cultural center. Whisper Gate anomaly. |
| **CAYRU** | 0804 | F8V Yellow-White | Young star. The Shatter belt rich in metals. |

### Eastern Powers
Territory of the Zarekites and their allies.

![Eastern Powers Territory](img/eastern_powers.png)

*Map excerpt: Eastern Powers space showing ZAREK (capital), ASTREX, and BRION with connecting warplines.*

| System | Hex | Star | Key Features |
|--------|-----|------|--------------|
| **ZAREK** | 2125 | A3V White | Zarekite homeworld. Servitor automated shipworks. The First Library. |
| **ASTREX** | 2223 | G5V Yellow | Hanging Gardens. Commerce neutral trade zone. Ishtar Gate anomaly. |
| **BRION** | 2622 | K5V Orange | Ancient depleted star. Dagan's Rest breadbasket. |

### Contested Reach
Disputed systems between the powers.

![Contested Reach](img/contested_reach.png)

*Map excerpt: The Contested Reach showing disputed systems KORAL, QUELL, SYDRA, VARYN, WEXAR, XYLEN, and TAVON.*

| System | Hex | Star | Features |
|--------|-----|------|----------|
| **KORAL** | 1310 | G8V | The Axis. 4 warplines. Axis Marker beacon. |
| **QUELL** | 1616 | M2V Red | Lithoid xenoforms. Keplerite exotic crystals. |
| **SYDRA** | 1719 | K2V Orange | War-torn. The Scrapyard battle debris. |
| **VARYN** | 1922 | G1V Yellow | The Remnant machine civilization. |
| **WEXAR** | 2020 | F7V | Kethrani aquatic traders. Water worlds. |
| **XYLEN** | 2118 | F5V | Nexus free port. Mercenary strongholds. |
| **TAVON** | 1817 | M1V Red | Vesh hive mind. The Song anomaly. |

## Xenoform Species

![Xenoform Species](img/xenoform_species.png)

*Illustration: Lineup of the major xenoform species — Terran Humans, Zarekites, Lithoids, Kethrani, Vesh, and Remnant machines.*

| Species | Homeworld | Traits |
|---------|-----------|--------|
| Terran Human | Multiple | Adaptable, ambitious |
| Zarekite | ZAREK | Light-adapted, hierarchical |
| Lithoid | QUELL | Silicon-based, miners |
| Kethrani | WEXAR | Aquatic, traders |
| Vesh | TAVON | Hive mind, builders |
| The Remnant | VARYN | AI collective, ancient |
| Wanderers | Fleet-born | Traders, shiphandlers |

## Resources by System

Resources are found in planets, moons, and asteroid belts:

### Rich Deposits
- **FERROUS**: The Anvil (ARVEN), The Shatter (CAYRU), Servitor (ZAREK)
- **RARE_EARTH**: Jewel (BELIX), The Shatter (CAYRU)
- **VOLATILE**: Shepherd (ARVEN), Cloud Marshal (BELIX)
- **ORGANIC**: Verdance (ARVEN), Hanging Gardens (ASTREX)
- **EXOTIC**: Keplerite (QUELL), Gilded Throne ruins (ZAREK)

## Anomalies

Some systems contain unexplained phenomena:

![Anomaly Examples](img/anomaly_examples.png)

*Illustration: Visual representations of key anomalies — the Whisper Gate, Ishtar Gate ring, and The Song of TAVON.*

| Anomaly | System | Effect |
|---------|--------|--------|
| Whisper Gate | BELIX | Ancient structure, non-functional but energy readings persist |
| Core Fragment | CAYRU | Exotic matter in The Shatter |
| First Library | ZAREK | Elder Race data storage, impossible knowledge |
| Ishtar Gate | ASTREX | Metal ring, 20m across, mentioned in ancient texts |
| Axis Marker | KORAL | Navigation beacon, improves warpline efficiency |
| Keplerite Vein | QUELL | Warp-enhancing crystals |
| The Graveyard | SYDRA | Powered wreckage, some with weapons |
| The Song | TAVON | Vesh subsonic vibrations penetrate vacuum |

---

*For complete system details, see the full Milieu Codex documentation in `site/db/systems/CODEX.md`*

---

[<- Economy](Economy) | [Module: Kepler's Horizon ->](Module-KeplersHorizon)
