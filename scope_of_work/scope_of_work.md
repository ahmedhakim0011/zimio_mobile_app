# Zimio — Ride-Hailing App

Pakistan-focused ride-hailing platform connecting passengers and verified drivers through a transparent fare system — no bargaining, fair pricing, better driver earnings.

This repo/document defines the **screens and features** required for v1. Technical stack, backend, and visual design are intentionally out of scope here — see `Zimio_SOW_Screens.docx` for the full breakdown.

## What's Included

| App | Screens |
|---|---|
| Driver App | 16 |
| Rider App | 8 |
| Admin Dashboard | 5 |

## 1. Driver App

Covers the full onboarding-to-earning lifecycle:

- **Onboarding & Verification** — Registration, Profile Details, CNIC Verification, Driving License Verification, Vehicle Registration, Vehicle Documents, Account Status/Review
- **Ongoing Use** — Profile & Document Management, Availability, Ride Preferences (minimum fare)
- **Ride Flow** — Ride Request, Live Ride/Navigation, Ride Completion
- **Money** — Earnings Dashboard, Wallet
- **Reputation** — Rating Impact (driven by passenger feedback)

Driver cannot go active or receive rides until account status reaches **Approved**.

## 2. Rider App

- **Onboarding** — Registration
- **Booking** — Booking Screen, Fare Range Screen (slider-based, no bargaining), Finding Driver
- **During Ride** — Live Tracking, Safety (emergency contact, share ride, report driver)
- **After Ride** — Rating & Feedback, Ride History

## 3. Admin Dashboard

- Driver Management
- Document Verification Panel (CNIC, license, vehicle docs/images)
- Rider Management
- Ride Management (monitoring, disputes, cancellations)
- Pricing Management (fare rules, minimum fare, service charges, commission)

## Core Concept: Zero-Argument Fare System

Instead of a fixed price, riders see a **recommended fare range** (e.g. Rs. 180–220) and pick a fare via slider. Drivers see the same range before accepting. This removes haggling from both sides while keeping pricing transparent.

## Final Delivery Checklist

- [ ] Complete driver verification flow
- [ ] Complete rider booking flow
- [ ] Complete ride lifecycle
- [ ] No dummy screens
- [ ] No incomplete modules
- [ ] Production-ready implementation
- [ ] Tested before launch

## Reference

Full screen-by-screen breakdown (purpose + required fields/actions per screen): `Zimio_SOW_Screens.docx`