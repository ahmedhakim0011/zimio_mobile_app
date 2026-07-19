# Admin — Pricing Management

## Screen Purpose

Configure fare rules: base fare, per-km rate, minimum fare, service charges, platform commission, and recommended range calculation.

## User Flow

```
Admin Login → Pricing Management → Edit Rules → Preview Range → Save → Publish
```

**Entry:** Sidebar navigation  
**Exit:** Saved confirmation  
**Impact:** Affects rider fare range and driver earnings

## Recommended Mobbin Search Keywords

### Primary (`search_screens`, web, deep)
- `admin pricing configuration dashboard fare rules settings`
- `Stripe dashboard pricing plans configuration screen`
- `admin fare management commission settings panel`

### Secondary (`search_sections`, web)
- `pricing page admin settings form with plan tiers`
- `admin dashboard pricing rules configuration section`

### Flow (`search_flows`, web)
- `admin configure pricing rules and publish flow`

## Similar Apps / Design References

| App | Why Study |
|-----|-----------|
| Stripe | Pricing configuration |
| Uber Admin | Fare rules (reference) |
| Shopify Admin | Pricing settings |
| Notion | Structured settings forms |
| Linear | Clean settings UI |

## UI Patterns to Study

- Form sections: Base fare | Per km | Min fare | Commission
- Live preview calculator ("Karachi 5km → Rs. 180–220")
- City/region-specific rules (Phase 2)
- Change history / audit log
- Confirm before publish dialog

## UX Patterns to Follow

- Preview impact before saving
- Validation: min < max range, commission 0–100%
- Warn on changes affecting active rides
- Version history for rollback (Phase 2)
- PKR inputs with formatting

## Components to Consider

- `PricingRuleForm`
- `FarePreviewCalculator`
- `CommissionSlider`
- `CityRuleTabs` (Phase 2)
- `PublishConfirmDialog`
- `PricingAuditLog`

## Design Improvements for Zimio

- Visualize zero-argument range formula clearly
- Show driver net vs platform commission split preview
- Minimum fare sync with driver preference bounds
- Test route: pick two points → see calculated range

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
