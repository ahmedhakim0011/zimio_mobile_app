# Admin — Rider Management

## Screen Purpose

View and manage rider accounts: search, view ride history, suspend abusive accounts, handle support escalations.

## User Flow

```
Admin Login → Rider Management → Rider Detail → Ride History / Suspend
```

**Entry:** Sidebar navigation  
**Exit:** Rider detail, linked ride records  
**Actions:** View, suspend, contact

## Recommended Mobbin Search Keywords

### Primary (`search_screens`, web, deep)
- `admin dashboard customer user list management table`
- `Stripe dashboard users search filter table`
- `admin panel passenger rider management screen`

### Secondary (`search_sections`, web)
- `admin user management section with search and detail panel`

## Similar Apps / Design References

| App | Why Study |
|-----|-----------|
| Stripe Dashboard | Customer management |
| Uber Admin | Rider management |
| Linear | Fast list + detail |
| Notion | Database views |
| Intercom | User profile admin |

## UI Patterns to Study

- Rider table: name, phone, rides count, status
- Detail panel: profile + recent rides
- Suspend/ban with reason
- Ride count and rating given avg
- Search by phone (primary identifier)

## UX Patterns to Follow

- Phone search as primary lookup
- Show flagged reports count on row
- Suspend confirms with reason
- Link to ride management for disputes
- GDPR-style data export (Phase 2)

## Components to Consider

- `RiderDataTable`
- `RiderDetailPanel`
- `RecentRidesList`
- `SuspendAccountModal`
- `PhoneSearchInput`
- `ReportFlagBadge`

## Design Improvements for Zimio

- Highlight riders with multiple driver reports
- Quick view of fare dispute history
- Join date and last ride date columns
- Bulk export for analytics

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
