# OSRM-AIS: AIS-Derived Maritime Routing Specification
**Version:** 1.0.0
**Date:** 2026-03-30
**Author:** Capt. Anil Kumar Sharma, PowerPbox IT Solutions Pvt Ltd
**License:** Apache 2.0
**DOI (prior art):** 10.5281/zenodo.19335098

---

## Overview

OSRM-AIS is an open specification for constructing maritime routing graphs from accumulated AIS (Automatic Identification System) vessel position history. Unlike land routing (OSRM, Valhalla) which uses static road topology, OSRM-AIS derives routing lanes dynamically from actual vessel behaviour — where ships actually go, not where theory says they should.

---

## Problem Statement

Existing maritime routing tools use:
- Theoretical great-circle routes — ignore draft, chokepoints, real traffic
- Static shipping lane polygons — not derived from actual vessel tracks
- Weather routing overlays — meteorological only, not behavioural

None use accumulated AIS track history as the primary routing primitive.

---

## Core Concepts

### 1. Lane Graph Construction

**Input:** AIS position history table — minimum fields:
```
vessel_id, latitude, longitude, timestamp, vessel_type, speed, heading
```

**Method:**
1. Bin all positions into a spatial grid (recommended: H3 resolution 6 ~= 36km²)
2. Count position density per cell per vessel class
3. Build directed edges between adjacent high-density cells
4. Edge weight = observed average transit speed × traffic volume
5. Output: weighted directed graph of maritime waypoints

**Vessel classes (lane-segmented separately):**
- `TANKER` — crude, product, LNG, LPG
- `BULK` — bulk carriers, OBO
- `CONTAINER` — container ships, feeder vessels
- `GENERAL` — general cargo, RoRo
- `PASSENGER` — cruise, ferry

Each class produces a separate lane graph. A tanker routing query uses the TANKER graph.

---

### 2. Sparse-Coverage Inference

AIS coverage is not universal. War zones, high seas, and DARK vessels create gaps. Standard routing fails silently on missing data.

**OSRM-AIS sparse-coverage method:**

Given a vessel with last known position P₀ at time T₀ and destination port D:
1. Find all historical routes from the H3 cell containing P₀ to D, for the same vessel class
2. Weight candidate routes by: recency × traffic volume × seasonal match
3. Return the highest-weight route as the inferred current path
4. Confidence = `(historical_sample_count / total_routes_to_D)` — expose to caller

This is not dead-reckoning (heading × speed). It is Bayesian inference from historical lane distributions.

---

### 3. Chokepoint Passage Model

Chokepoints are named geographic constraints with measured transit statistics:

```json
{
  "id": "HORMUZ",
  "name": "Strait of Hormuz",
  "bbox": { "lat_min": 22.0, "lat_max": 27.0, "lon_min": 55.0, "lon_max": 58.5 },
  "crossing_detection": "dual_method",
  "avg_transit_hours": { "TANKER": 4.2, "CONTAINER": 3.8, "BULK": 5.1 },
  "war_risk": true,
  "alternative": "CAPE_OF_GOOD_HOPE"
}
```

**Dual-method crossing detection (core algorithm):**

*Method A — Position History:*
```
SELECT vessel_id,
  bool_or(in_box)  AS has_inside,
  bool_or(NOT in_box) AS has_outside
FROM (
  SELECT vessel_id,
    (lat BETWEEN bbox.lat_min AND bbox.lat_max
     AND lon BETWEEN bbox.lon_min AND bbox.lon_max) AS in_box
  FROM vessel_positions
  WHERE timestamp >= NOW() - INTERVAL '{window}'
) sub
GROUP BY vessel_id
HAVING bool_or(in_box) AND bool_or(NOT in_box)
```

*Method B — Vessel Table Transition (sparse-safe):*
```
SELECT id AS vessel_id,
  CASE
    WHEN prev outside box AND last inside box THEN 'INBOUND'
    WHEN prev inside box AND last outside box THEN 'OUTBOUND'
  END AS direction
FROM vessels
WHERE last_known_timestamp >= NOW() - INTERVAL '{window}'
  AND prev_known_lat IS NOT NULL
  AND (prev/last combination crosses box boundary)
```

*Merge:* Union both result sets, deduplicate by vessel_id (Method A preferred when both detect same vessel).

**Routing integration:** Any route that passes through a chokepoint bbox inherits:
- Current crossing count (from live detection)
- Average transit time for vessel class
- War-risk flag
- Alternative route if `war_risk = true AND risk_threshold exceeded`

---

### 4. ETA from Lane Distribution

Standard ETA: `distance / speed`
OSRM-AIS ETA: `P(transit_time | vessel_class, lane_segment, congestion_signal)`

```
eta_hours = lane_segment.avg_transit_hours[vessel_class]
          × congestion_multiplier(current_congestion_signal)
          ± std_dev(lane_segment.transit_hours[vessel_class])
```

Congestion multiplier:
```
LOW    = 1.0
MEDIUM = 1.15
HIGH   = 1.35
CRITICAL = 1.6
```

Output: `{ eta_hours: 18.4, confidence: 0.72, p10: 15.2, p90: 22.1 }`

---

### 5. Tanker Dark-Watch Integration

When routing a tanker and the vessel has DARK status (AIS gap > configured threshold):

1. Use last known position as P₀
2. Apply sparse-coverage inference (§2) to estimate current position
3. Flag route output: `{ dark_vessel: true, last_seen: "2026-03-01T12:00Z", inferred_position: {...}, confidence: 0.45 }`
4. Risk score the inferred route: gap_duration × last_zone_risk × flag_state_risk

Risk factors:
- `gap_days`: 31–60 = 1.2×, 61–89 = 1.5×, 90+ = 2.0×
- `last_zone`: Persian Gulf / Hormuz / Malacca = 1.3×
- `flag_state`: sanctioned regimes (IR/SY/KP/RU/VE/MM) = 1.4×

---

## Data Schema

### Required Tables

```sql
-- Vessel position history (TimescaleDB hypertable recommended)
CREATE TABLE vessel_positions (
  vessel_id    TEXT        NOT NULL,
  latitude     FLOAT8      NOT NULL,
  longitude    FLOAT8      NOT NULL,
  timestamp    TIMESTAMPTZ NOT NULL,
  speed        FLOAT4,
  heading      INT2,
  vessel_type  TEXT
);

-- Vessel master (last + prev known position)
CREATE TABLE vessels (
  id                    TEXT PRIMARY KEY,
  name                  TEXT,
  imo                   TEXT,
  flag                  TEXT,
  type                  TEXT,
  last_known_lat        FLOAT8,
  last_known_lon        FLOAT8,
  last_known_timestamp  TIMESTAMPTZ,
  prev_known_lat        FLOAT8,
  prev_known_lon        FLOAT8,
  prev_known_timestamp  TIMESTAMPTZ,
  vessel_status         TEXT  -- LIVE/COASTAL/TRANSIT/DARK/GHOST
);
```

### Derived Tables (built by OSRM-AIS)

```sql
-- Maritime lane graph
CREATE TABLE lane_graph_edges (
  from_h3     TEXT,
  to_h3       TEXT,
  vessel_class TEXT,
  avg_speed   FLOAT4,
  traffic_volume INT,
  updated_at  TIMESTAMPTZ
);

-- Chokepoint crossing log
CREATE TABLE chokepoint_crossings (
  vessel_id     TEXT,
  chokepoint_id TEXT,
  direction     TEXT,  -- INBOUND / OUTBOUND / TRANSIT_THROUGH
  crossing_time TIMESTAMPTZ,
  detection_method TEXT  -- METHOD_A / METHOD_B
);
```

---

## API Contract

Implementations MUST expose:

```
GET /route?from={lat,lon}&to={port_unlocode}&vessel_class={class}&vessel_id={id}
→ { waypoints, eta, chokepoints, dark_vessel_flag, confidence }

GET /crossings/{chokepoint_id}?hours={n}
→ { total, inbound, outbound, transit_through, tankers_inbound, tankers_outbound }

GET /lane_density?bbox={lat_min,lat_max,lon_min,lon_max}&vessel_class={class}
→ { cells: [{ h3, density, avg_speed }] }
```

---

## Reference Implementation

A reference implementation exists at:
- Backend: `apps/ankr-maritime/backend/src/routes/query-registry.ts`
- Chokepoint: `hormuz-crossings` endpoint (dual-method, live, 57,998 vessels)
- AIS data: TimescaleDB hypertable, 19.5M positions, 140,000+ positions/hour ingestion

---

## License

```
Copyright 2026 PowerPbox IT Solutions Pvt Ltd

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
```

**Patent Grant:** In accordance with the Apache License 2.0, any contributor grants a perpetual, worldwide, non-exclusive, no-charge, royalty-free, irrevocable patent license to make, use, sell, and distribute this specification and implementations thereof.

---

## Citation

If you use this specification, please cite:

```
Sharma, A.K. (2026). IP Disclosure — ANKR AIS Maritime Intelligence Layer.
Zenodo. https://doi.org/10.5281/zenodo.19335098
```
