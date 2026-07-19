# Driver — Profile Details

## Screen Purpose

Collect personal information required for driver identity and compliance: full name, email, photo, city, and emergency contact.

## User Flow

```
Registration → Profile Details → CNIC Verification
```

**Entry:** Successful OTP verification  
**Exit:** CNIC Verification  
**Required fields:** Name, photo, city; email optional but encouraged

## Recommended Mobbin Search Keywords

### Primary (`search_screens`, ios, deep)
- `driver profile setup screen with photo upload and personal details`
- `Uber driver profile information form`
- `onboarding profile details with avatar camera upload`

### Secondary (`search_flows`, ios)
- `driver onboarding personal information steps after signup`

## Similar Apps / Design References

| App | Why Study |
|-----|-----------|
| Uber Driver | Profile completion flow |
| Airbnb Host | Warm profile creation with photo |
| LinkedIn | Professional photo upload UX |
| Bolt Driver | Minimal required fields |
| Stripe Connect | Compliance-oriented profile forms |

## UI Patterns to Study

- Circular avatar with camera overlay
- Inline photo crop preview
- City/region dropdown or autocomplete
- Form section grouping (Personal / Contact)
- Save & continue sticky footer

## UX Patterns to Follow

- Photo optional at first but encouraged with tooltip
- Real-time validation (name min length, valid email)
- Auto-detect city from GPS with manual override
- Show progress: "Step 2 of 7 — Profile"
- Persist draft if user leaves mid-form

## Components to Consider

- `AvatarPicker` (camera + gallery)
- `TextInputField` (name, email)
- `CitySelector` (searchable dropdown)
- `EmergencyContactFields`
- `FormSectionHeader`
- `StickyPrimaryButton`

## Design Improvements for Zimio

- Friendly coach mark on photo: "Riders see this photo"
- Pre-fill city from GPS (Karachi, Lahore, Islamabad priority)
- Emergency contact explained: "Used only in safety incidents"
- Compact form — avoid scroll fatigue before doc upload steps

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
