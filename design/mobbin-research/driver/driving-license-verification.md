# Driver — Driving License Verification

## Screen Purpose

Upload driving license (front/back) to verify the driver is legally authorized to operate a vehicle.

## User Flow

```
CNIC Verification → Driving License Verification → Vehicle Registration
```

**Entry:** CNIC submitted  
**Exit:** Vehicle Registration  
**Validation:** Expiry date visible, readable license number

## Recommended Mobbin Search Keywords

### Primary (`search_screens`, ios, deep)
- `driver license document upload verification screen`
- `Uber driver license photo upload front back`
- `ride hailing driving license capture with expiry date`

### Secondary (`search_flows`, ios)
- `driver document verification license upload flow`

## Similar Apps / Design References

| App | Why Study |
|-----|-----------|
| Uber Driver | License upload standard |
| Bolt Driver | Clean doc upload cards |
| Revolut | Expiry date extraction UX |
| Careem Captain | Regional license patterns |
| Turo Host | Vehicle + license combo flows |

## UI Patterns to Study

- License card aspect ratio overlay
- Expiry date field (manual or OCR-assisted)
- Status indicator linking to CNIC step
- Sequential checklist (CNIC ✓ → License ○)
- Rejection reason display with re-upload

## UX Patterns to Follow

- Show completed CNIC step as checked
- Warn if license appears expired
- Same capture UX as CNIC for consistency
- Allow gallery upload for existing photos
- Clear re-upload path if rejected

## Components to Consider

- `VerificationChecklist` (multi-doc progress)
- `DocumentCaptureCard`
- `DateInputField` (expiry)
- `RejectionBanner` with reason + CTA
- `HelpLink` ("What if my license is expiring soon?")

## Design Improvements for Zimio

- Unified document upload component reused from CNIC
- Highlight license class requirement (Motorcycle/Car)
- Expiry reminder: "Renew before [date] to stay active"
- Link to Account Status for overall progress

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
