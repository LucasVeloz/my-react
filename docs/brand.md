# Brand and design system: "Girassol" (sunflower)

Status: approved by the owner on 2026-12-11. Applies to every project of the owner: lucasveloz.com, Musicenter, GoaloZ, my-react and any new one. This is the single entry point; details live in the linked specs. Start every UI task by reading this file.

Canonical copy: `hub/brand/BRAND.md` (`/Users/lucasveloz/LucasVeloz/hub/brand/BRAND.md`). Edit only here, then run `hub/scripts/sync.sh` to propagate to each project's `docs/brand.md` (a managed file; see `hub/docs/04-adoption-plan.md` §Brand). The root `/Users/lucasveloz/LucasVeloz/BRAND.md` keeps the full text for now (other agents read it) but starts with a pointer note to this file; do not edit the root copy, edit here and mirror to the root copy until it is deleted. Never edit a project copy directly.

## 0. Approved look (source of truth)

What the owner approved is the **amarelo with sunflower petals and seed texture**, exactly as drawn in `lucasveloz.com/docs/mockup-v5-amarelo.html` and `musicenter/docs/mockup-musicenter-{home,metronome,fretboard}.html`: mustard fill, the 21-petal ring in the hero, petal rules, petal badges and bullets, and the seed-head spiral on the fill surface. If a spec and a mockup disagree, the mockup wins. Never ship a plain yellow version without the petals and seeds.

## 1. The decision (do not reopen)

| Topic | Decision |
|---|---|
| Idea | Clean, editorial, commercial, "fashion/gallery" look with a warm sunflower accent. References: Apple (clarity), Jacquemus, Maju Trindade, Bruno Guitars (spec rows, textures). |
| Variant | **Amarelo (sunflower mustard)**. Green ("verde") is archived, not used. |
| Colour rule | **60-30-10**: 60% paper, 30% stone/ink, **10% mustard fill**. Colour appears only in the 10%. |
| Photography | **None for now.** No photo slots, no empty frames. (B&W low-key photos are a possible future option, not a requirement.) |
| Texture | Sunflower seed-head spiral (phyllotaxis), only on the single 10% surface (hero/fill tile/band). Never inside tool screens. |
| Theme | **Follows the system by default**, plus a visible **System / Light / Dark** switch; the choice persists locally; no flash on load; a no-JS `prefers-color-scheme` fallback. |
| Font | **Geist** (variable, one file, weight 800 for display with tracking -0.045 to -0.055em). No second family. |
| Shape | Soft radii (10 / 18 / 28 / pill), **no shadows**, hairlines instead. Glass header. |
| Motifs | Petal ring (hero), petal rule (section top line), petal badge (tile arrow), petal bullets (status). Sparingly. |
| Tools first | Inside a tool (metronome, fretboard, app screens) there is no texture, no petals, no photo; controls are at least 48 px; state is never colour-only (shape too). |

## 2. Tokens (amarelo)

Names are generic so one stylesheet works for any variant: `--paper --stone --line --ink --muted --fill --fill-2 --on-fill --accent-text --focus --petal --seed --dot-ring`. (Musicenter prefixes them `--c-`.)

| Token | Light | Dark |
|---|---|---|
| paper (60%) | `#F7F3EA` | `#15130E` |
| stone | `#EFE8DA` | `#1F1C15` |
| line | `#DFD6C4` | `#302B21` |
| ink | `#1C1A15` | `#F0EADB` |
| muted | `#6A6353` | `#ABA28D` |
| fill (10%) | `#E2A72E` | `#E3B341` |
| fill-2 (hover) | `#D39A20` | `#EDC35A` |
| on-fill | `#1C1A15` | `#15130E` |
| accent-text, focus | `#1C1A15` (ink) | `#E3B341` |
| petal (decorative) | `#F0D99C` | `#3A2F15` |
| seed | `rgba(28,26,21,.72)` | `#E3B341` |
| dot-ring | `#1C1A15` | transparent |

**Hard constraint:** mustard on light paper is only 1.93:1. In light mode mustard is **only a fill with ink on top** (8.11:1); links, focus rings and small icons use **ink**, never mustard. In dark mode mustard on the dark base is 9.54:1 and may be text. Always run the contrast test (pairs in `musicenter/src/ui/contrast-pairs.ts`).

Semantic colours (success/error/warning, data series) are separate from the brand: keep them where meaning depends on it, tune hue/saturation to sit with the warm palette, and always pair with an icon or label.

## 3. Where the full specs are

- Musicenter: `musicenter/docs/specs/design-system-v2.md` (components, tool screens, motion, a11y, budgets), mockups `musicenter/docs/mockup-musicenter-{home,metronome,fretboard}.html`, variant files `musicenter/src/ui/variants/amarelo.css`.
- lucasveloz.com: `lucasveloz.com/docs/06-v5-variants.md`, `docs/mockup-v5-amarelo.html` (petal ring path, seed texture, spec rows).
- GoaloZ: `GoaloZ/docs/13-brand-sync.md` (rebrand plan, new sunflower logo).

## 4. Logo / mark (global)

**One global mark for every product (owner decision, 2026-12-11):** the lucasveloz.com v5 sunflower **ring: 21 lens-shaped petals around an OPEN centre of loose seed dots (no dark disc; owner decision, final)** (source: `lucasveloz.com/src/components/PetalRing.astro` and `docs/mockup-v5-amarelo.html`). It is the brand of the owner, not of one product, so GoaloZ, Musicenter, lucasveloz.com and future projects all use the same mark; products are told apart by their wordmark (live Geist 800 text), not by a different symbol. Earlier ideas (Musicenter's 12-petal flower, GoaloZ's half-sunflower "Rising") are archived.

- **One geometry everywhere (owner decision, 2026-12-13):** the full art, 21 thin lens petals and the fine seed spiral around an open centre, at every size. There is no optical-size or simplified version, no hiding of seeds and no disc. Do not widen petals or enlarge dots for small sizes.
- **Exactly two colour variants:**
  - **A, tile:** mustard square `#E2A72E` with the full mark in ink `#1C1A15` (`app-icon.svg`), the same in light and dark. Used for everything the system or browser shows as an icon (favicon SVG, ICO and PNG, app icons for iOS light and dark and Android adaptive, apple-touch, PWA icons, push notification icon) and for the **small marks in page and app headers and sidebars, under 40 px** (owner decision, 2026-12-14). The Android status badge is a monochrome silhouette of the same art (as are the OS-mandated themed and tinted layers).
  - **B, transparent:** mustard petals (`--fill`: `#E2A72E` light, `#E3B341` dark) and the full seeds, ink on light and mustard on dark (`mark-light.svg`, `mark-dark.svg`). Used for splash, boot screen and loaders, hero, large decorative rings, footer when the mark is large (40 px or more), Open Graph images and e-mail.
- App icon: variant A, no transparency, no baked-in text.
- Never bake the product name into the mark.
- Master SVG/PNG files live in `hub/brand/assets/` (see its README); copy from there, never redraw.

## 5. How to apply

### New project
1. Copy the tokens of §2 into the project's token file (web: CSS custom properties; React Native: a `theme` object with light and dark). Do not invent colours.
2. Load Geist (web: self-hosted woff2 with a metric-matched fallback and a preload; RN: `expo-font`).
3. Build the theme switch (System/Light/Dark, persisted, no flash).
4. Use the 60-30-10 rule, soft radii, hairlines, no shadows, the petal motifs sparingly.
5. Contrast test for every text/background pair in both themes; axe/a11y clean; reduced-motion and `prefers-contrast: more` handled.
6. Add `docs/brand.md` (copy of this file) and mention it in the project's `CLAUDE.md`.

### Existing project (migration)
1. Write a plan MD first (token mapping old to new with contrast numbers, what stays semantic, work packages with owned files). Opus plans and reviews, Sonnet implements.
2. Introduce tokens as aliases so nothing breaks, switch components package by package, then delete the aliases.
3. No behaviour changes in a restyle; existing tests pass unchanged.
4. Ship on a branch; publish only after the owner approves.

### Status of each project (update when it changes)
| Project | State |
|---|---|
| lucasveloz.com | v4 verde live; v5 amarelo in implementation (branch `v5`). |
| Musicenter | Old Cobogó look live; restyle R1-R7 in progress (branch `restyle/r1-r3` and following), plan `musicenter/docs/plans/restyle.md`. Function colours on the fretboard (R9) later, off by default. |
| GoaloZ | Plan in progress (`GoaloZ/docs/13-brand-sync.md`, branch `docs/brand-sync`), including a new sunflower logo. Not implemented. |
| my-react | Not started; same rules apply when touched. |

## 6. Working rules (carry to every session)

- Code, folders and docs in English; UI strings are i18n (pt-BR and en).
- Performance first, then SEO and security. Ports & adapters. Never commit secrets.
- Discovery, then MD plan, then implementation, then tests. Fresh subagents fed by MDs; larger models plan and review, smaller implement. Save a handoff MD at the end of each work block.
- Do not publish on every commit; publish only something complete, with owner approval. Respect free-tier limits.
