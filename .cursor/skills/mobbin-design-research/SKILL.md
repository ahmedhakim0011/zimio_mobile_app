---
name: mobbin-design-research
description: Runs Mobbin MCP design research before implementing Zimio screens. Use when designing UI, creating wireframes, implementing Flutter screens, iterating on layouts, or when the user mentions Mobbin, design research, or UI references.
---

# Mobbin Design Research

## Mandatory

Do not design or implement any Zimio screen without Mobbin research. No generic UI from memory.

## Workflow

1. Identify screen → open `design/mobbin-research/<app>/<screen>.md`
2. Run Mobbin MCP searches from that file (minimum 2 queries)
3. Examine inline images in results
4. Update **Mobbin Findings** in the screen file
5. Apply `design/design.md` and implement improved Zimio design

## MCP Calls

**Single screen (mobile):**
```
search_screens: { query, platform: "ios", mode: "deep", limit: 10 }
```

**Multi-step flow:**
```
search_flows: { query, platform: "ios", limit: 5 }
```

**Admin (web):**
```
search_screens: { query, platform: "web", mode: "deep", limit: 10 }
search_sections: { query, limit: 10 }
```

## Analysis Checklist

- [ ] Information hierarchy
- [ ] Spacing and density
- [ ] Primary CTA placement
- [ ] Empty, loading, error, success states
- [ ] Form and validation UX
- [ ] Navigation behavior
- [ ] Accessibility (contrast, tap targets)

## Output

Cite each reference as `[App — Screen](mobbin_url)`.

Document in screen file:
- Patterns to adopt / avoid
- Zimio-specific improvements
- Component list for implementation

## References

- Workflow: [design/mobbin-workflow.md](../../../design/mobbin-workflow.md)
- Design system: [design/design.md](../../../design/design.md)
- Screen index: [design/mobbin-research/README.md](../../../design/mobbin-research/README.md)
