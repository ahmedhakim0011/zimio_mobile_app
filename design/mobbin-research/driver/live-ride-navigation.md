# Driver — Live Ride / Navigation

## Screen Purpose

Active ride screen with turn-by-turn navigation, rider info, trip progress, and actions (call rider, arrived, start trip, complete).

## User Flow

```
Accept Request → Navigate to Pickup → Arrived → Start Trip → Navigate to Dropoff → Complete
```

**Entry:** Ride accepted  
**Exit:** Ride Completion  
**States:** En route to pickup, Waiting, In trip, Approaching dropoff

## Recommended Mobbin Search Keywords

### Primary (`search_screens`, ios, deep)
- `Uber driver navigation active trip screen with map and rider info`
- `driver turn by turn navigation ride in progress`
- `ride hailing driver en route pickup dropoff map screen`

### Secondary (`search_flows`, ios)
- `driver active ride navigation from pickup to dropoff flow`

## Similar Apps / Design References

| App | Why Study |
|-----|-----------|
| Uber Driver | Navigation + ride controls |
| Google Maps | Turn-by-turn UI |
| Waze | Navigation overlays |
| Careem Captain | Regional navigation |
| Bolt Driver | Simplified in-ride UI |

## UI Patterns to Study

- Full-screen map with navigation banner
- Bottom sheet: rider name, call button, trip phase
- Phase buttons: Arrived → Start Trip → Complete
- ETA and distance remaining
- External maps fallback (Google Maps)

## UX Patterns to Follow

- One primary action per phase (progressive CTAs)
- Call rider one tap (masked number)
- Auto-advance phases with driver confirmation
- Keep navigation visible at all times
- Cancel only with reason (edge case)

## Components to Consider

- `NavigationMapView`
- `TripPhaseBottomSheet`
- `RiderInfoCard` (name, rating, call)
- `PhaseActionButton` (Arrived/Start/Complete)
- `EtaDistanceBar`
- `ExternalNavButton`

## Design Improvements for Zimio

- Minimal bottom sheet — maximize map for navigation
- PKR fare reminder in sheet header
- Urdu address support in destination label
- Offline map tile caching for Pakistan cities
- Safety: share trip link for driver (Phase 2)

## Mobbin Findings

> _Run Mobbin MCP searches above before designing. Document references here._

### References Analyzed
- _Pending research_

### Patterns to Adopt
- _Pending research_

### Patterns to Avoid
- _Pending research_

### Zimio Improvements
- _Pending research_
