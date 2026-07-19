# Driver — CNIC Verification

## Screen Purpose

Capture and upload Pakistan CNIC (front/back) for identity verification. Required before driver can be approved.

## User Flow

```
Profile Details → CNIC Verification → Driving License Verification
```

**Entry:** Profile Details complete  
**Exit:** Driving License Verification  
**States:** Upload prompt → Camera/Gallery → Preview → Submit → Processing

## Recommended Mobbin Search Keywords

### Primary (`search_screens`, ios, deep)
- `identity verification CNIC document upload front and back`
- `Uber driver document upload ID card camera guide`
- `KYC document capture screen with frame overlay`

### Secondary (`search_flows`, ios)
- `driver identity verification document upload flow`
- `fintech KYC ID card photo capture steps`

## Similar Apps / Design References

| App | Why Study |
|-----|-----------|
| Uber Driver | Document upload patterns |
| Revolut | Best KYC capture UX |
| NayaPay / SadaPay | Pakistan fintech KYC |
| Stripe Identity | Document frame overlays |
| Careem Captain | Regional ID verification |

## UI Patterns to Study

- Document frame overlay on camera
- Front/back upload as two distinct cards
- Blur/glare detection warnings
- Example "good vs bad" photo hints
- Upload progress and retry

## UX Patterns to Follow

- Explain why CNIC is needed (trust & safety)
- Separate clear CTAs: "Capture Front" / "Capture Back"
- Preview with retake option before submit
- File size and format guidance
- Offline queue if upload fails

## Components to Consider

- `DocumentCaptureCard` (front/back slots)
- `CameraOverlayFrame`
- `DocumentPreview` with Retake/Confirm
- `InstructionBanner` (lighting, no glare)
- `UploadProgressIndicator`
- `VerificationStatusChip` (Pending)

## Design Improvements for Zimio

- CNIC-specific frame shape (Pakistan ID dimensions)
- Urdu helper text option: "CNIC saaf tasveer lein"
- Show admin review time estimate: "Usually reviewed within 24 hours"
- Auto-crop suggestion after capture
- Mask CNIC number in preview (show last 4 only)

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
