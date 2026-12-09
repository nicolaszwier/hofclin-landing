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
timestamp: 2026-12-09T15-07-07Z
slug: src-pages-index-astro
closed: true
---
Method: dual-agent (A: design review · B: detector + browser overlay)

## Design Health Score

| # | Heuristic | Score | Key Issue |
|---|-----------|-------|-----------|
| 1 | Visibility of System Status | 3 | Lower sections change with no visible sign of tailoring. |
| 2 | Match System / Real World | 4 | Real clinical vocabulary; "Insights", "iCal". |
| 3 | User Control and Freedom | 3 | Switch only in the hero; 440px auto-scroll on phones. |
| 4 | Consistency and Standards | 3 | Finance "Ver preços" lacks arrow; finance well uncropped; Odonto icon 0px at 320. |
| 5 | Error Prevention | 3 | Team coverage only "por clínica" in fine print. |
| 6 | Recognition Rather Than Recall | 3 | "Ver preços" shortcut helps; choice not echoed near pricing. |
| 7 | Flexibility and Efficiency | 2 | No ?pratica= deep link; no phone tour shortcut. |
| 8 | Aesthetic and Minimalist Design | 3 | 15,292px at 375; hero 2,645px. |
| 9 | Error Recovery | 3 | FAQ covers failed payment, read-only, export. |
| 10 | Help and Documentation | 3 | Missing user-count and data-migration answers. |
| **Total** | | **30/40** | **Good** |

## Design Specificity Verdict

LLM: hero, record and previews unmistakably Hofclin; all arithmetic checks out. Bottom third (security, plans, 14-item FAQ, dark band) is standard SaaS; Marina's record disappears where money starts.
Deterministic: CLI exit 0, 0 findings. Browser: home 9 / HOF 8 / Odonto 8 / 375 7 / 320 7, /odontologia 5, /harmonizacao 6; all false positives (nested-cards on documented wells and finance pair; shape-assembled-illustration on the faceograma). Owner-ignored: none.

## Priority Issues

**[P1] Switching objections unanswered (users, data migration)**: only "por clínica" in fine print (PricingSection.astro:109); no FAQ on bringing patients. Fix: truthful user policy on plan cards; truthful import FAQ (verify in odonto-api). Command: clarify.

**[P1] Phone page long, middle drags**: 15,292px at 375; pricing at 9,784px; hero 2,645px; Especialidades 1,023px text-only in "As duas"; tour 3,313px. Fix: fold part of the "As duas" record on phones; drop Especialidades in that state on phones; phone tour index or strip. Command: distill.

**[P2] Choice doesn't arrive from campaigns or echo lower**: fix ?pratica= preselect; quiet echo near pricing. Command: onboard.

**[P2] Especialidades H2 contradicts content**: "Cada mapa funciona sozinho" vs subtitle and columns about time. Fix: e.g. "O que acontece entre uma sessão e outra". Command: clarify.

**[P3] Polish**: finance "Ver preços" arrow (FinanceSection.astro:50); Odonto icon 0px at 320; odontograma meta orphan and missing condition; WhatsApp over tooth 28 at 320. Command: polish.

## Persona Red Flags

- Jordan: "HOF" never spelled out on phones; switch reach unstated; English plan terms.
- Riley: Carla Mendes varies per state; 15% vs 14.4% Dinheiro; impostos without tax line; HOF state quote without visible plan row; anamnese "há 8 meses" HOF procedure absent from record.
- Casey: 18.8 screens; 440px auto-scroll; 24px arrow links; no tour skip.
- Solo HOF: H1 "Odontologia" first; odontograma first in default; "nome e CNPJ" (faq.ts:55); "por clínica"; "a secretária".

## Minor Observations

- Default "As duas" is rightmost.
- Tour index stale in the 112px gap.
- Ink "Pro" chip in finance preview reads as a second highlight.
- Contrast holds; no horizontal overflow.

## Questions to Consider

- Why does every campaign visitor land on "As duas"?
- Hero record as the tour, with tabs?
- What would "As duas" lose without Especialidades?
- Pro card showing quote 0142 becoming a sale and installments?
