# Rider — Live Tracking

## Screen Purpose

Active ride tracking: driver location on map, ETA, driver info, trip progress, access to safety features.

## User Flow

```
Driver Assigned → Live Tracking → Trip Complete → Rating
                → Safety (overlay/sheet)
                → Share Trip
```

**Entry:** Driver accepts  
**Exit:** Rating & Feedback  
**Persistent:** Safety access throughout ride

## Recommended Mobbin Search Keywords

### Primary (`search_screens`, ios, deep)
- `Uber live ride tracking map driver location ETA`
- `ride in progress tracking screen with driver info card`
- `Careem trip tracking live map screen`

### Secondary (`search_flows`, ios)
- `passenger active ride tracking from pickup to dropoff flow`

## Similar Apps / Design References

| App | Why Study |
|-----|-----------|
| Uber | Live tracking standard |
| Careem | Regional tracking UX |
| Bolt | Clean in-ride map |
| Lyft | Driver card design |
| Google Maps | Live location sharing |

## UI Patterns to Study

- Map with moving driver marker
- Bottom sheet: driver photo, name, vehicle, plate
- ETA countdown
- Call driver button
- Trip timeline (pickup → dropoff)

## UX Patterns to Follow

- Smooth driver marker animation
- ETA updates in real-time
- Call driver via masked number
- Safety button always visible (floating)
- Share trip link one tap

## Components to Consider

- `LiveTrackingMap`
- `DriverInfoSheet`
- `EtaBanner`
- `CallDriverButton`
- `TripTimeline`
- `SafetyFloatingButton`

## Design Improvements for Zimio

- Vehicle plate prominent (Pakistan format)
- Safety FAB always accessible — never hidden in menu
- Fare locked display during ride
- Offline: last known driver position + banner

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
