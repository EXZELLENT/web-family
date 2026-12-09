# Exzellent Gruppe web family

Shared base for exzellentgruppe.de, zellingo.com and rrrgruppe.de (and their subdomains).
Spec: https://claude.ai/artifact/1rQBk8wyij4QMfCviStxtp

- `tokens/family.css` — the shared skeleton: spacing, type scale, grid, focus, reduced motion.
- `tokens/<brand>.css` — one brand's colours and display face.
- `content/footer.json` — footer words (DE/EN) and the sister-site links every footer carries.

Each site copies these into `src/family/` (run `npm run sync:family` in the site repo). Change them here first.

## Rules for every site
- One family, three temperaments: same grid, scale and footer; own colour, display type and motion.
- German and English on every page. WCAG 2.2 AA. Motion stops under prefers-reduced-motion.
- No pill labels over headings, no rows of identical cards, no marquees, no gradient blobs, no stock "team laughing" photos.
- Fonts self-hosted via @fontsource (no Google Fonts hotlinks). Text face: Hanken Grotesk everywhere.
- Never invent facts: no fake numbers, partners, missions, testimonials or legal details. Mark gaps as TODO for the owner.
