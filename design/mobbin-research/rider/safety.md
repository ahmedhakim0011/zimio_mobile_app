# Rider — Safety

## Screen Purpose

Safety hub during active ride: emergency contact, share trip with contacts, report driver. Accessible from Live Tracking.

## User Flow

```
Live Tracking → Safety Sheet → Emergency Contact / Share Trip / Report Driver
Emergency → Confirm → Call/Message emergency contact
Share → Contact picker → Send link
Report → Form → Submit confirmation
```

**Entry:** Safety FAB on Live Tracking (and optionally pre-ride setup)  
**Exit:** Back to Live Tracking  
**Critical:** Must work under stress — minimal steps

## Recommended Mobbin Search Keywords

### Primary (`search_screens`, ios, deep)
- `Uber safety toolkit share trip emergency button screen`
- `ride hailing emergency SOS safety features screen`
- `Lyft safety tools share ride details screen`

### Secondary (`search_flows`, ios)
- `ride hailing passenger safety emergency share trip flow`

## Similar Apps / Design References

| App | Why Study |
|-----|-----------|
| Uber | Safety toolkit |
| Lyft | Safety features |
| Careem | Regional safety |
| Bolt | Share trip UX |
| Apple Emergency SOS | High-stress UI patterns |

## UI Patterns to Study

- Red emergency button (distinct, not accidental)
- Share trip with live map link
- Trusted contacts list
- Report form with categories
- Confirm dialog before emergency action

## UX Patterns to Follow

- Max 2 taps to share trip
- Emergency: confirm once, then action
- Pre-save emergency contact in profile
- Report available during and after ride
- No dark patterns hiding safety

## Components to Consider

- `SafetyActionSheet`
- `EmergencyButton` (destructive red)
- `ShareTripButton`
- `TrustedContactsList`
- `ReportDriverForm`
- `EmergencyConfirmDialog`

## Design Improvements for Zimio

- Pakistan emergency numbers info (15, 1122) — informational
- Share via WhatsApp (dominant in Pakistan)
- Report categories: Reckless driving, Harassment, Route issue
- Safety accessible before ride (set emergency contact in profile)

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
