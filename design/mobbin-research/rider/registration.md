# Rider — Registration

## Screen Purpose

Create rider account via phone number and OTP. Minimal friction to reach booking quickly.

## User Flow

```
App Launch → Welcome → Phone → OTP → (Optional name) → Booking Home
```

**Entry:** First launch  
**Exit:** Booking Screen  
**Goal:** Fastest path to first ride booking

## Recommended Mobbin Search Keywords

### Primary (`search_screens`, ios, deep)
- `Uber rider signup phone number OTP screen`
- `ride hailing passenger registration with phone verification`
- `Careem user signup login phone number`

### Secondary (`search_flows`, ios)
- `ride hailing app onboarding signup flow passenger`

## Similar Apps / Design References

| App | Why Study |
|-----|-----------|
| Uber | Rider signup standard |
| Careem | Regional rider onboarding |
| Bolt | Minimal signup |
| Revolut | OTP excellence |
| Airbnb | Warm welcome screens |

## UI Patterns to Study

- Welcome value prop hero
- Phone + OTP flow
- Social login (Phase 2 — skip for v1)
- Location permission pre-prompt
- Skip optional fields

## UX Patterns to Follow

- Request location after signup (not before)
- 3 steps max to booking home
- Remember returning users
- Clear privacy on phone usage
- Auto-login on return visit

## Components to Consider

- `WelcomeHero`
- `PhoneInputField`
- `OtpInput`
- `LocationPermissionSheet`
- `PrimaryButton`

## Design Improvements for Zimio

- Welcome: "Fair fares. No bargaining."
- Show fare range concept preview on welcome
- Pakistan +92 default
- Optional name — don't block booking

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
