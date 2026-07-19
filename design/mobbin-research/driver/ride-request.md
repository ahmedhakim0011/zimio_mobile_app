# Driver — Ride Request

## Screen Purpose

Incoming ride request card showing pickup, dropoff, rider fare offer (within range), distance, and accept/decline actions. Time-limited decision.

## User Flow

```
Online → Incoming Request (countdown) → Accept → Live Ride
                                      → Decline → Wait for next
                                      → Timeout → Auto-decline
```

**Entry:** Push notification + full-screen/bottom sheet modal while online  
**Exit:** Live Ride Navigation (accept) or Availability (decline/timeout)  
**Timer:** 15–30 second accept window

## Recommended Mobbin Search Keywords

### Primary (`search_screens`, ios, deep)
- `Uber driver incoming ride request accept decline screen`
- `ride request popup with pickup dropoff fare and countdown timer`
- `Careem captain ride request acceptance screen`

### Secondary (`search_flows`, ios)
- `driver receive and accept ride request flow`

## Similar Apps / Design References

| App | Why Study |
|-----|-----------|
| Uber Driver | Gold standard request UI |
| Careem Captain | Regional request card |
| Bolt Driver | Clean accept/decline |
| inDrive | Fare-offer display |
| Lyft Driver | Request timer UX |

## UI Patterns to Study

- Full-screen takeover with countdown ring
- Pickup/dropoff with map snippet
- Fare amount prominently displayed (PKR)
- Accept (green) / Decline (ghost) button layout
- Distance and ETA to pickup

## UX Patterns to Follow

- Audible + haptic alert on new request
- Countdown visible and urgent but not stressful
- Show rider offered fare within range
- Decline doesn't penalize harshly (soft limit)
- Prevent accept while moving unsafe (optional)

## Components to Consider

- `RideRequestModal` (full-screen)
- `CountdownRing`
- `RoutePreviewMap`
- `FareDisplay` (PKR large)
- `AcceptDeclineButtons`
- `TripDetailsRow` (distance, time)

## Design Improvements for Zimio

- Show fare range context: "Rider offered Rs. 200 (range Rs. 180–220)"
- No haggling indicator — take it or leave it
- Rider rating preview
- Quick decline reasons (optional, Phase 2)
- Sound distinct from notification sound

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
