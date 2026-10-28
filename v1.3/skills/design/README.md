# design/

Visual-design skills imported from [UI UX Pro Max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill)
(MIT, commit `28b3b8d` — see [`LICENSE`](./LICENSE)). Each `SKILL.md` has a v1.3 Pack Contract
block added after its title; the rest is upstream content.

| Skill | Use When |
|-------|----------|
| [`ui-ux-pro-max`](./ui-ux-pro-max/SKILL.md) | Visual direction for a new page/product or redesign — style, palette, typography, motion, stack guidance (needs Python 3) |
| [`ui-styling`](./ui-styling/SKILL.md) | Building UI with shadcn/ui + Tailwind |
| [`design-system`](./design-system/SKILL.md) | Design tokens, CSS variables, scales, component specs |
| [`design`](./design/SKILL.md) | Router for brand/marketing visuals — logo, CIP, icons, social images, banners, slides |
| [`brand`](./brand/SKILL.md) | Brand voice, visual identity, brand compliance |
| [`banner-design`](./banner-design/SKILL.md) | Banners for social, ads, website heroes, print |
| [`slides`](./slides/SKILL.md) | HTML presentations with Chart.js |

Routing with the rest of the pack is in `RULES.md` Skill Selection Rule 8: product UI goes
`ui-ux-pro-max` → `ui-styling` (or the project's stack) → `frontend-ux-engineering`.

Skills here reference siblings by relative path (`../brand/scripts/…`,
`../design-system/scripts/…`), so keep all seven together in this bucket.

To update from upstream, re-copy `.claude/skills/*` from the upstream repo and re-add the
Pack Contract block to each `SKILL.md`.
