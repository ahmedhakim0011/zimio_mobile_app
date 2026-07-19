# Mobbin MCP Design Research Workflow

> **Mandatory rule:** Never design or implement a Zimio screen without completing Mobbin research first.

This document defines how AI agents and developers must use the **Mobbin MCP** (`user-Mobbin`) during the Zimio design and development workflow.

---

## When to Use Mobbin MCP

Use Mobbin **before** wireframes, UI specs, or Flutter implementation for:

- Any new screen or feature
- Redesigning an existing screen
- Adding a new component or interaction pattern
- Validating spacing, hierarchy, or navigation decisions
- Comparing competitor ride-hailing, fintech, or onboarding flows

**Do not** create generic UI from memory. Research first, then design a **better, unique** Zimio experience.

---

## Available Mobbin Tools

| Tool | Use For | Platform |
|------|---------|----------|
| `search_screens` | Single-screen UI references | `ios` or `web` |
| `search_flows` | Multi-step journeys (onboarding, booking, checkout) | `ios` or `web` |
| `search_sections` | Admin dashboard sections, pricing tables, data panels | web |

### Tool Selection Guide

- **One screen** → `search_screens` with `mode: "deep"`
- **Full user journey** → `search_flows` (limit 5 to manage context)
- **Admin dashboard panels** → `search_screens` (web) + `search_sections`

---

## Standard Research Workflow (Per Screen)

Copy this checklist for every screen. The matching file lives in `design/mobbin-research/`.

```
Screen Research Progress:
- [ ] 1. Read the screen's mobbin-research/*.md file
- [ ] 2. Run primary Mobbin search (screens or flows)
- [ ] 3. Run secondary searches for components and states
- [ ] 4. Examine returned images — do NOT rely on metadata alone
- [ ] 5. Document findings in the screen file (Mobbin Findings section)
- [ ] 6. Extract UI patterns, UX principles, and improvements
- [ ] 7. Apply design.md tokens and component guidelines
- [ ] 8. Produce Zimio-specific design spec or implement in Flutter
```

### Step-by-Step Instructions

#### 1. Load Screen Brief

Open `design/mobbin-research/<app>/<screen>.md` for purpose, flow, keywords, and reference apps.

#### 2. Search Mobbin

Run **at least 2 searches** per screen:

```json
// Primary screen search
{
  "server": "user-Mobbin",
  "toolName": "search_screens",
  "arguments": {
    "query": "<from screen file — primary query>",
    "platform": "ios",
    "mode": "deep",
    "limit": 10
  }
}

// Flow search (when multi-step)
{
  "server": "user-Mobbin",
  "toolName": "search_flows",
  "arguments": {
    "query": "<from screen file — flow query>",
    "platform": "ios",
    "limit": 5
  }
}
```

For admin screens, use `"platform": "web"`.

#### 3. Analyze Results

For each result, examine the **inline images** and note:

- Information hierarchy (what is seen first)
- Spacing and density
- Primary CTA placement
- Empty, loading, error, and success states
- Form patterns and validation UX
- Navigation and back behavior
- Accessibility (contrast, tap targets, labels)

**Always cite Mobbin screens as markdown links** using each result's `mobbin_url`.

#### 4. Synthesize Findings

Update the screen's research file under **Mobbin Findings**:

```markdown
## Mobbin Findings

### References Analyzed
- [App Name — Screen](mobbin_url) — Key takeaway
- ...

### Patterns to Adopt
- ...

### Patterns to Avoid
- ...

### Zimio Improvements
- ...
```

#### 5. Design & Implement

Apply `design/design.md` tokens. Produce a Zimio design that:

- Matches premium standards (Uber, Airbnb, Stripe, Revolut, Linear)
- Fits Pakistan ride-hailing context (PKR, verification, safety)
- Improves on references — not a copy

---

## Search Query Best Practices

### Do

- Describe one screen or one flow per query
- Name specific apps when useful: `"Uber ride request screen with fare estimate"`
- Include UI elements: `"slider fare selection with recommended range label"`
- Use `mode: "deep"` for nuanced mobile screens

### Don't

- Combine multiple screens in one query
- Use vague words alone: `"modern"`, `"clean"`, `"beautiful"`
- Use negations: `"without ads"`
- Skip image review and summarize from titles only

---

## Example Prompts for Cursor

### Analyze a Flow

> Use the Mobbin MCP to research modern driver onboarding with document upload and identity verification in ride-hailing apps. Summarize common UX patterns and propose improvements for Zimio's CNIC verification screen. Update `design/mobbin-research/driver/cnic-verification.md` with findings.

### Generate UI from References

> I am building the Zimio rider fare range screen with a slider and recommended PKR range. Use Mobbin MCP to find fare selection and pricing slider patterns in Uber, Careem, and fintech apps. Propose the best layout following `design/design.md`.

### Iterate and Improve

> This booking screen feels crowded. Search Mobbin for ride-hailing home screens with better spacing and hierarchy. Update the design based on findings and `design/design.md` spacing tokens.

### Admin Dashboard

> Use Mobbin MCP (web) to research admin document verification panels and data tables. Find patterns for approve/reject workflows and apply to Zimio's Document Verification Panel.

---

## Research Coverage Map

| App | Screens | Research Folder |
|-----|---------|-----------------|
| Driver | 16 | `design/mobbin-research/driver/` |
| Rider | 8 | `design/mobbin-research/rider/` |
| Admin | 5 | `design/mobbin-research/admin/` |

See `design/mobbin-research/README.md` for the full index.

---

## Quality Gate

A screen is **not ready for implementation** until:

1. Mobbin research is documented in its research file
2. At least 3 real-world references were analyzed
3. UI/UX patterns and Zimio improvements are listed
4. Design follows `design/design.md`
5. All states are defined: empty, loading, error, success

---

## Integration with Cursor

- **Rule:** `.cursor/rules/mobbin-design-research.mdc` — enforces research-first design
- **Skill:** `.cursor/skills/mobbin-design-research/SKILL.md` — step-by-step Mobbin workflow
- **Design system:** `design/design.md` — tokens and components to apply after research
