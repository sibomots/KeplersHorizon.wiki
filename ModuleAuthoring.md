# Module Authoring

Complete guide to creating custom universes for Kepler's Horizon.

## Overview

A **Module** is a complete universe definition for Kepler's Horizon. Each module contains:
- Map topology (star systems, hexes, warplines)
- Milieu content (planets, species, populations, resources, etc.)

The game engine is module-agnostic. Players select a module when creating a game.

---

## Module Creation Flow

```mermaid
sequenceDiagram
    participant Author as Module Author
    participant DB as Database
    participant Game as Game Engine

    Note over Author: Step 1: Register Module
    Author->>DB: INSERT INTO modules (name, description)
    DB-->>Author: module_id = N
    
    Note over Author: Step 2: Create Map Topology
    Author->>DB: LOAD star_systems.csv
    Author->>DB: LOAD hexes.csv
    Author->>DB: LOAD warplines.csv
    Author->>DB: LOAD warpline_hexes.csv
    
    Note over Author: Step 3: Create Milieu Content
    Author->>DB: LOAD planets.csv
    Author->>DB: LOAD species.csv
    Author->>DB: LOAD populations.csv
    Author->>DB: LOAD resources.csv
    Author->>DB: LOAD codex_rumors.csv
    
    Note over Author: Step 4: Test
    Author->>Game: Create game with module_id=N
    Game->>DB: SELECT * FROM star_systems WHERE module_id=N
    Game-->>Author: Game ready
```

---

## Directory Structure

```
site/db/modules/<module_name>/
├── LoadModule.sql          # Main loader script
├── star_systems.csv        # Map topology (required)
├── hexes.csv               # Hex coordinates (required)
├── warplines.csv           # Warpline connections (required)
├── warpline_hexes.csv      # Warpline path hexes (required)
├── planets.csv             # Planetary bodies
├── moons.csv               # Moon data
├── stars.csv               # Stellar data
├── species.csv             # Species definitions
├── populations.csv         # Population centers
├── resources.csv           # Extractable resources
├── facilities.csv          # Facilities and stations
├── anomalies.csv           # System anomalies
├── salvageables.csv        # Salvage sites
├── salvageable_drops.csv   # Salvage loot tables
└── codex_rumors.csv       # Knowledge/rumors
```

---

## Step 1: Register the Module

```mermaid
sequenceDiagram
    participant Author as Module Author
    participant DB as Database

    Author->>DB: INSERT INTO modules (name, description)
    Note right of DB: Values ('My Universe', 'Description...')
    DB-->>Author: Query OK, 1 row affected
    
    Author->>DB: SELECT LAST_INSERT_ID()
    DB-->>Author: module_id = 2
    
    Note over Author: Use module_id=2 in all CSV files
```

### SQL Example

```sql
INSERT INTO modules (name, description) 
VALUES ('My Universe', 'Description of your universe');
-- Note the assigned module_id for your CSV files

SELECT LAST_INSERT_ID();
-- Returns your module_id
```

---

## Step 2: Create Map Topology

You can reuse the existing Kepler's Horizon map topology or create your own.

### Option A: Reuse KH Topology

```mermaid
sequenceDiagram
    participant Author as Module Author
    participant FS as File System

    Author->>FS: Copy modules/kh/star_systems.csv
    Author->>FS: Copy modules/kh/hexes.csv
    Author->>FS: Copy modules/kh/warplines.csv
    Author->>FS: Copy modules/kh/warpline_hexes.csv
    
    Note over Author: Edit first column (module_id) to your assigned ID
    Author->>FS: sed -i 's/^1,/2,/g' *.csv
```

### Option B: Create New Topology

| File | Purpose | Key Columns |
|------|---------|-------------|
| `hexes.csv` | Define hex grid | module_id, hex_id, q, r |
| `star_systems.csv` | Name hexes as stars | module_id, hex_id, name, is_base, base_owner |
| `warplines.csv` | Connect star hexes | module_id, warpline_id, from_hex, to_hex |
| `warpline_hexes.csv` | Intermediate hexes | module_id, warpline_id, hex_id, sequence |

---

## Step 3: Create Milieu Content

```mermaid
sequenceDiagram
    participant Author as Module Author
    participant DB as Database

    Note over Author: Planets and Celestial Bodies
    Author->>DB: LOAD planets.csv INTO planets
    Author->>DB: LOAD moons.csv INTO moons
    Author->>DB: LOAD stars.csv INTO stars
    
    Note over Author: Life and Populations
    Author->>DB: LOAD species.csv INTO species
    Author->>DB: LOAD populations.csv INTO populations
    
    Note over Author: Resources and Economy
    Author->>DB: LOAD resources.csv INTO system_resources
    Author->>DB: LOAD facilities.csv INTO system_facilities
    Author->>DB: LOAD salvageables.csv INTO salvageables
    
    Note over Author: Knowledge System
    Author->>DB: LOAD codex_rumors.csv INTO system_codex_rumors
```

Each CSV file uses `SET module_id=@module` in the loader to associate with your module.

See `modules/template/` for minimal examples of each file format.

---

## CSV Column Reference

### star_systems.csv

| Column | Type | Description |
|--------|------|-------------|
| module_id | INT | Your module ID |
| hex_id | VARCHAR(8) | Hex coordinate (e.g., "0101") |
| name | VARCHAR(64) | System name (e.g., "ARVEN") |
| is_base | BOOLEAN | 1 if this is a home base star |
| base_owner | CHAR(1) | 'A' or 'B' for base ownership |
| base_side | VARCHAR(8) | 'ALPHA' or 'BETA' for faction |
| territory_name | VARCHAR(64) | Territory name |

### planets.csv

| Column | Type | Description |
|--------|------|-------------|
| id | INT | Unique planet ID |
| system_name | VARCHAR(64) | Parent star system |
| star_id | INT | Parent star ID |
| orbital_position | INT | Orbital order (1-12) |
| designation | VARCHAR(16) | Official designation |
| common_name | VARCHAR(64) | Common name |
| planet_type | ENUM | Rocky, Gas Giant, Ice, etc. |
| atmosphere | ENUM | None, Thin, Standard, Dense, Toxic |
| hydrosphere | ENUM | None, Trace, Moderate, Abundant |
| biosphere | ENUM | None, Microbial, Flora, Fauna |
| habitability | INT | 1-10 rating |
| notes | TEXT | Additional notes |

---

## Step 4: Testing

```mermaid
sequenceDiagram
    participant Author as Module Author
    participant CLI as MySQL CLI
    participant DB as Database

    Note over Author: Load Schema
    Author->>CLI: mysql -u user -p khdb < 0-schema.sql
    CLI->>DB: CREATE TABLE IF NOT EXISTS ...
    
    Note over Author: Load Module
    Author->>CLI: mysql --local-infile=1 -u user -p khdb < LoadModule.sql
    CLI->>DB: LOAD DATA LOCAL INFILE ...
    
    Note over Author: Verify
    Author->>CLI: SELECT * FROM modules
    CLI-->>Author: | 2 | My Universe | ... |
    
    Author->>CLI: SELECT COUNT(*) FROM star_systems WHERE module_id=2
    CLI-->>Author: 28
    
    Note over Author: Play Test
    Author->>CLI: Create game with module_id=2
```

### Verification Commands

```sql
-- Check module registration
SELECT * FROM modules;

-- Count star systems
SELECT COUNT(*) FROM star_systems WHERE module_id=YOUR_ID;

-- Verify base stars (must have exactly 2)
SELECT name, base_owner FROM star_systems 
WHERE module_id=YOUR_ID AND is_base=1;

-- Check warpline connectivity
SELECT COUNT(*) FROM warplines WHERE module_id=YOUR_ID;
```

---

## Constraints

| Constraint | Description |
|------------|-------------|
| Connected Graph | Map topology must form a connected graph |
| Two Base Stars | Exactly 2 base-star systems (one A, one B) |
| Unique Names | System names must be unique within a module |
| Foreign Keys | All foreign keys must reference valid IDs |

---

## LoadModule.sql Template

```sql
-- Set module ID variable
SET @module = (SELECT id FROM modules WHERE name = 'My Universe');

-- Map topology
LOAD DATA LOCAL INFILE 'modules/myuniverse/star_systems.csv'
INTO TABLE star_systems
FIELDS TERMINATED BY ',' ENCLOSED BY '"'
LINES TERMINATED BY '\n'
IGNORE 1 ROWS;

-- Milieu content
LOAD DATA LOCAL INFILE 'modules/myuniverse/planets.csv'
INTO TABLE planets
FIELDS TERMINATED BY ',' ENCLOSED BY '"'
LINES TERMINATED BY '\n'
IGNORE 1 ROWS;

-- ... additional tables
```

---

[<- Module: KH](Module-KeplersHorizon) | [Next Steps ->](Next-Steps)
