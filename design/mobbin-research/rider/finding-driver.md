# Rider — Finding Driver

## Screen Purpose

Matching state after fare confirmed — searching for nearby drivers, showing progress, allow cancel.

## User Flow

```
Fare Confirmed → Finding Driver (animated) → Driver Found → Live Tracking
              → Cancel → Booking (with confirm)
              → No drivers → Retry / Adjust fare
```

**Entry:** Fare confirmed  
**Exit:** Live Tracking or back to Booking  
**Duration:** Variable; show patience UX after 30s+

## Recommended Mobbin Search Keywords

### Primary (`search_screens`, ios, deep)
- `Uber finding your driver loading screen with map`
- `ride hailing searching for driver animation screen`
- `Careem looking for captain loading state`

### Secondary (`search_flows`, ios)
- `ride hailing match driver waiting flow`

## Similar Apps / Design References

| App | Why Study |
|-----|-----------|
| Uber | Finding driver UX |
| Careem | Captain matching |
| Bolt | Search animation |
| Lyft | Driver matching |
| Deliveroo | Order matching patterns |

## UI Patterns to Study

- Pulsing radar animation on map
- "Finding drivers near you" copy
- Cancel button (secondary, not hidden)
- Fare reminder during wait
- Timeout → suggest higher fare

## UX Patterns to Follow

- Cancel requires confirmation
- Show offered fare during wait
- After timeout: "Try increasing fare" CTA
- Don't block UI — allow minimize (Phase 2)
- Push notification when driver assigned

## Components to Consider

- `DriverSearchAnimation`
- `MatchingMapView`
- `WaitingStatusCard`
- `CancelRideButton`
- `FareReminderChip`
- `NoDriversEmptyState`

## Design Improvements for Zimio

- "Drivers see Rs. X before they accept" reassurance
- Suggest moving slider up if no match (link to edit fare)
- Calm animation — not anxiety-inducing
- Estimated wait time when available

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
