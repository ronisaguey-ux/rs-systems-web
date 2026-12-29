# Design system — saguey.org

## Surfaces (dark declared)
The site uses a deliberate dark palette, declared here explicitly (not a default starter theme):

| Role | Token | Hex |
|:--|:--|:--|
| Page background | `bg-linen-100` / `body` | `#0B0F14` |
| Card / raised surface | `bg-linen-50` | `#0F141B` |
| Header / nav surface | `bg-white` (mapped dark) | `#11161D` |
| Footer band | `bg-linen-200` | `#1A212B` |
| Hairline borders | `border-linen-200` / `border-linen-300` | `#1E2530` / `#232B36` |

## Text contrast
All body copy meets WCAG AA (>= 4.5:1) on the dark surfaces above:

| Token | Hex | On `#0B0F14` | On `#0F141B` |
|:--|:--|:--|:--|
| `text-ink` (headings, body emphasis) | `#E6E9EE` | 15.6:1 | 15.0:1 |
| `text-ink-soft` | `#D9DEE5` | 13.7:1 | 13.2:1 |
| `text-ink-muted` (paragraphs) | `#D4D4D8` | 12.8:1 | 12.3:1 |
| `text-ink-subtle` (footer legal) | `#C9D0D9` | 11.4:1 | 11.0:1 |
| `text-marine` (links/accent) | `#4FB3E8` | 8.0:1 | 7.7:1 |

No mid-grey body text is used on dark surfaces.

## Elevation
Maximum one level of card elevation. Project cards (`rounded-2xl`/`rounded-3xl`, hairline border,
`bg-linen-50`) never contain other bordered/rounded card containers: internal tables, icons,
status labels and tag chips are unboxed and separated by whitespace, typography and 1px hairline
dividers only.

## Typography
- Headings: `font-serif` (display serif), regular weight for section titles.
- Body/UI: `font-sans`.
- No generic FAQ accordions; project details are visible documentation, not fold-outs.
