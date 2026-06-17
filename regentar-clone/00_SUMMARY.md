# Site Clone Summary — regentar.com.py

**Source:** https://regentar.com.py/
**Cloned:** 2026-06-16
**Pages extracted:** 1 (single-page application — all content on one URL)
**Sections documented:** 10

---

## What's Here

This folder contains the extracted content and structure from regentar.com.py.
Use these files to rebuild the site with your own design system.

### Files

- `site-structure.md` — Site map, navigation, section order, anchor IDs, tech stack
- `pages/home.md` — Full per-section content breakdown (the only page)
- `content/headlines.md` — All headlines across all sections
- `content/ctas.md` — All CTA buttons, links, and their destinations
- `content/forms.md` — Complete contact form documentation (fields, placeholders, validation)
- `content/services.md` — All service categories and rubro card content

*No testimonials.md, faq.md, or pricing.md — the site has none of these.*

---

## Key Observations

**Site purpose:** Regentar is a regulatory affairs consulting firm in Paraguay that handles product registration, facility licensing, and compliance on behalf of companies — across veterinary, human health, agriculture, environment, controlled substances, and trademark sectors.

**Primary CTA pattern:** Scroll-to-contact. The entire page builds credibility and then drops the visitor at a contact form. No mid-page conversion points.

**Tone of voice:** Formal and professional. Third-person address ("su empresa", "sus productos"). Emphasis on compliance, professionalism, and results.

---

## Content Gaps (Opportunities for the Rebuild)

- **No hero CTA.** The hero has copy but no button. A clear "Solicitar consulta" button in the hero would capture faster-moving visitors.
- **Service cards link nowhere.** The 6 rubro cards all point to `href="#"` — dead links. Each could expand into a detail page or modal with more depth.
- **No testimonials.** Zero social proof anywhere. A rebuild should add this.
- **No FAQ.** Regulatory consulting is complex. An FAQ section would reduce sales friction.
- **No about/team section.** The site mentions "equipo de expertos" but shows no people. A team section would build trust.
- **Thin methodology.** The "¿Cómo trabajamos?" section is copy-only. A visual timeline or process diagram would be stronger.
- **No case studies or results.** No proof of outcomes — just claims.

---

## Content Strengths (Keep in the Rebuild)

- The 6-rubro card structure clearly communicates service scope across industries — keep this pattern.
- Regulatory entity names (SENACSA, DINAVISA, etc.) are specific and trust-building — keep them visible and prominent.
- The 5-step process list is simple and reassuring — keep it, maybe visualize it better.
- Contact section splits form (left) and contact details (right) — clean layout worth replicating.

---

## Extraction Issues

- **Form fields not rendered in initial fetch** — Ninja Forms renders via JavaScript, so the contact form was invisible to a standard WebFetch. Retrieved form field definitions from the embedded Ninja Forms JSON config in the page source via `curl`.
- **No subpages** — The site is 100% single-page. All "pages" in the nav are anchor links.
- **WhatsApp pre-fill typo in source:** "¡!Hola! REGENTAR" has a double punctuation mark — flag for correction in the rebuild.
- **Grammar issues in source copy:** "¿Esta interesado…" (should be "¿Estás interesado…") and "Optenemos" (should be "Obtenemos") — correct these in the rebuild.

---

## Use Notes

The content in these files is the SOURCE site's words. Use them as:
- Reference for what the client expects to see
- Starting point for new copy (paraphrase and improve, don't verbatim-copy)
- Structural template for section order

**Remember:** Don't inherit the styling. Fonts, colors, shadows, and layout choices from the source are being replaced. Only the content and structure transfer over.
