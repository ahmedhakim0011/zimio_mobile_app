# Rider — Ride History

## Screen Purpose

List of past rides with date, route, fare, driver, and status. Tap for receipt/detail.

## User Flow

```
Activity Tab → Ride History → Trip Detail → Receipt / Re-book / Report
```

**Entry:** Bottom tab Activity  
**Exit:** Trip detail, re-book route  
**States:** Completed, Cancelled

## Recommended Mobbin Search Keywords

### Primary (`search_screens`, ios, deep)
- `Uber ride history trip list past rides screen`
- `ride hailing activity history list with fare and date`
- `Careem trip history screen`

### Secondary (`search_screens`, ios, deep)
- `Revolut transaction history list mobile`

## Similar Apps / Design References

| App | Why Study |
|-----|-----------|
| Uber | Ride history |
| Careem | Trip history |
| Bolt | Activity list |
| Revolut | Transaction list polish |
| Linear | Clean list density |

## UI Patterns to Study

- Grouped by date (Today, Yesterday, March)
- Row: route summary + fare + status
- Trip detail with map snapshot
- Re-book shortcut
- Empty state for new users

## UX Patterns to Follow

- Pull to refresh
- Infinite scroll pagination
- Tap row → full receipt
- Filter: All / Completed / Cancelled (Phase 2)
- Support link on disputed trips

## Components to Consider

- `RideHistoryList`
- `RideHistoryTile`
- `TripDetailSheet`
- `ReceiptView`
- `RebookButton`
- `EmptyRideHistoryState`

## Design Improvements for Zimio

- Show fare rider offered (Zimio transparency)
- Route mini-map thumbnail per trip
- "Book again" pre-fills same route
- Report issue on past trips (7-day window)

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
