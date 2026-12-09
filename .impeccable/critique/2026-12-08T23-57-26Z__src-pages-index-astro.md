---
target: home page
total_score: 29
max_score: 40
na_heuristics: 
p0_count: 0
p1_count: 2
target_identity: "file:/Users/nicolaszwierzykowski/Documents/Source/hofclin-landing/src/pages/index.astro"
target_fingerprint: "sha256:c48c62a0cb105f571db6b6ea8ff2e563dec8e2a73b301514b0b7999447c54596"
target_path: /Users/nicolaszwierzykowski/Documents/Source/hofclin-landing/src/pages/index.astro
timestamp: 2026-12-08T23-57-26Z
slug: src-pages-index-astro
---
Method: dual-agent (A: design review · B: detector + browser overlay)

## Design Health Score

| # | Heuristic | Score | Key Issue |
|---|-----------|-------|-----------|
| 1 | Visibility of System Status | 3 | Phones now scroll the switch and the result into view; once the switch is off-screen nothing says later sections are filtered. |
| 2 | Match System / Real World | 3 | Clinical language excellent; pricing in English ("Standard", "Pro", "Insights"). |
| 3 | User Control and Freedom | 3 | Reversible, no JS needed; the choice is lost after visiting a specialty page. |
| 4 | Consistency and Standards | 2 | Marina's quote contradicts her plan; the choice stops at Finance, Pricing and FAQ. |
| 5 | Error Prevention | 3 | At 320 the WhatsApp button covers 26×16px of "As duas". |
| 6 | Recognition Rather Than Recall | 3 | Tour index only from 1024px; 3,201px mobile tour with no wayfinding. |
| 7 | Flexibility and Efficiency | 3 | Skip link, anchors, sticky CTA; no campaign preselect. |
| 8 | Aesthetic and Minimalist Design | 3 | Restrained; 10,720px desktop, ~15,800px phone. |
| 9 | Error Recovery | 3 | No forms; FAQ covers failed payment, read-only, export. |
| 10 | Help and Documentation | 3 | 13 ungrouped FAQ items; "só harmonização" at #10. |
| **Total** | | **29/40** | **Good** |

## Design Specificity Verdict

LLM: authored for Hofclin (switch recomposes the record and headings; checkable fictional data). Finance, the security list and the flat FAQ still read as category template.
Deterministic: CLI exit 0, 0 findings. Browser: home 9, HOF 8, 375 9, /odontologia 5, /harmonizacao 6; all nested-cards on documented wells/finance pair plus shape-assembled-illustration on the faceograma (false positives). One real straggler at 469px only ("continuar") in PracticeHero.astro:47 and FinalCta.astro:26. Owner-ignored: none.

## Priority Issues

**[P1] Marina's quote and calculator contradict her record**: odonto quote (QuoteMock) lists resina 26/36 + clareamento; plan is canal 16 + resinas 26/36 with 26 concluded 16/10; "both" quote also lacks canal. Calculator R$ 1.190 vs inputs giving ~R$ 1.145. Fix: build quote from plan; make calculator close. Command: polish.

**[P1] WhatsApp button covers the switch at 320 and content at 375**: fix by holding it back or raising its offset while the hero record is on screen. Command: adapt.

**[P2] Choice stops at Finance and FAQ**: Odonto state shows "Preenchimento labial" cost calc; FAQ keeps HOF-only question at #10. Fix: practice prop on CostCalcMock; data-show lift of the matching question. Command: clarify.

**[P2] Long phone page without wayfinding**: hero record 1,911px at 375, pricing at 10,272px, tour 3,201px. Fix: shorter dental list in "As duas" on phones; compact mobile tour index. Command: distill.

**[P3] FAQ 13 flat items; Odonto icon 0px at 320**: group FAQ; `.seg-icon { flex-shrink: 0 }`. Command: clarify.

## Persona Red Flags

- Jordan: English plan names; no migration FAQ (only if true).
- Riley: quote vs plan; calculator math; lip-filler calc in Odonto state.
- Casey: WhatsApp over switch; no thumb-zone CTA for ~6,000px.
- Solo HOF: H1 starts "Odontologia"; lot list hidden on phones (from 760px); dentista/secretária security row.

## Minor Observations

- Especialidades single state: ~96px air plus orphaned hairline above H2.
- "Ver preços", "Ler a página de Segurança" 24px tall.
- Choice not passed to specialty links or signup.

## Questions to Consider

- UTM preselect for HOF campaigns?
- A true human signal without testimonials?
- Is a 1,911px phone hero record still a hero?
