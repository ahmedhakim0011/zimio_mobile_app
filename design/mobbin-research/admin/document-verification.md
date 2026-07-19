# Admin — Document Verification Panel

## Screen Purpose

Review and approve/reject driver documents (CNIC, license, vehicle registration, vehicle photos). Side-by-side image review with extracted data.

## User Flow

```
Driver Management → Pending Docs → Verification Panel → Approve / Reject → Next in queue
```

**Entry:** Notification queue or driver detail  
**Exit:** Next document or driver list  
**Required on reject:** Reason note to driver

## Recommended Mobbin Search Keywords

### Primary (`search_screens`, web, deep)
- `admin KYC document verification review panel approve reject`
- `identity verification admin dashboard document review side by side`
- `Stripe Connect document verification admin screen`

### Secondary (`search_sections`, web)
- `admin verification queue dashboard with document preview`

### Flow (`search_flows`, web)
- `admin review and approve identity documents workflow`

## Similar Apps / Design References

| App | Why Study |
|-----|-----------|
| Stripe Connect | Document review UX |
| Revolut Business | KYC admin |
| Uber Fleet Admin | Driver doc review |
| Airbnb Admin | Listing approval |
| Linear | Keyboard-first review speed |

## UI Patterns to Study

- Split pane: image left, metadata right
- Zoom/pan on document images
- Approve (green) / Reject (red) with reason modal
- Queue counter ("12 pending")
- Keyboard shortcuts (A approve, R reject)

## UX Patterns to Follow

- Next/previous in queue navigation
- Reject requires reason from preset list + notes
- Show submission timestamp and attempt count
- Compare with previously approved docs (same driver)
- Audit trail auto-logged

## Components to Consider

- `DocumentReviewSplitPane`
- `ImageZoomViewer`
- `ExtractedFieldsPanel`
- `ApproveRejectActions`
- `RejectReasonModal`
- `VerificationQueueNav`

## Design Improvements for Zimio

- CNIC-specific field labels (name, CNIC number, DOB)
- Vehicle photo grid alongside registration cert
- Preset reject reasons: "Blurry photo", "Expired license", "Name mismatch"
- Batch approve for trusted re-submissions (Phase 2)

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
