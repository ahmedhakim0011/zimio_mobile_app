# Driver — Ride Completion

## Screen Purpose

Confirm ride completion, show fare earned, commission breakdown, and prompt for any post-ride notes before returning to availability.

## User Flow

```
Live Ride → Complete Trip → Fare Summary → (Optional) Rate Rider → Availability
```

**Entry:** Driver taps Complete at dropoff  
**Exit:** Availability (go online for next ride)  
**Shows:** Gross fare, commission, net earning

## Recommended Mobbin Search Keywords

### Primary (`search_screens`, ios, deep)
- `Uber driver trip complete earnings summary screen`
- `ride completion fare breakdown commission screen`
- `driver end trip confirmation with payment summary`

### Secondary (`search_flows`, ios)
- `driver complete ride and view earnings flow`

## Similar Apps / Design References

| App | Why Study |
|-----|-----------|
| Uber Driver | Trip complete summary |
| Bolt Driver | Earnings breakdown |
| Careem Captain | Trip end flow |
| Stripe | Payment breakdown clarity |
| Revolut | Transaction receipt UI |

## UI Patterns to Study

- Success checkmark hero
- Fare breakdown table (gross → commission → net)
- Trip duration and distance recap
- Rate rider prompt (optional)
- "Go online" quick CTA

## UX Patterns to Follow

- Immediate positive feedback on completion
- Transparent commission display (Zimio differentiator)
- Rate rider skippable
- Auto-return to online option
- Receipt available in ride history

## Components to Consider

- `TripCompleteHero`
- `FareBreakdownTable`
- `TripRecapCard` (distance, time)
- `RateRiderPrompt` (stars)
- `GoOnlineButton`
- `ReceiptShareButton`

## Design Improvements for Zimio

- Highlight fair commission vs competitors
- "You earned Rs. X" large typography
- Link to Wallet for balance update
- No cash handling UI (digital wallet focus)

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
