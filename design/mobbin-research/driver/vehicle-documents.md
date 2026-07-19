# Driver — Vehicle Documents

## Screen Purpose

Upload vehicle registration certificate and vehicle photos (front, back, interior) for admin verification.

## User Flow

```
Vehicle Registration → Vehicle Documents → Account Status / Review
```

**Entry:** Vehicle details saved  
**Exit:** Account Status screen (awaiting review)  
**Documents:** Registration cert, vehicle exterior photos

## Recommended Mobbin Search Keywords

### Primary (`search_screens`, ios, deep)
- `Uber driver vehicle document upload registration certificate`
- `driver vehicle photo upload exterior front back`
- `ride hailing vehicle inspection photo capture`

### Secondary (`search_flows`, ios)
- `driver vehicle document verification upload flow`

## Similar Apps / Design References

| App | Why Study |
|-----|-----------|
| Uber Driver | Vehicle doc requirements |
| Turo | Multi-angle vehicle photos |
| Careem Captain | Regional registration docs |
| Bolt | Streamlined vehicle verification |
| Airbnb | Quality photo guidelines |

## UI Patterns to Study

- Multi-photo grid upload (3–4 angles)
- Registration certificate PDF/photo upload
- Photo quality checklist overlay
- Thumbnail grid with add/remove
- Completion percentage ring

## UX Patterns to Follow

- Show example photos of good vehicle shots
- Minimum 3 exterior angles required
- Allow batch upload from gallery
- Compress images before upload
- Clear submit → "Under review" transition

## Components to Consider

- `MultiPhotoUploader` (grid)
- `DocumentCaptureCard` (registration cert)
- `PhotoGuidelineSheet` (examples)
- `CompletionRing` (5/5 docs)
- `SubmitForReviewButton`

## Design Improvements for Zimio

- Vehicle photo silhouettes as capture guides
- Registration cert labeled "Excise & Taxation document"
- All docs checklist visible: CNIC ✓ License ✓ Vehicle ✓
- Celebration micro-animation on final submit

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
