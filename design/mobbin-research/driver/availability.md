# Driver — Availability

## Screen Purpose

Toggle driver online/offline status. Gate: only available when account is Approved. Primary home screen when driver is active.

## User Flow

```
(Approved) Home → Toggle Online → Receive Ride Requests
                → Toggle Offline → Idle state
(Not Approved) → Redirect to Account Status
```

**Entry:** App open after approval; bottom tab Home  
**Exit:** Ride Request modal when online  
**States:** Offline, Going Online, Online, In Ride

## Recommended Mobbin Search Keywords

### Primary (`search_screens`, ios, deep)
- `Uber driver go online offline toggle home screen`
- `ride hailing driver availability switch with map`
- `driver home screen online status toggle`

### Secondary (`search_flows`, ios)
- `driver go online and receive first ride request flow`

## Similar Apps / Design References

| App | Why Study |
|-----|-----------|
| Uber Driver | Online toggle standard |
| Careem Captain | Regional driver home |
| Bolt Driver | Clean online/offline UX |
| Lyft Driver | Heat map / demand zones |
| inDrive | Driver availability patterns |

## UI Patterns to Study

- Large online/offline toggle (dominant CTA)
- Map background with demand indicators
- Earnings today summary card
- Online timer duration
- Status bar (Online · Accepting rides)

## UX Patterns to Follow

- Swipe or tap to go online (prevent accidental)
- Block online if not approved — redirect with message
- Haptic feedback on status change
- Show today's earnings preview when offline
- Auto-offline after inactivity option

## Components to Consider

- `OnlineToggle` (large switch/button)
- `DriverMapView`
- `TodayEarningsCard`
- `OnlineStatusBar`
- `NotApprovedBanner`
- `DemandZoneOverlay` (Phase 2)

## Design Improvements for Zimio

- Green pulse animation when online
- "Fair fares only — no bargaining" reminder chip
- Minimum fare preference shortcut
- Clear offline reason if forced offline by system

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
