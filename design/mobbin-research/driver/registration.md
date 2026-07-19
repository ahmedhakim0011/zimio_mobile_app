# Driver — Registration

## Screen Purpose

Collect driver account credentials (phone, OTP, basic info) and create a new driver profile. First step in the onboarding funnel before verification.

## User Flow

```
App Launch → Welcome → Phone Number → OTP Verification → Create Account → Profile Details
```

**Entry:** First launch or "Become a Driver" CTA  
**Exit:** Profile Details screen  
**Blockers:** Invalid phone, OTP timeout, duplicate account

## Recommended Mobbin Search Keywords

### Primary (`search_screens`, ios, deep)
- `Uber driver signup screen with phone number input`
- `ride hailing driver registration with OTP verification`
- `Careem captain registration phone number screen`

### Secondary (`search_flows`, ios)
- `driver onboarding signup with phone verification flow`
- `gig economy app registration with OTP steps`

## Similar Apps / Design References

| App | Why Study |
|-----|-----------|
| Uber Driver | Industry-standard driver signup |
| Careem Captain | Regional (MENA/Pakistan) context |
| Bolt Driver | Clean European onboarding |
| inDrive | Alternative fare model, local market |
| Revolut | Best-in-class phone + OTP UX |

## UI Patterns to Study

- Phone input with country code (+92) prefix
- OTP digit boxes vs single field
- Welcome hero with value proposition
- Terms & privacy checkbox placement
- Social proof ("Join 10,000+ drivers")

## UX Patterns to Follow

- Auto-focus phone field on entry
- Auto-advance OTP digits
- Resend OTP countdown timer (60s)
- Clear error for invalid/expired OTP
- Skip account creation if already logged in

## Components to Consider

- `PhoneInputField` (+92 locked prefix)
- `OtpInput` (6-digit boxes)
- `PrimaryButton` (Continue, Verify)
- `LegalCheckbox` (Terms & Privacy)
- `ProgressStepper` (Step 1 of 7)
- `LoadingOverlay` during OTP send

## Design Improvements for Zimio

- Lead with earnings/trust message: "Drive with fair fares. No haggling."
- Show verification preview: "Next: CNIC & license upload"
- PKR earnings example on welcome screen
- Bilingual-ready layout (English primary, Urdu Phase 2)
- Larger OTP tap targets for one-handed use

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
