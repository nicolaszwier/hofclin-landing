---
target: home page
total_score: 30
max_score: 40
na_heuristics: 
p0_count: 0
p1_count: 0
target_identity: "file:/Users/nicolaszwierzykowski/Documents/Source/hofclin-landing/src/pages/index.astro"
target_fingerprint: "sha256:c48c62a0cb105f571db6b6ea8ff2e563dec8e2a73b301514b0b7999447c54596"
target_path: /Users/nicolaszwierzykowski/Documents/Source/hofclin-landing/src/pages/index.astro
timestamp: 2026-12-09T13-14-23Z
slug: src-pages-index-astro
closed: true
---
Method: dual-agent (A: design review · B: detector + browser overlay)

## Design Health Score

| # | Heuristic | Score | Key Issue |
|---|-----------|-------|-----------|
| 1 | Visibility of System Status | 3 | Phone auto-scroll jumps ~450px past the new subtitle; nothing says later sections changed. |
| 2 | Match System / Real World | 4 | Excellent vocabulary; nits "Insights", "iCal". |
| 3 | User Control and Freedom | 3 | Choice reversible only from the hero (1,911px record at 375). |
| 4 | Consistency and Standards | 3 | Previews now agree; Finance and FAQ ignore the choice; Odonto icon 0px at 320. |
| 5 | Error Prevention | 3 | WhatsApp steps aside; generic CTA silently starts a Pro trial. |
| 6 | Recognition Rather Than Recall | 3 | Sticky tour index works on desktop; pricing deep. |
| 7 | Flexibility and Efficiency | 2 | No ?pratica= deep link; choice not carried to specialty pages or signup. |
| 8 | Aesthetic and Minimalist Design | 3 | 10,773px desktop, 15,858px at 375, 17,426px at 320. |
| 9 | Error Recovery | 3 | Read-only, failed payment, cancellation explained. |
| 10 | Help and Documentation | 3 | 13 ungrouped FAQ items; no data-import answer. |
| **Total** | | **30/40** | **Good** |

## Design Specificity Verdict

LLM: unmistakably Hofclin; fictional data now checks out (44 vs 42 U, quotes 5.700/1.700/4.000, finance 3.480, calc R$ 976,66). Generic spots: final band sparkle, finance checklist.
Deterministic: CLI exit 0, 0 findings. Browser: home 9, HOF 8, 375 9, 320 9, /odontologia 5, /harmonizacao 6; all false positives (nested-cards on documented wells and finance pair, shape-assembled-illustration on the faceograma). Owner-ignored: none.

## Priority Issues

**[P2] Quote dates contradict the agenda**: "Válido até 04/10" + "há 3 horas" vs agenda today 16/10; HOF items already applied. Fix: accepted stamp (e.g. "Aceito em 05/09") if the app has one. Command: polish.

**[P2] HOF traceability hidden in default record**: faceograma lot/expiry list only from 760px pane (PatientRecord.astro:176); header "Planejado e aplicado" not shown by chart. Fix: compact lot/expiry row in "As duas" or parity; relabel. Command: layout.

**[P2] Choice stops at Finance and FAQ**: calc always "Preenchimento labial"; HOF-only FAQ #10. Fix: calc practice variant; per-state FAQ order. Command: clarify.

**[P2] Long phone page, deep price**: record 1,911px at 375; 27 screens at 320; pricing ~12.7 screens. Fix: crop history in a well; "Ver preços" link near hero. Command: distill.

**[P3] Small-phone defects**: Odonto icon 0px at 320 (shrink-0 on .seg-icon); WhatsApp covers non-tappable preview values. Command: adapt.

## Persona Red Flags

- Jordan: switch reach unstated; English plan terms; CTA opens a Pro trial unannounced.
- Riley: expired-but-viewed quote; formula has impostos but no tax line; 49/36/15 split vs 49.4/36.2/14.4.
- Casey: ~450px jump per change; inline links 22–24px.
- Solo HOF: H1 leads "Odontologia"; FAQ "nome e CNPJ" (faq.ts:44); "por clínica", "cada profissional".

## Minor Observations

- 320 odontograma meta orphans "planejado".
- Finance previews not cropped on phones.
- Odonto final CTA undersells the trial.
- Contrast passes (5.4–6.4:1); switch track border 1.58:1 acceptable.

## Questions to Consider

- Should the H1 yield to the choice in HOF state?
- ?pratica=hof preselect and carry the choice into signup?
- Crop the record in a well like every other preview?
