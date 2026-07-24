# Checkpoint Chess Platform Design System

Version 2.0.0 of the existing registered Open Design system `user:checkpoint-chess-platform-vercel-app`.

## Product Overview

CheckPoint Chess School is a responsive, bilingual chess-learning platform for students, tutors, and school administrators. The product supports tutor-assigned homework, short puzzle practice, saved review, student progress, Puzzle Studio, calendars, groups, and school membership operations. Student surfaces are designed to make the next required move obvious; tutor and administrator surfaces provide denser, scan-friendly operational views.

The package was optimized in place from:

- the live source at <https://checkpoint-chess-platform.vercel.app/>, re-checked 2026-07-23;
- the preserved signed-out HTML and 315KB production CSS corpus;
- 35 desktop/mobile product captures under `assets/`;
- the existing programmatic token, kit, and artifact modules.

## Start here

1. Read `DESIGN.md` for rules and evidence tiers.
2. Load `colors_and_type.css` before product styles.
3. Review the focused cards in `preview/`.
4. Use `ui_kits/app/` as the implementation starter.
5. Use `system/index.html` to browse the registered bundle.

## Source Context

The package is grounded in live public source, preserved `context/` notes, exact `source_examples/signin-source.html` and CSS, the production knight at `assets/checkpoint-knight.png`, 35 captured product screens, and 134 local font files bound by `fonts/source-fonts.css`. The captured source remains available for audit while `DESIGN.md` and `colors_and_type.css` define the normalized reusable layer.

## Package Contents

| Path | Purpose |
| --- | --- |
| `DESIGN.md` | Canonical human-readable source of truth |
| `BRAND.md` | Concise identity, voice, and asset guidance |
| `SKILL.md` | Reusable Open Design skill entry |
| `brand.json` | Machine-readable identity, provenance, and manifests |
| `colors_and_type.css` | Core colors, type, spacing, focus, and component primitives |
| `fonts/` | 134 source-exposed WOFF2 files plus original `@font-face` declarations |
| `assets/` | Real mascot plus 35 source captures |
| `source_examples/` | Preserved live signed-out HTML and CSS |
| `preview/` | Focused design-system evidence cards |
| `ui_kits/app/` | Responsive, interactive student-home starter |
| `system/` | Registered gallery, token modes, kits, and artifact examples |
| `context/` | Source contract and optimization provenance |

## Preview manifest

- `preview/colors-core.html` — core palette, contrast, and measured-extension boundary.
- `preview/typography-specimens.html` — registered bilingual stack and measured production families.
- `preview/spacing-foundations.html` — spacing, radius, border, shadow, and focus.
- `preview/components-states.html` — button, form, navigation, status, and state evidence.
- `preview/brand-assets.html` — real knight mascot and representative captures.
- `preview/responsive-shell.html` — desktop/mobile shell contract.
- `preview/student-moments.html` — homework-first hierarchy and feedback moments.

## UI-kit manifest

- `ui_kits/app/index.html` — runnable composed entry.
- `ui_kits/app/components/BrandHeader.js` — responsive shared header/navigation.
- `ui_kits/app/components/HomeworkCard.js` — next-homework module and state transition.
- `ui_kits/app/components/ProgressPanel.js` — weekly activity and progress summary.
- `ui_kits/app/components/App.js` — composes and mounts the product surface.
- `ui_kits/app/README.md` — source basis, structure, and extension notes.

## Reuse workflow

To reuse the package, start with `DESIGN.md`, load `colors_and_type.css`, inspect the relevant `preview/` cards and `assets/`, then copy or compose from `ui_kits/app/`. Review preserved `fonts/` and source evidence only when the target needs measured production fidelity.

- Keep the seven registered core colors unchanged unless a deliberate brand revision promotes a measured application extension.
- Preserve the Noto Sans KR stack for new registered work; use the archived Baloo 2/Manrope pair only to reproduce the measured student layer intentionally.
- Keep tutor homework as the first student-home action.
- Use role-specific density instead of one universal dashboard grid.
- Verify keyboard focus, 44px targets, reduced motion, loading/empty/error states, and responsive behavior before handoff.

## Provenance

Exact hashes, source status, font counts, screenshot inventory, and limitations are in `context/optimization-report.md`. The `prefetch/` and `source_examples/` folders are evidence snapshots; do not treat every historical literal inside them as a current reusable token.

## Remaining gaps

The live public site did not expose a standalone logo file, and authenticated routes were evaluated through supplied captures rather than a signed-in production session. Dark mode is provided as a reusable package mode but is not claimed as a verified live theme.

## Provenance

Formalized by Open Design from candidate 354830c4-3ac7-4029-859f-af83dffa629f.
