---
target: home page
total_score: 30
max_score: 40
na_heuristics: 
p0_count: 0
p1_count: 2
target_identity: "file:/Users/nicolaszwierzykowski/Documents/Source/hofclin-landing/src/pages/index.astro"
target_fingerprint: "sha256:cf541709ec733592d1328cb1a6a75afd66623caf7f4945474289e348118736b6"
target_path: /Users/nicolaszwierzykowski/Documents/Source/hofclin-landing/src/pages/index.astro
timestamp: 2026-12-09T15-37-54Z
slug: src-pages-index-astro
---
Method: dual-agent (A: design review · B: detector + browser overlay)

## Design Health Score

| # | Heuristic | Score | Key Issue |
|---|-----------|-------|-----------|
| 1 | Visibility of System Status | 3 | 440px phone auto-scroll without a cue. |
| 2 | Match System / Real World | 4 | Exceptional vocabulary; "Insights", vague "Prontuário" chip. |
| 3 | User Control and Freedom | 3 | Auto-scroll moves H1 and CTA off screen. |
| 4 | Consistency and Standards | 3 | Odonto icon 0px at 320; "Harmonização"/"Harmonização orofacial"/"HOF". |
| 5 | Error Prevention | 3 | Hero/final CTAs don't say which Trial plan. |
| 6 | Recognition Rather Than Recall | 3 | 15 ungrouped FAQ rows; no body route to specialty pages on phones in As duas. |
| 7 | Flexibility and Efficiency | 2 | No phone section shortcuts; choice not passed to signup. |
| 8 | Aesthetic and Minimalist Design | 3 | Finance dense; ~110-word fine print. |
| 9 | Error Recovery | 3 | FAQ recovery answers clear. |
| 10 | Help and Documentation | 3 | "fale com a gente" not linked. |
| **Total** | | **30/40** | **Good** |

## Design Specificity Verdict

LLM: authored through hero, record and two sections; generic from Segurança down. Slips: odontograma fills whole teeth despite "por dente e face"; finance well uncropped. All arithmetic checks out.
Deterministic: CLI exit 0, 0 findings. Browser: home 10 / HOF 9 / Odonto 9 / 375 7 / 320 7, /odontologia 6, /harmonizacao 7. Real: line-length on #precos fine print (~85 chars on 2 of 9 lines at desktop). False positives: nested-cards on documented wells and finance pair; shape-assembled-illustration on the faceograma. Owner-ignored: none.

## Priority Issues

**[P1] Import reassurance buried**: FAQ row 4 of 15. Fix: "Já usa outro sistema? A gente importa seus pacientes" + WhatsApp link in pricing strip and final CTA; raise FAQ item. Command: clarify.

**[P1] Phone record heavy**: "As duas" record 2,128px at 375 (2.6 screens vs DESIGN.md "near two"); page 14,446 (375) / 15,862 (320); pricing 10.7 / 15 screens. Suggested: drop product list and dose rows on phones in As duas (trade-off: reverses part of the layout round). Command: distill.

**[P2] Solo HOF half-served**: H1 "Odontologia" first in HOF state; Segurança dentista/secretária row; "nome e CNPJ" (faq.ts:55). Fix: HOF security row; "CNPJ ou CPF" if true. Command: clarify.

**[P2] FAQ overload, unlinked contact, wide fine print**: group FAQ; link "fale com a gente"; fine print ~62ch. Command: layout.

**[P3] Data and detail slips**: "qui., 16 de outubro" Thursday only in 2025 (© 2026); quote has HOF items absent from 04/09 plan row; Odonto icon 0px at 320; finance well uncropped; no tooth faces. Command: polish.

## Persona Red Flags

- Jordan: CTA plan unstated; "HOF" not spelled out on phones; "Prontuário" chip.
- Riley: weekday; quote vs plan row; 15% vs 14.4%; unlinked contact.
- Casey: auto-scroll hides CTA; WhatsApp over text; pricing 11–15 screens.
- Solo HOF: H1 and default odontograma first; staff copy; CNPJ.

## Minor Observations

- HOF subtitle short last line at 1440.
- Especialidades link arrow drifts at 320.
- Footer "Preferências de cookies" 32px.
- Finance never states Pro price.
- Clean structure; no overflow.

## Questions to Consider

- HOF-state H1 keeping "mesmo prontuário"?
- Carry the choice into signup?
- Three-step "Como começar" above pricing?
