# Driver — Profile & Document Management

## Screen Purpose

Ongoing management of driver profile info and uploaded documents. View, update, or re-upload expired/rejected documents.

## User Flow

```
Profile Tab → Profile & Document Management → Edit Profile / Re-upload Doc
```

**Entry:** Profile tab anytime  
**Exit:** Edit screens or doc re-upload flows  
**Triggers:** Expiring license, rejected doc, profile photo update

## Recommended Mobbin Search Keywords

### Primary (`search_screens`, ios, deep)
- `Uber driver profile settings documents management screen`
- `account settings profile edit with document list`
- `driver app profile page with verification documents`

### Secondary (`search_screens`, ios, deep)
- `settings profile edit form with avatar and personal info`

## Similar Apps / Design References

| App | Why Study |
|-----|-----------|
| Uber Driver | Profile & docs hub |
| Revolut | Document vault pattern |
| Airbnb | Profile editing |
| Stripe Connect | Compliance doc management |
| Bolt Driver | Settings organization |

## UI Patterns to Study

- Profile header with avatar + rating
- Document list with status badges
- Edit vs view mode for profile fields
- Expiry warning banners
- Sectioned settings list

## UX Patterns to Follow

- Group: Personal Info | Documents | Preferences | Logout
- Tap document row → preview + status + re-upload
- Warn before logout with active ride
- Confirm destructive actions
- Show last updated date per document

## Components to Consider

- `ProfileHeader` (photo, name, rating)
- `DocumentListTile` (type, status, expiry)
- `SettingsSection`
- `ExpiryWarningBanner`
- `EditProfileForm`
- `LogoutButton`

## Design Improvements for Zimio

- Document expiry countdown ("License expires in 14 days")
- Quick link to Account Status if any doc pending
- Rating visible in profile header
- Verification badge on approved profile photo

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
