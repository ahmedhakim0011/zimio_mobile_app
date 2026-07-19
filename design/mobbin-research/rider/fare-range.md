# Rider — Fare Range Screen

## Screen Purpose

**Core Zimio differentiator.** Show recommended fare range (e.g. Rs. 180–220), let rider pick exact fare via slider. No bargaining.

## User Flow

```
Booking → Fare Range (slider) → Confirm Fare → Finding Driver
```

**Entry:** Route confirmed  
**Exit:** Finding Driver  
**UX:** Range display + slider + confirm CTA

## Recommended Mobbin Search Keywords

### Primary (`search_screens`, ios, deep)
- `inDrive set fare price slider ride request`
- `ride hailing fare estimate slider price selection`
- `Uber upfront pricing fare estimate screen`

### Secondary (`search_screens`, ios, deep)
- `fintech amount slider payment selection with recommended value`
- `price range slider with min max labels mobile`

### Flow (`search_flows`, ios)
- `ride booking fare selection confirm request flow`

## Similar Apps / Design References

| App | Why Study |
|-----|-----------|
| inDrive | Fare offer slider (closest model) |
| Uber | Upfront pricing clarity |
| Careem | Fare display patterns |
| Revolut | Amount slider UX |
| Airbnb | Price range transparency |

## UI Patterns to Study

- Large recommended range label
- Slider with min/max PKR bounds
- "Recommended" tick at midpoint
- Trip summary card (pickup → dropoff)
- Confirm fare primary button

## UX Patterns to Follow

- Default slider to recommended midpoint
- Haptic feedback at recommended point
- Explain: "Drivers see your offer before accepting"
- Disable confirm if out of range
- Show ETA estimate alongside fare

## Components to Consider

- `FareRangeHero` (Rs. 180 – 220)
- `FareSlider` (stepped PKR)
- `RecommendedMarker`
- `TripSummaryCard`
- `ConfirmFareButton`
- `FareExplainerTooltip`

## Design Improvements for Zimio

- **Unique:** Dual-label range + chosen fare prominently shown
- Animate slider value in real-time
- "Fair for you and your driver" micro-copy
- No surge pricing confusion — range is the range
- Same component family as driver min fare preference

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
