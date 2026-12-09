---
target: home page
total_score: 28
max_score: 40
na_heuristics: 
p0_count: 0
p1_count: 2
target_identity: "file:/Users/nicolaszwierzykowski/Documents/Source/hofclin-landing/src/pages/index.astro"
target_fingerprint: "sha256:c48c62a0cb105f571db6b6ea8ff2e563dec8e2a73b301514b0b7999447c54596"
target_path: /Users/nicolaszwierzykowski/Documents/Source/hofclin-landing/src/pages/index.astro
timestamp: 2026-12-08T18-40-57Z
slug: src-pages-index-astro
closed: true
---
Method: dual-agent (A: design review · B: detector + browser overlay)

## Design Health Score

| # | Heuristic | Score | Key Issue |
|---|-----------|-------|-----------|
| 1 | Visibility of System Status | 2 | Desktop now recomposes in view (panes at y 749) and a status line is announced. On phones the panes start at y 853, so a tap visibly changes only the subtitle and one chip. At 320×640 the switch itself sits at the fold. |
| 2 | Match System / Real World | 3 | Clinical vocabulary is excellent. At pricing it slips: "Insights", "iCal", English plan names. |
| 3 | User Control and Freedom | 3 | Native radios, reversible, no JS needed. |
| 4 | Consistency and Standards | 2 | Marina's fictional data contradicts itself across previews. In the HOF state, the content below the headings still assumes a dental team. Two different "Pro" badges. |
| 5 | Error Prevention | 3 | Strong fine print. "por clínica" is buried and no seat limit is stated. |
| 6 | Recognition Rather Than Recall | 3 | The choice carries into 3 sections, but nothing echoes the visitor's pick back to them. |
| 7 | Flexibility and Efficiency | 3 | Nav anchors, tour index, sticky mobile Trial CTA. |
| 8 | Aesthetic and Minimalist Design | 3 | Restrained. The same three HOF claims appear three times in a row. The mobile page is about 16,000px. |
| 9 | Error Recovery | 3 | No forms. Plan choice is recoverable and read-only is explained. |
| 10 | Help and Documentation | 3 | 13-item FAQ, three WhatsApp entry points, /seguranca. |
| **Total** | | **28/40** | **Good** |

## Design Specificity Verdict

**LLM assessment:** the hero, record and every preview are specific to Hofclin. The structure from the tour down is still a standard SaaS sequence. The direction contract is honoured: no eyebrows, no icon tiles, crimson only on Trial CTAs, previews in wells, and the first viewport on target at 1440. The switch now reaches Especialidades, the tour H2 and the final CTA H2. But in the HOF state the copy and previews under those headings still describe a dental team.

**Deterministic scan:**
- **CLI:** exit 0, 0 findings. The first run had 1 (the 10px chip).
- **Browser:** findings by page: home 9, /odontologia 5, /harmonizacao 6, mobile 9, HOF state 8. All are `nested-cards` (the documented preview wells and the finance pair) plus one `shape-assembled-illustration` banner (the faceograma SVG, a documented product chart). All are false positives.
- **Real findings from the first run are gone:** the mobile text-overflow, the pricing line length, and the wrap findings.
- **Owner-ignored findings:** none matched.

## Overall Impression

The desktop hero now delivers its moment. Mobile doesn't yet, and mobile is where paid social lands. Pushing the choice down the page raised the bar: once the page says "this is for you", the HOF state's dental-team content and the fictional data's date clashes become noticeable.

## What's Working

1. One fictional patient as the proof, with doses that add up and lot numbers that match.
2. A well-built switch: native radios, `:has()`, arrow keys, focus ring, an sr-only status line, no layout shift. On desktop the result shows in view.
3. An honest offer: price, renewal, Trial end, refund and cancellation sit together. The guarantee strip and fine print are the page's strongest trust moment.

## Priority Issues

**[P1] The signature payoff is still off-screen on phones**
- **Why:** at 375×812 the panes start at y 853, and at 320×640 the switch sits at the fold. Paid social traffic is mostly mobile.
- **Fix:**
  - Below 640px, after a change, scroll the record into view under the nav (skip it under reduced motion).
  - Cut the mobile subtitles to 3 lines or fewer.
  - Consider trimming the band's bottom padding.
- **Command:** /impeccable adapt

**[P1] The HOF state promises "for you", then shows a dentist's day**
- **Why:** under the switched headings the page still shows "cada dentista" (`FeatureTour.astro:26`), a dental-first agenda and quote (`AgendaMock.astro:19`, `QuoteMock.astro:12-13`), "a secretária" in security, and an FAQ with no HOF-only question.
- **Fix:**
  - `data-show` variants of the quote and agenda previews.
  - "cada profissional".
  - A HOF variant of the tour subtitle.
  - Add "Serve para quem faz só harmonização?" to `homeFaq`.
- **Command:** /impeccable clarify

**[P2] Marina's data contradicts itself**
- **Why:** this page persuades through precision, and three facts disagree:
  - The agenda on 16/10 shows her avaliação, while the history puts it on 04/09.
  - The anamnese is signed on 16/10, while the history says Versão 3 was signed on 04/09.
  - Tooth 16 is drawn as planned while the list says it is in progress.
- **Fix:** align every preview to one timeline, and add an in-progress tooth state with its own legend swatch.
- **Command:** /impeccable polish

**[P2] The phone history cap drops the shared-record row (introduced in the adapt pass)**
- **Why:** `nth-child(n+4)` hides the 04/09 anamnese row, "vale para odontologia e harmonização", which is the one proof of a single record in the "As duas" state.
- **Fix:** keep the shared row and hide an older single-specialty row instead.
- **Command:** /impeccable adapt

**[P2] Especialidades repeats the record**
- **Why:**
  - In single states, the H2, subtitle and points restate the hero subtitle under a record that already shows the same thing.
  - In "As duas", it re-shows both maps.
  - On mobile that's about 1,200–2,100px spent on what the visitor already has.
- **Fix:** keep the previews (they add sessions over time and planned vs applied) and replace the checklist with what only this section can say.
- **Command:** /impeccable distill

## Persona Red Flags

**Jordan:**
- Meets the CTA before learning what the product holds.
- "Insights" and "iCal" go unexplained.
- Never learns the cost with 3 dentists.

**Riley:**
- Finds the date, anamnese and tooth-16 contradictions.
- Finds two "Pro" badges: an ink chip in finance and Sand Wash "Com financeiro" in pricing.
- In the HOF state, finds copy that still addresses a team.

**Casey:**
- The payoff is off-screen and the page is about 16,000px.
- The WhatsApp button covers the right edge of content at 320/375.
- FAQ tap areas are 24px tall, because the padding is on `<details>`, not `<summary>` (`FaqSection.astro:48-49`).

**Solo HOF practitioner:**
- The hero, record and Especialidades fit.
- The tour, quote, security and highlighted Pro plan read as "a dental clinic that also does HOF".

## Minor Observations

- The Especialidades "As duas" H2 is tautological.
- "Prontuário de harmonização orofacial, ponto a ponto" breaks into 4 lines at 375.
- The 85% white nav turns muddy grey over the ink final band.
- With the mobile menu open, two crimson CTAs show at once, and the trigger's aria-label stays "Abrir menu".
- Footer links are 20px tall and the bubble's close button is 28px.
- The tour index's active vs inactive contrast is subtle.
- The footer company address is in raw registry capitals without accents (`site.ts:21`).

## Questions to Consider

- Why does the CTA still sit between the question and its answer on phones?
- Should the choice travel into signup (`?practice=hof`)?
- In a single state, should Especialidades shrink to one cross-link line?
- With no testimonials allowed, should cost-with-a-team move to the top of the FAQ?
