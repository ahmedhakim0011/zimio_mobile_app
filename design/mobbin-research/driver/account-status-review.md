# Driver — Account Status / Review

## Screen Purpose

Show driver verification status (Pending, Approved, Rejected) with checklist of all requirements and next actions.

## User Flow

```
Vehicle Documents Submit → Account Status → (Approved) Availability
                                      → (Rejected) Re-upload docs
```

**Entry:** Any time during/after onboarding; default landing when not approved  
**Exit:** Availability (if approved) or specific doc re-upload  
**Gate:** Cannot go online until status = Approved

## Recommended Mobbin Search Keywords

### Primary (`search_screens`, ios, deep)
- `Uber driver account activation status pending approval screen`
- `application status review screen with checklist steps`
- `onboarding verification status approved pending rejected`

### Secondary (`search_flows`, ios)
- `driver account approval waiting status flow`

## Similar Apps / Design References

| App | Why Study |
|-----|-----------|
| Uber Driver | Activation status screen |
| Stripe Connect | Account verification dashboard |
| Revolut | KYC status tracking |
| Airbnb Host | Listing approval status |
| Careem Captain | Captain activation flow |

## UI Patterns to Study

- Status hero (Pending/Approved/Rejected) with color coding
- Step checklist with icons (✓ ○ ✗)
- Estimated review time
- Rejection reason with inline fix CTA
- Pull-to-refresh status

## UX Patterns to Follow

- Approved → prominent "Go Online" CTA
- Pending → set expectations, no dead end
- Rejected → specific doc flagged + re-upload link
- Push notification when status changes
- Support contact for disputes

## Components to Consider

- `StatusHeroBanner` (Approved/Pending/Rejected)
- `VerificationChecklist`
- `EstimatedTimeLabel`
- `RejectionReasonCard`
- `SupportLink`
- `RefreshIndicator`

## Design Improvements for Zimio

- Timeline view: Submitted → In Review → Decision
- Admin rejection notes displayed verbatim
- "What's next" section for pending drivers
- Approved celebration screen before first online toggle
- Block go-online attempts with friendly redirect here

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
