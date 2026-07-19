---
name: zimio-feature-delivery
description: Delivers Zimio ride-hailing features (driver app, rider app, admin) following SOW scope, zero-argument fare system, driver verification, and production standards. Use when implementing Zimio screens, ride flows, verification, booking, earnings, or admin features.
---

# Zimio Feature Delivery

## Product Context

Zimio is a Pakistan-focused ride-hailing platform: transparent fare system, no bargaining, verified drivers, fair pricing.

**Reference:** `scope_of_work/scope_of_work.md` and `scope_of_work/Zimio_SOW_Screens.docx`

## Apps & Scope (v1)

| App | Screens | Focus |
|-----|---------|-------|
| Driver | 16 | Onboarding, verification, rides, earnings |
| Rider | 8 | Booking, fare slider, tracking, safety |
| Admin | 5 | Verification, users, rides, pricing |

## Core Business Rules

1. **Zero-Argument Fare** — Rider sees recommended range (e.g. Rs. 180–220), picks via slider. Driver sees same range before accepting. No haggling.
2. **Driver Gate** — Cannot go active or receive rides until account status is **Approved**.
3. **Verification Required** — CNIC, driving license, vehicle registration, vehicle documents.
4. **Safety** — Emergency contact, share ride, report driver (rider app).

## Feature Delivery Workflow

Copy and track:

```
- [ ] Read SOW for screen purpose, fields, and actions
- [ ] Define user journey and edge cases
- [ ] Design UI states (empty, loading, error, success)
- [ ] Define API contracts and data models
- [ ] Implement with Clean Architecture (feature folder)
- [ ] Handle verification/security rules
- [ ] Add tests for critical paths
- [ ] Verify no dummy/incomplete screens
```

## Driver App Modules

| Module | Screens |
|--------|---------|
| Onboarding & Verification | Registration, Profile, CNIC, License, Vehicle Reg, Vehicle Docs, Account Status |
| Ongoing Use | Profile/Docs, Availability, Ride Preferences (min fare) |
| Ride Flow | Ride Request, Live Ride/Navigation, Ride Completion |
| Money | Earnings Dashboard, Wallet |
| Reputation | Rating Impact |

## Rider App Modules

| Module | Screens |
|--------|---------|
| Onboarding | Registration |
| Booking | Booking, Fare Range (slider), Finding Driver |
| During Ride | Live Tracking, Safety |
| After Ride | Rating & Feedback, Ride History |

## Admin Modules

- Driver Management
- Document Verification Panel
- Rider Management
- Ride Management (monitoring, disputes, cancellations)
- Pricing Management (fare rules, min fare, commission)

## Implementation Standards

Apply the `senior-mobile-engineer` skill for architecture, security, and quality.

**Flutter structure per feature:**

```
lib/features/<feature_name>/
  data/       # datasources, models, repository impl
  domain/     # entities, repository contracts, use cases
  presentation/  # pages, widgets, bloc/cubit
```

## Ride Lifecycle States

```
requested → finding_driver → driver_assigned → driver_arriving →
in_progress → completed | cancelled | disputed
```

Handle concurrent acceptance, network loss during tracking, and cancellation at each stage.

## Final Delivery Checklist

- [ ] Complete driver verification flow
- [ ] Complete rider booking flow
- [ ] Complete ride lifecycle
- [ ] No dummy screens
- [ ] No incomplete modules
- [ ] Production-ready implementation
- [ ] Tested before launch
