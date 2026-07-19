# Driver — Ride Preferences

## Screen Purpose

Set minimum fare threshold — driver won't receive ride requests below their chosen minimum within the platform's allowed range.

## User Flow

```
Availability → Settings/Ride Preferences → Set Minimum Fare → Save → Availability
```

**Entry:** Settings or shortcut from Availability  
**Exit:** Back to Availability  
**Constraint:** Min fare within platform-defined bounds

## Recommended Mobbin Search Keywords

### Primary (`search_screens`, ios, deep)
- `driver ride preferences minimum fare setting screen`
- `inDrive driver set minimum fare slider`
- `ride hailing driver fare preference settings`

### Secondary (`search_screens`, ios, deep)
- `slider input for price range selection with min max labels`

## Similar Apps / Design References

| App | Why Study |
|-----|-----------|
| inDrive | Minimum fare concept (closest competitor) |
| Uber Driver | Ride preferences/filters |
| Careem Captain | Captain preferences |
| Bolt Driver | Trip preferences |
| Airbnb Host | Pricing preference patterns |

## UI Patterns to Study

- Slider with PKR min/max labels
- Recommended range indicator
- Explanation of how min fare affects requests
- Save confirmation toast
- Current vs new value preview

## UX Patterns to Follow

- Show platform min/max bounds clearly
- Explain trade-off: higher min = fewer requests
- Default to platform recommended minimum
- Confirm if setting very high ("You may get fewer rides")
- Persist preference across sessions

## Components to Consider

- `FareSlider` (PKR stepped)
- `RangeLabel` (min/max bounds)
- `PreferenceExplanationCard`
- `SaveButton`
- `WarningDialog` (high minimum)

## Design Improvements for Zimio

- Align with Zimio zero-argument fare philosophy
- Show example: "Riders offering Rs. 200+ will see your requests"
- Link to earnings impact stats (Phase 2)
- Sync with rider fare range visually (same slider component family)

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
