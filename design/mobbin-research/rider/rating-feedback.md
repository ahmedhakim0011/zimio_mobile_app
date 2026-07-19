# Rider — Rating & Feedback

## Screen Purpose

Post-ride rating (1–5 stars) and optional feedback for driver. Closes the ride loop.

## User Flow

```
Trip Complete → Rating & Feedback → Submit → Ride History / Home
              → Skip → Home
```

**Entry:** Ride completed  
**Exit:** Home or Ride History  
**Optional:** Tip (Phase 2), category tags

## Recommended Mobbin Search Keywords

### Primary (`search_screens`, ios, deep)
- `Uber rate your driver star rating feedback screen`
- `ride completion rating stars and comment screen`
- `post trip driver rating mobile app`

### Secondary (`search_flows`, ios)
- `ride hailing complete trip rate driver flow`

## Similar Apps / Design References

| App | Why Study |
|-----|-----------|
| Uber | Rating flow |
| Airbnb | Review UX |
| Bolt | Quick rating |
| Lyft | Feedback categories |
| Deliveroo | Rate delivery patterns |

## UI Patterns to Study

- Large tappable stars
- Optional comment field
- Driver photo + name recap
- Fare paid summary
- Submit vs Skip CTAs

## UX Patterns to Follow

- Default focus on stars (not keyboard)
- Skip without guilt — single tap
- Category chips for low ratings (1–3)
- Submit confirmation toast
- Don't block home navigation long

## Components to Consider

- `StarRatingInput`
- `FeedbackTextField`
- `DriverRecapCard`
- `TripFareSummary`
- `SubmitFeedbackButton`
- `LowRatingCategoryChips`

## Design Improvements for Zimio

- Positive tone: "How was your ride with [Driver]?"
- Low rating → "Report issue" link to Safety
- Show fare paid for transparency
- Quick tags: Clean car, Safe driving, Friendly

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
