# Rider — Booking Screen

## Screen Purpose

Primary home screen: set pickup and dropoff locations on map, see route preview, proceed to fare selection.

## User Flow

```
Registration/Home → Set Pickup → Set Dropoff → Confirm Route → Fare Range
```

**Entry:** App home / bottom tab  
**Exit:** Fare Range Screen  
**Core:** Map + location search + saved places

## Recommended Mobbin Search Keywords

### Primary (`search_screens`, ios, deep)
- `Uber ride booking home screen map pickup dropoff`
- `ride hailing set destination map with search bar`
- `Careem book a ride home screen map interface`

### Secondary (`search_flows`, ios)
- `ride hailing book a ride pickup dropoff selection flow`

## Similar Apps / Design References

| App | Why Study |
|-----|-----------|
| Uber | Booking home gold standard |
| Careem | Regional map UX |
| Bolt | Clean booking UI |
| Google Maps | Location search |
| Airbnb | Search bar patterns |

## UI Patterns to Study

- Map-first layout (60%+ viewport)
- Dual input: Pickup / Where to?
- Current location as default pickup
- Recent/saved places list
- Bottom CTA: "Choose fare"

## UX Patterns to Follow

- Auto-set pickup to GPS location
- Swap pickup/dropoff button
- Long-press map to set pin
- Address search with autocomplete
- Validate route before fare step

## Components to Consider

- `BookingMapView`
- `LocationSearchBar`
- `PickupDropoffFields`
- `SavedPlacesList`
- `RoutePreviewPolyline`
- `ContinueToFareButton`

## Design Improvements for Zimio

- "No haggling" trust badge on home
- Saved: Home, Work, frequent places
- Urdu address search support (Phase 2)
- Empty map state with location permission CTA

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
