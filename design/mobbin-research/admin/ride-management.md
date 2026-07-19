# Admin — Ride Management

## Screen Purpose

Monitor active and completed rides, handle disputes, cancellations, and safety incidents. Operational control center.

## User Flow

```
Admin Login → Ride Management → Filter (Active/Completed/Disputed) → Ride Detail → Resolve
```

**Entry:** Sidebar or alert notification  
**Exit:** Ride detail, driver/rider profile  
**Views:** Live map (Phase 2), list default for v1

## Recommended Mobbin Search Keywords

### Primary (`search_screens`, web, deep)
- `admin ride trip management dashboard monitoring list`
- `Uber fleet trip history admin dashboard`
- `admin order management table with status filters`

### Secondary (`search_flows`, web)
- `admin dispute resolution order management flow`

### Sections (`search_sections`, web)
- `admin dashboard analytics trips monitoring section`

## Similar Apps / Design References

| App | Why Study |
|-----|-----------|
| Uber Fleet | Trip monitoring |
| Stripe | Transaction/dispute view |
| Deliveroo Admin | Order management |
| Linear | Issue tracking |
| Airbnb Admin | Booking disputes |

## UI Patterns to Study

- Status tabs: Active | Completed | Cancelled | Disputed
- Ride row: ID, rider, driver, fare, status, time
- Detail: timeline of ride events
- Map snapshot of route
- Admin actions: refund, cancel, note

## UX Patterns to Follow

- Real-time refresh for active rides
- Disputed rides prioritized in queue
- Full event log (requested → completed)
- Link to both driver and rider profiles
- Internal notes not visible to users

## Components to Consider

- `RideStatusTabs`
- `RideDataTable`
- `RideDetailPanel`
- `RideEventTimeline`
- `RouteMapSnapshot`
- `DisputeResolutionForm`

## Design Improvements for Zimio

- Show rider-offered fare vs final fare
- Cancellation reason from both parties
- Safety report flag prominent on row
- PKR formatting throughout
- Export ride data for city analytics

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
