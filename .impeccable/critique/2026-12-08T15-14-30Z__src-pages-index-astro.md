---
target: home page
total_score: 29
max_score: 40
na_heuristics: 
p0_count: 0
p1_count: 2
target_identity: "file:/Users/nicolaszwierzykowski/Documents/Source/hofclin-landing/src/pages/index.astro"
target_fingerprint: "sha256:c3c72a6bde8e0f907f9d053e4cc83d6ddbba88d2888ccf6951433059e32d3637"
target_path: /Users/nicolaszwierzykowski/Documents/Source/hofclin-landing/src/pages/index.astro
timestamp: 2026-12-08T15-14-30Z
slug: src-pages-index-astro
closed: true
---
Method: dual-agent (A: design review · B: detector + browser overlay)

## Design Health Score

| # | Heuristic | Score | Key Issue |
|---|-----------|-------|-----------|
| 1 | Visibility of System Status | 2 | At 1440×900, choosing a segment visibly changes only the subtitle (above the switch) and one record chip. The fold-away happens below the fold. On mobile only the subtitle changes. |
| 2 | Match System / Real World | 4 | Fluent clinical vocabulary: FDI numbering, condição vs tratamento, lote, reconstituição, taxa da maquininha. "Insights" and "iCal" in the Standard plan are the only slips. |
| 3 | User Control and Freedom | 3 | The switch is reversible and works without JS. There are no traps. |
| 4 | Consistency and Standards | 2 | Drift from DESIGN.md: a WhatsApp-green dot inside QuoteMock, the guarantee strip puts icons above titles, Specialties previews float instead of sitting in wells, finance flow tags look like ghost buttons, and a 10px chip sits off the type ramp. |
| 5 | Error Prevention | 3 | Fine print is strong. But "por clínica" is buried mid-paragraph and no seat limit is ever stated. |
| 6 | Recognition Rather Than Recall | 3 | The visitor has to remember their choice while scrolling, because nothing below the hero reflects it. |
| 7 | Flexibility and Efficiency | 3 | Nav anchors and tour jump links help scanners. Mobile has no persistent CTA. |
| 8 | Aesthetic and Minimalist Design | 3 | Restrained and warm. Specialties repeats what the record just showed. The mobile page is about 15,400px long. |
| 9 | Error Recovery | 3 | No forms. A wrong plan choice is recoverable ("Escolha o plano depois"), and read-only at the end of the Trial is explained. |
| 10 | Help and Documentation | 3 | 13-item FAQ, WhatsApp link and bubble, and a link to /seguranca. |
| **Total** | | **29/40** | **Good** |

## Design Specificity Verdict

**LLM assessment:** The content is specific to the product, but below the hero the composition is a SaaS template.

The record, with FDI teeth, faces O/M, units per region and lot/expiry per product, belongs to Hofclin and nobody else. The fictional data holds together across five previews: 42 U total, lot TB-48213 everywhere, 14 U planned and 12 U applied.

From Specialties down, though, the page runs the standard sequence: H2 + subtitle → diptych → sticky feature tour → finance split → two price cards + guarantee strip → FAQ → dark CTA band. Swap the mocks and another B2B tool could ship it. The page's one idea of its own, the practice switch, stops at the hero.

Direction contract: no eyebrows, crimson only on Trial CTAs and left-aligned sections are all honoured. The first viewport misses its target: the record panes start at about y 800, not the contracted y 620.

**Deterministic scan:**
- **CLI:** exit 0, with 1 advisory finding, `design-system-font-size`. The `text-[10px]` "Pré-cadastro" chip at `src/components/mockups/AgendaMock.astro:52` is off the documented 11px chip size. This is real drift.
- **Browser overlay:** 10 findings on home desktop, 8 on /odontologia, 9 on /harmonizacao-orofacial, 11 on home mobile.
  - **`nested-cards` (6, 4 and 5 per page): false positives.** They are the documented Preview Wells (DESIGN.md:387).
  - **Real:**
    - `text-overflow` on mobile: "Versão 3 · vale para odontologia e harmonização" is clipped by about 19px at the record edge (`src/components/record/Dotted.astro` makes each part `nowrap`; data at `src/content/sample-patient.ts:64`).
    - `line-length`: about 110 characters per line in the pricing fine print (`src/components/PricingSection.astro:102`).
  - **Low severity:** `unbalanced-heading` on FAQ h3s and `straggler` on the footer blurb and the Pro tagline.
- **Agreement:** the detector's mobile text-overflow and the design review's mobile record clipping are the same defect family. The detector caught the 10px chip, which the design review missed. The design review caught things the detector can't see: off-screen payoff, adjective copy, CTA gaps, and the solo practitioner being addressed as a team.

## Overall Impression

The hero promises "tell us what you do and the record becomes yours". Then it shows the result below the fold, puts the CTA between the question and its answer, and forgets the choice one section later. The product truth on the page is excellent; the staging of it isn't. The biggest opportunity is making the switch land in view and carry it down the page.

## What's Working

1. **One fictional patient as the proof.** Marina's record agrees with itself everywhere: history, treatment sessions, application mock, and a quote that mixes toxin with resin restorations. With no testimonials allowed, this mechanism-as-proof is the right bet, and it's done well.
2. **The switch is well engineered.** It uses native fieldset/radios and `:has()`, needs no JS, has no layout shift (subtitles share one grid cell), supports arrow keys, and has a visible focus ring.
3. **Pricing candour.** Price, renewal, Trial end, the read-only consequence, refund and cancellation all sit together. "Escolha o plano depois" removes plan-choice anxiety, and the ghost vs primary CTAs are honest.

## Priority Issues

**[P1] The signature interaction's payoff is off-screen, and the CTA sits between cause and effect**
- **Why it matters:** the brief's memorable moment, the other map folding away, happens out of sight for most visitors. The page's one differentiator reads as a decorative toggle. The H1 doesn't respond either.
- **Fix:**
  - Reorder the hero to H1 → subtitle → CTA + reassurance → switch, with the switch sitting on the record seam.
  - Cut the band padding and the negative margin (`src/components/home/PracticeHero.astro:18`, `md:pb-[248px]`, and `:62`, `md:-mt-[208px]`) so both pane titles and the top of both maps land in the first 900px.
  - Shorten the mobile subtitles; the "both" subtitle is 6 lines at 375px.
- **Command:** /impeccable layout

**[P1] Mobile has no Trial CTA for about 9,000px, and the WhatsApp button covers content**
- **Why it matters:**
  - The nav CTA is `hidden lg:flex` (`src/components/Nav.astro:37`).
  - After the hero, the next Trial button is the finance "Testar o Pro grátis".
  - The 56px floating button sits over finance bullets, pricing checks and record chips.
  - A distracted phone visitor never has a start button within reach.
- **Fix:** add a compact "Testar grátis" pill beside the hamburger below `lg`, a CTA or arrow-link closing Specialties and the tour, and bottom padding on content so the floating button never covers text.
- **Command:** /impeccable adapt

**[P2] The record breaks on mobile**
- **Why it matters:** clipped chips and text in the hero proof make the product look broken exactly where it should look most credible.
- **Fix:**
  - Add `grid-template-columns: minmax(0,1fr)` to `.rec-pane-body` (`src/components/record/PatientRecord.astro:169`); the pane body is 300px in a 277px box.
  - Let `Dotted` wrap long parts.
  - Make pill tags `nowrap`.
  - In the "As duas" state on mobile, cap the history at 3 rows; the record is 2,134px tall.
- **Command:** /impeccable adapt

**[P2] Security copy breaks the voice where trust is decided**
- **Why it matters:** `src/components/home/SecuritySection.astro:17-18` says "Vários backups por dia" and "Valorizamos muito a segurança dos dados…". That is adjective-not-mechanism copy, which PRODUCT.md rules out, and it sits where a clinic owner is most anxious. The FAQ already has the specific version: every 6 hours, kept 90 days. Separately, the footer's company email is a personal Gmail address (`src/config/site.ts:22`), which undercuts trust for a product holding patient records.
- **Fix:** replace the card with the FAQ's mechanism ("Backup automático a cada 6 horas, guardado por 90 dias", plus "imutável" if /seguranca states it). Use a domain address in the footer.
- **Command:** /impeccable clarify

**[P2] The personalisation stops at the hero, and Specialties is redundant**
- **Why it matters:** the `:has()` scope is the hero section only. A solo HOF practitioner who picks "Harmonização" then gets:
  - a Specialties section that opens with Odontologia,
  - a tour H2 about "recepção e o dentista",
  - a final CTA that says "convide a equipe".

  Specialties also re-explains what the record just showed ("cada mapa funciona sozinho").
- **Fix, either of:**
  - (a) Lift `data-practice-root` to `<main>` so Specialties reorders and the final headline follows the choice.
  - (b) Cut Specialties and move its two "Conheça…" links under the record, as `PageHero.astro:47-50` already does.

  Add one line saying it works for a professional working alone.
- **Command:** /impeccable distill

## Persona Red Flags

**Jordan (first-timer):**
- Clicks "Odontologia" and sees a paragraph change above the control plus one chip swap, and concludes nothing happened.
- The H1 still says "Odontologia e harmonização".
- "Insights", "iCal" and the "Prontuário" history chip go unexplained.

**Riley (stress tester):**
- "Você só paga se decidir continuar" omits the read-only consequence.
- How many dentists does R$ 149,99 cover? The page never says.
- "Vários backups por dia" vs the FAQ's 6h/90d.
- The odontograma meta "1 concluído · 2 planejados" (`PatientRecord.astro:62`) disagrees with the list.
- The history omits the canal sessions shown in TreatmentSessionsMock.

**Casey (mobile):**
- Switch result off-screen.
- No CTA for about 9,000px.
- Floating button covers text.
- Chips clipped at the record edge, and pill tags wrap inside their pills.
- Visible "HOF" vs `aria-label="Harmonização"` fails WCAG 2.5.3 label-in-name for voice control (`PracticeHero.astro:44`).

**Solo HOF practitioner (PRODUCT.md):**
- Default is "As duas" and the H1 leads with Odontologia.
- After choosing HOF, Specialties still leads with Odontologia.
- The tour speaks to a reception and dentists, and the final CTA assumes a team. Nothing after the hero says it works for one person.

## Minor Observations

- 10px "Pré-cadastro" chip (`AgendaMock.astro:52`) should be 11px.
- QuoteMock green dot (`#25d366`, `QuoteMock.astro:47`) is forbidden in previews by DESIGN.md:455.
- The guarantee strip is a 4-up icon-over-title row (`PricingSection.astro:93-97`). DESIGN.md wants icons inline beside the term.
- Finance flow tags (`FinanceSection.astro:34`) are styled like ghost buttons but aren't pressable.
- Pricing fine print runs about 110 characters per line; it needs `max-w-[65ch]`.
- Footer blurb leaves "financeiro." alone on its last line. FAQ h3s wrap unbalanced. The Pro tagline leaves a straggler on mobile.
- `aria-live="polite"` on swapped subtitles announces a whole paragraph, or nothing.
- The Pro card has a large dead gap above its pinned CTA. The finance chain wraps into two rows on mobile.
- "10 dias para testar com os seus pacientes" can read as testing *on* patients.
- Stale "view transition" comment at `PracticeHero.astro:8-9`. DESIGN.md:258/320 describe CTA labels and a reassurance line the code doesn't use.

## Questions to Consider

- If the switch is the signature, why does the CTA stand between the question and its answer?
- Should the H1 answer the choice? An odonto-only clinic that picks "Odontologia" still reads a headline that's half about a specialty it doesn't do.
- What does Specialties say that the record didn't just show?
- Should the choice follow the visitor all the way down, to section order, tour copy and the final CTA? Or is a hero-only personalisation a promise the page doesn't keep?
