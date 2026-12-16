# ShippersLab Design

Shared design system for every ShippersLab project. Copy this file into a project and read it before writing UI. Project-specific decisions go in that project's own docs and link back here.

## Personality

Clean, minimal, precise. References: Vercel, Apple, Linear. Lots of air, few elements per screen, one clear action, small and soft motion. If an element can be removed and the screen still works, remove it.

## Color

One brand color over warm neutrals. Both themes use the same token names.

| token       | light     | dark      | usage                                 |
| ----------- | --------- | --------- | ------------------------------------- |
| `paper`     | `#FAF9F6` | `#0C0C0D` | page background                       |
| `surface`   | `#FFFFFF` | `#161617` | cards, panels, popovers               |
| `subtle`    | `#F2F0EB` | `#1F1F21` | hover, inset areas, inactive controls |
| `border`    | `#E9E5DE` | `#2A2A2C` | 1px borders and dividers              |
| `ink`       | `#0B0F1A` | `#F5F4F0` | primary text                          |
| `muted`     | `#6B6A67` | `#9B9A96` | secondary text                        |
| `accent`    | `#FE5634` | `#FE5634` | main action, brand moments            |
| `on-accent` | `#FFFFFF` | `#FFFFFF` | text and icons on `accent`            |

Semantic, only when the meaning requires it:

| token      | light     | dark      | usage                        |
| ---------- | --------- | --------- | ---------------------------- |
| `positive` | `#067647` | `#47CD89` | income, growth, success      |
| `negative` | `#B42318` | `#F97066` | losses, errors, destructive  |
| `warning`  | `#B54708` | `#FDB022` | pending, needs attention     |

Rules:

- `accent` is a spotlight. One primary action per screen, plus at most a few small highlights.
- `accent` is not a body text color: on `paper` it does not reach AA contrast.
- Never use color as the only signal. Pair it with a sign, icon or label.
- No gradients in product UI. Marketing pages may use the brand illustrations and shaders from the landing.

## Typography

| role              | font        | weight  | notes                                  |
| ----------------- | ----------- | ------- | -------------------------------------- |
| display, headings | Geist Serif | 400     | tracking `-0.02em`, line height `1.05` |
| hero (marketing)  | Geist Serif | 400     | tracking `-0.06em`, line height `0.96` |
| UI and body       | Inter       | 400-500 | 14-16px in apps, 16-18px on websites   |
| technical labels  | System mono | 500     | sparingly                              |

- Tabular numbers for money, metrics and tables.
- Sentence case everywhere. No all-caps titles.
- At most one serif heading per screen region. In apps the serif is for page titles and big moments, Inter does the rest.

## Shape

Two profiles share the same colors and type.

### Product UI (apps, dashboards, internal tools)

| element                                   | radius       |
| ----------------------------------------- | ------------ |
| buttons, inputs, selects, chips, tabs     | full (pill)  |
| avatars, dots, switches                   | full         |
| menu items, list rows, small inner blocks | 12px         |
| cards                                     | 20px         |
| dialogs, sheets, large panels             | 24px         |
| textareas, editors                        | 16px         |

Nested corners are concentric: inner radius = outer radius - padding.

### Marketing (landing, articles)

Tighter, as in `shipperslab-landing`: boxes, cards and inputs max 8px, buttons `6px`.

### Both

- 1px borders. Separation comes from borders, surface color and space.
- No drop shadows on cards. Floating layers (menus, popovers, dialogs) may use one very soft shadow in light theme.

## Spacing

4px grid. Inside cards 20-24px, between cards 12-16px, between page sections 32-48px in apps and 112px on websites. When in doubt, add space.

## Icons

Hugeicons, stroke style, 1.5 stroke width, 16-20px. One icon family per project.

## Motion

- Easing: `cubic-bezier(0.23, 1, 0.32, 1)`.
- Hover and color changes: 200ms.
- Press: scale to `0.97`, 120ms.
- Enter (cards, lists, popovers): opacity + 4-8px translate, 250-350ms, stagger 30-50ms.
- Dialogs and sheets: spring without visible bounce.
- Exits are faster than entrances. Nothing loops in product UI.
- Animate `transform` and `opacity`. Always respect `prefers-reduced-motion`.

## Product UI patterns

- Sidebar navigation on desktop, drawer on mobile.
- Metrics: muted label, big number, optional small delta chip.
- Create and edit in a side sheet, without leaving the page. Properties as label/value rows.
- Loading: skeletons. No full-page spinners.
- Empty states: icon, one line, one action. Never fake data.
- Every interactive element has a visible focus ring.

## Voice

Rioplatense Spanish with voseo ("cargá", "traé", "contanos"). Short sentences, active voice, concrete words. No corporate filler, no em dashes.

## Assets

Logos, avatars and social assets live in this repository (`logo/`, `avatars/`, `socialmedia/`). Copy what a project needs into that project; do not reference this repo by path at build time.
