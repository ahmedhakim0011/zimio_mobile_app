# Driver — Earnings Dashboard

## Screen Purpose

Overview of driver earnings: today, this week, this month with charts, trip counts, and trends.

## User Flow

```
Earnings Tab → Dashboard → Drill into period → Trip list / Wallet
```

**Entry:** Bottom tab or post-ride CTA  
**Exit:** Wallet, individual trip detail  
**Data:** Daily/weekly/monthly aggregates

## Recommended Mobbin Search Keywords

### Primary (`search_screens`, ios, deep)
- `Uber driver earnings dashboard weekly summary chart`
- `gig economy earnings overview screen with graph`
- `driver income dashboard today week month tabs`

### Secondary (`search_screens`, ios, deep)
- `Revolut analytics spending chart mobile dashboard`

## Similar Apps / Design References

| App | Why Study |
|-----|-----------|
| Uber Driver | Earnings dashboard |
| Bolt Driver | Income overview |
| Stripe Dashboard | Clean financial data |
| Revolut | Chart and period tabs |
| Airbnb Host | Earnings insights |

## UI Patterns to Study

- Period selector tabs (Today / Week / Month)
- Bar or line chart for earnings trend
- Hero number (total earned)
- Trip count and online hours stats
- Empty state for new drivers

## UX Patterns to Follow

- Default to "Today" on open
- Pull to refresh data
- Tap chart bar → trips that day
- Compare to previous period (Phase 2)
- Clear date range labels

## Components to Consider

- `EarningsHero` (large PKR amount)
- `PeriodTabBar`
- `EarningsChart` (bar/line)
- `StatRow` (trips, hours, avg fare)
- `TripListPreview`
- `EmptyEarningsState`

## Design Improvements for Zimio

- PKR formatting with thousands separator
- "Online hours" alongside earnings
- Commission saved vs industry avg (trust message)
- Quick withdraw CTA to Wallet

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
