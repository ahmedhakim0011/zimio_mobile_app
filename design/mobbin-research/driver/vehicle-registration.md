# Driver — Vehicle Registration

## Screen Purpose

Register vehicle details: make, model, year, color, plate number, and vehicle type (car, motorcycle, etc.).

## User Flow

```
Driving License Verification → Vehicle Registration → Vehicle Documents
```

**Entry:** License uploaded  
**Exit:** Vehicle Documents upload  
**Required:** Plate number, make/model, color, type

## Recommended Mobbin Search Keywords

### Primary (`search_screens`, ios, deep)
- `Uber driver vehicle registration form make model plate number`
- `ride hailing add vehicle details screen`
- `driver vehicle information form with plate number input`

### Secondary (`search_flows`, ios)
- `driver vehicle onboarding registration flow`

## Similar Apps / Design References

| App | Why Study |
|-----|-----------|
| Uber Driver | Vehicle registration standard |
| Careem Captain | Regional vehicle types |
| Bolt Driver | Simple vehicle form |
| Turo | Detailed vehicle attributes |
| inDrive | Local vehicle categories |

## UI Patterns to Study

- Make/model cascading dropdowns
- Plate number formatted input (ABC-123)
- Color picker or preset swatches
- Vehicle type selector (cards with icons)
- Year picker wheel

## UX Patterns to Follow

- Auto-format plate number as user types
- Validate plate against Pakistan formats
- Vehicle type affects fare category — explain clearly
- Save partial form progress
- Photo of vehicle comes in next step — preview here

## Components to Consider

- `VehicleTypeSelector` (icon cards)
- `PlateNumberInput` (formatted)
- `MakeModelDropdown`
- `ColorPicker` (preset swatches)
- `YearPicker`
- `FormProgressBar`

## Design Improvements for Zimio

- Popular makes pinned (Suzuki, Toyota, Honda)
- Motorcycle vs Car visual distinction
- Show example plate format: "KHI-1234"
- "You'll upload registration documents next" preview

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
