# Admin — Driver Management

## Screen Purpose

Web dashboard to view, search, filter, and manage all registered drivers. Status overview, actions (suspend, contact, view profile).

## User Flow

```
Admin Login → Dashboard → Driver Management → Driver Detail → Actions
```

**Entry:** Sidebar navigation  
**Exit:** Driver detail, document verification  
**Actions:** View, suspend, approve shortcut, export

## Recommended Mobbin Search Keywords

### Primary (`search_screens`, web, deep)
- `admin dashboard user management table with search and filters`
- `Stripe dashboard customer list management screen`
- `admin panel driver fleet management table`

### Secondary (`search_sections`, web)
- `admin dashboard sidebar navigation with data table section`
- `user management dashboard with status filters`

### Flow (`search_flows`, web)
- `admin user management view detail and actions flow`

## Similar Apps / Design References

| App | Why Study |
|-----|-----------|
| Stripe Dashboard | Clean admin tables |
| Uber Fleet (web) | Driver management |
| Linear | Fast admin UI |
| Notion | Structured lists |
| Airbnb Host Admin | User management |

## UI Patterns to Study

- Search + filter bar (status, city, date)
- Data table with sortable columns
- Status badges (Approved, Pending, Suspended)
- Row actions menu (⋯)
- Bulk actions toolbar

## UX Patterns to Follow

- Default sort: pending verification first
- Quick filters: Pending | Approved | Suspended
- Click row → driver detail slide-over
- Pagination or virtual scroll for scale
- Export CSV for reporting

## Components to Consider

- `AdminSidebar`
- `DataTable` with sorting
- `SearchFilterBar`
- `StatusBadge`
- `RowActionMenu`
- `DriverDetailPanel`

## Design Improvements for Zimio

- CNIC/plate search fields
- City filter (Karachi, Lahore, Islamabad)
- Quick link to pending documents count
- Audit log per driver action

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
