# Zimio Design System

Production-ready design system for the Zimio ride-hailing platform (Driver App, Rider App, Admin Dashboard).

**Research-first policy:** Every screen must be researched via Mobbin MCP before implementation. See `design/mobbin-workflow.md`.

**Inspiration tier:** Apple (clarity), Airbnb (trust & warmth), Uber (ride flows), Stripe (precision), Revolut (fintech polish), Linear (density & speed), Notion (structured content).

---

## 1. Overall Design Direction

### Vision

Zimio should feel **trustworthy, calm, and premium** — like a world-class mobility product built for Pakistan. Users should feel safe booking rides, confident in transparent pricing, and proud using a polished local product.

### Design Pillars

| Pillar | Meaning | Expression |
|--------|---------|------------|
| **Clarity** | No confusion about fare, status, or next step | Strong hierarchy, plain language, PKR always visible |
| **Trust** | Verification, safety, and fairness are visible | Status badges, document progress, safety shortcuts |
| **Calm** | Reduce stress during rides and onboarding | Soft surfaces, generous spacing, muted backgrounds |
| **Speed** | Critical actions are one tap away | Persistent CTAs, minimal steps, smart defaults |
| **Local** | Built for Pakistan | PKR formatting, CNIC/vehicle context, bilingual-ready layout |

### Product Personality

- Professional, not corporate
- Warm, not playful
- Confident, not aggressive
- Accessible, not minimal to the point of confusion

---

## 2. UI/UX Principles

1. **One primary action per screen** — Every view has a clear next step.
2. **Progressive disclosure** — Show only what the user needs at each stage.
3. **Status always visible** — Ride state, verification state, wallet balance never hidden.
4. **Forgiving inputs** — Validate inline; explain errors in plain language.
5. **Safety by design** — Emergency and share-ride accessible during active rides.
6. **No dead ends** — Every empty and error state offers a recovery path.
7. **Thumb-first** — Primary actions in bottom 40% of screen on mobile.
8. **Research-backed** — Patterns validated via Mobbin before shipping.

---

## 3. Brand Style

### Logo & Mark

- Wordmark: **Zimio** — geometric sans, medium weight
- App icon: Stylized **Z** with motion line suggesting route/path
- Use full wordmark on splash and onboarding; icon-only in system UI

### Voice & Tone

| Context | Tone | Example |
|---------|------|---------|
| Onboarding | Encouraging, clear | "Let's verify your documents — this keeps everyone safe." |
| Booking | Confident, neutral | "Recommended fare: Rs. 180 – 220" |
| Errors | Helpful, specific | "CNIC photo is blurry. Retake in good lighting." |
| Safety | Direct, calm | "Share your trip" / "Emergency" |

### Imagery

- Realistic map UI, minimal illustration
- Document upload: instructional overlays, not stock photos
- Empty states: simple line icons, not cartoon characters

---

## 4. Color System

### Primary Palette

| Token | Hex | Usage |
|-------|-----|-------|
| `primary-500` | `#0D9488` | Primary buttons, active states, links |
| `primary-600` | `#0F766E` | Pressed primary, emphasis |
| `primary-50` | `#F0FDFA` | Primary tinted backgrounds |
| `primary-900` | `#134E4A` | Dark primary text on light tints |

Teal conveys trust and movement — distinct from Uber black and Careem green while staying in mobility/fintech territory.

### Neutral Palette

| Token | Hex | Usage |
|-------|-----|-------|
| `neutral-0` | `#FFFFFF` | Cards, sheets, inputs |
| `neutral-50` | `#F8FAFC` | App background |
| `neutral-100` | `#F1F5F9` | Dividers, disabled backgrounds |
| `neutral-300` | `#CBD5E1` | Borders, placeholders |
| `neutral-500` | `#64748B` | Secondary text |
| `neutral-700` | `#334155` | Body text |
| `neutral-900` | `#0F172A` | Headings, primary text |

### Semantic Colors

| Token | Hex | Usage |
|-------|-----|-------|
| `success-500` | `#22C55E` | Approved, completed, online |
| `warning-500` | `#F59E0B` | Pending review, low balance |
| `error-500` | `#EF4444` | Rejected, errors, emergency |
| `info-500` | `#3B82F6` | Informational banners |

### Map & Ride Colors

| Token | Hex | Usage |
|-------|-----|-------|
| `route-active` | `#0D9488` | Active route polyline |
| `route-pickup` | `#22C55E` | Pickup marker |
| `route-dropoff` | `#EF4444` | Dropoff marker |
| `driver-marker` | `#0F172A` | Driver location pin |

### Dark Mode (Phase 2)

- Background: `#0F172A`
- Surface: `#1E293B`
- Primary unchanged; increase contrast on secondary text

---

## 5. Typography System

**Font family:** Inter (primary) — fallback: SF Pro (iOS), Roboto (Android)

| Token | Size | Weight | Line Height | Usage |
|-------|------|--------|-------------|-------|
| `display-lg` | 32px | 700 | 40px | Splash, hero amounts |
| `heading-lg` | 24px | 600 | 32px | Screen titles |
| `heading-md` | 20px | 600 | 28px | Section headers |
| `heading-sm` | 17px | 600 | 24px | Card titles |
| `body-lg` | 17px | 400 | 24px | Primary body |
| `body-md` | 15px | 400 | 22px | Secondary body |
| `body-sm` | 13px | 400 | 18px | Captions, metadata |
| `label-md` | 15px | 500 | 20px | Buttons, labels |
| `label-sm` | 13px | 500 | 16px | Chips, badges |
| `mono-md` | 15px | 500 | 22px | Fare amounts, IDs |

### PKR Formatting

- Always prefix: **Rs.** (not ₹ or $)
- Thousands separator: `Rs. 1,250`
- Ranges: `Rs. 180 – 220` (en dash)
- Large earnings: `Rs. 12.4K` in compact views only

---

## 6. Spacing System

Base unit: **4px**

| Token | Value | Usage |
|-------|-------|-------|
| `space-1` | 4px | Tight icon gaps |
| `space-2` | 8px | Inline elements |
| `space-3` | 12px | Form field internal |
| `space-4` | 16px | Standard padding |
| `space-5` | 20px | Card padding |
| `space-6` | 24px | Section gaps |
| `space-8` | 32px | Screen horizontal padding |
| `space-10` | 40px | Large section breaks |
| `space-12` | 48px | Bottom sheet handle to content |

### Layout Grid (Mobile)

- Horizontal screen padding: **16px** (compact) / **20px** (standard)
- Max content width (tablet): 480px centered
- Minimum tap target: **44×44px**
- List item height: **56px** minimum
- Bottom safe area + FAB/CTA: **16px** above home indicator

---

## 7. Layout Guidelines

### Screen Anatomy (Mobile)

```
┌─────────────────────────┐
│  App Bar / Map (flex)   │  ← Context or navigation
├─────────────────────────┤
│                         │
│  Content Area           │  ← Scrollable primary content
│                         │
├─────────────────────────┤
│  Sticky Footer / CTA    │  ← Primary action
└─────────────────────────┘
```

### Map-First Screens (Rider booking, Live tracking, Driver navigation)

- Map occupies 55–70% of viewport
- Bottom sheet for controls ( draggable: peek / half / full )
- Floating safety/ETA chips over map

### Form-Heavy Screens (Verification, Registration)

- Single column
- One question group per viewport when possible
- Progress indicator at top for multi-step flows

### Admin Dashboard (Web)

- Left sidebar navigation (240px)
- Content max-width 1280px
- Data tables with sticky headers
- Detail panels slide from right (400px)

---

## 8. Component Guidelines

### Buttons

| Variant | Style | Usage |
|---------|-------|-------|
| **Primary** | Filled `primary-500`, white text, 52px height, 12px radius | Main CTA |
| **Secondary** | Outlined `neutral-300`, `neutral-900` text | Alternative actions |
| **Ghost** | Text only `primary-500` | Tertiary, links |
| **Destructive** | Filled `error-500` | Cancel ride, reject doc |
| **Disabled** | `neutral-100` bg, `neutral-300` text | Incomplete forms |

- Full-width on mobile CTAs
- Loading state: spinner replaces label, maintain width
- Icon + label: 8px gap, icon 20px

### Form Patterns

- Floating labels or top-aligned labels (pick one per app — **top-aligned for Zimio**)
- Input height: 52px, radius 12px, border `neutral-300`
- Focus: border `primary-500`, 2px ring `primary-50`
- Error: border `error-500`, message below in `body-sm` + error color
- Phone input: +92 prefix fixed for Pakistan
- Document upload: dashed border dropzone, camera + gallery options

### Navigation Patterns

**Rider / Driver (Mobile)**

- Bottom tab bar: 4 items max (Home, Rides/Activity, Wallet/Earnings, Profile)
- Modal sheets for secondary flows
- No hamburger menu on primary paths

**Admin (Web)**

- Persistent left sidebar
- Breadcrumbs on detail pages
- Top bar: search, notifications, admin profile

### Cards

- Background: `neutral-0`
- Radius: 16px
- Shadow: `0 1px 3px rgba(15,23,42,0.08)`
- Padding: 16–20px
- Optional left accent bar for status (4px, semantic color)

### Chips & Badges

| Status | Background | Text |
|--------|------------|------|
| Approved | `success-500` @ 10% | `success-500` |
| Pending | `warning-500` @ 10% | `warning-500` |
| Rejected | `error-500` @ 10% | `error-500` |
| Online | `success-500` dot + label | — |

### Bottom Sheets

- Handle: 36×4px, `neutral-300`, centered
- Radius: 20px top corners
- Backdrop: `neutral-900` @ 40%
- Snap points: 25% / 50% / 90%

### Lists

- Divider: 1px `neutral-100`
- Chevron for navigable rows
- Swipe actions sparingly (delete doc, dismiss notification)

---

## 9. Animation Principles

| Interaction | Duration | Easing |
|-------------|----------|--------|
| Button press | 100ms | ease-out |
| Sheet open/close | 300ms | cubic-bezier(0.32, 0.72, 0, 1) |
| Screen transition | 250ms | ease-in-out |
| Map marker | 200ms | ease-out |
| Success checkmark | 400ms | spring |
| Skeleton shimmer | 1200ms loop | linear |

- Animate **meaning** (state change), not decoration
- Reduce motion: respect `prefers-reduced-motion`
- Live ride: smooth driver marker interpolation, no bouncy map

---

## 10. Interaction Guidelines

- **Haptic feedback:** Light on toggle, medium on ride accept, heavy on errors
- **Pull to refresh:** Activity, ride history, earnings
- **Swipe to confirm:** Driver going online (optional safety)
- **Long press:** Map to drop pin (rider booking)
- **Fare slider:** Discrete steps within range, haptic at recommended midpoint
- **Offline:** Banner at top, queue actions with retry

---

## 11. State Patterns

### Loading States

- **Full screen:** Branded skeleton matching layout shape
- **Inline:** Spinner 24px in buttons
- **Map:** Pulse on pickup pin, skeleton bottom sheet
- **List:** 3–5 skeleton rows

### Empty States

- Icon (48px, `neutral-300`) + heading + description + CTA
- Examples:
  - No rides: "No trips yet" → "Book your first ride"
  - No earnings: "Start driving to earn" → "Go online"
  - No documents: "Upload CNIC to continue"

### Error States

- **Inline field errors** — preferred for forms
- **Banner errors** — network/API failures with Retry
- **Full screen errors** — catastrophic (no connection on launch)
- Always include: what happened + what to do next

### Success States

- Toast for minor actions (2.5s)
- Full confirmation for milestones (verification submitted, ride completed)
- Checkmark animation + next step CTA

---

## 12. Accessibility Guidelines

- WCAG 2.1 AA contrast minimum (4.5:1 body, 3:1 large text)
- All icons with semantic meaning have `Semantics` labels
- Touch targets ≥ 44×44px
- Support dynamic type / text scaling up to 130%
- Color never sole indicator of status — pair with icon + text
- Focus order follows visual order
- Screen reader announcements for ride status changes
- Urdu/RTL support planned — use directional icons that mirror correctly

---

## 13. App-Specific Patterns

### Zero-Argument Fare (Rider)

- Recommended range prominently displayed
- Slider with labeled min/max
- "Recommended" tick mark at midpoint
- Driver sees identical range on request card

### Driver Verification Gate

- Global banner when not approved: "Complete verification to go online"
- Step checklist with completion states
- Account Status screen is source of truth

### Safety (Rider — Active Ride)

- Persistent floating button: Share Trip | Emergency
- Emergency: confirm dialog → call/contact flow
- High contrast red for emergency only

### Admin Verification

- Side-by-side: document image | extracted fields
- Approve / Reject with required reason on reject
- Audit trail visible

---

## 14. Flutter Token Mapping

```dart
// Example — implement in lib/core/theme/
class ZimioColors {
  static const primary500 = Color(0xFF0D9488);
  static const neutral50 = Color(0xFFF8FAFC);
  static const error500 = Color(0xFFEF4444);
  // ...
}

class ZimioSpacing {
  static const double s4 = 16;
  static const double s6 = 24;
  // ...
}
```

---

## 15. Design QA Checklist

Before marking any screen complete:

- [ ] Mobbin research documented
- [ ] Matches color, type, spacing tokens
- [ ] All states implemented (empty, loading, error, success)
- [ ] Primary CTA visible without scroll
- [ ] 44px minimum tap targets
- [ ] PKR formatting correct
- [ ] Tested on small (iPhone SE) and large (Pro Max) viewports
- [ ] Accessibility labels present

---

## References

- Mobbin workflow: `design/mobbin-workflow.md`
- Per-screen research: `design/mobbin-research/README.md`
- Product scope: `scope_of_work/scope_of_work.md`
