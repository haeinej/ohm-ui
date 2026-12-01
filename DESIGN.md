# ohm design language

How ohm looks, and why. Every value lives in one file, `registry/ohm/foundations/tokens.css`; this page explains them. Change this page first, then the tokens, then anything that uses them.

ohm starts from shadcn/ui in the **Maia** style on Base UI (preset `b1ZOMFeKW`) and assistant-ui, and keeps its own type and colour. Upstream components are taken as they are; ohm's look reaches them through the foundations.

## Type

| Role | Family | Size / leading | Use |
| --- | --- | --- | --- |
| `h1` | Coconat 400 | clamp(32, 7cqi, 48) / 1.17 | Page titles |
| `h2` | Coconat 400 | 24 / 32 | Section titles |
| `h3` | Helvetica Neue 600 | 14 / 20 | Group labels |
| `body` | Helvetica Neue 400 (controls 500) | 14 / 20 | Text and controls |
| `small` | Helvetica Neue 400 | 12 / 16 | Metadata, hints |
| Inputs | Helvetica Neue | 16 / 24 | So phones don't zoom on focus |
| Code | System mono | | |

- **Coconat is rare:** `h1` and `h2` only, at weight 400. Panel, card and dialog titles are Helvetica Neue.
- `data-reading="chat"` or `"article"` on a container sets the same five roles one step larger, for long reading.

## Colour

Light by default. `data-theme="dark"` or `"system"` on `<html>`, or on any element, changes the scheme beneath it.

| Token | Light | Dark | Job |
| --- | --- | --- | --- |
| `--ohm-paper` | #fff | #000 | The page |
| `--ohm-menu` | #fafafa | #111 | Sidebar, menu wells |
| `--ohm-wash` | #f5f5f5 | #171717 | Hover, muted fill |
| `--ohm-line` | #e5e5e5 | #262626 | Hairlines, where a line is needed |
| `--ohm-muted` | #6b6b6b | #a1a1a1 | Secondary text |
| `--ohm-ink` | #242424 | #ededed | Text |
| `--ohm-forest` | #013220 | #013220 | The brand green: primary action, focus, the dot |
| `--ohm-green-light` | #7bd389 | #7bd389 | Live, done, positive |
| `--ohm-red` | #e5484d | #e5484d | Destructive, failed |
| `--ohm-ebony` | #250e0e | | The atmosphere only |

- **Two signal colours, the same in both schemes.** The light green and the red read identically on light and dark, so their meaning never shifts.
- **Forest is the primary action.** At most one filled primary action per view; never decoration.
- **No other hues in the interface.** Tailwind's palette names used by vendored components are folded onto these: red and rose are `--ohm-red`, emerald and green are `--ohm-green-light`, blue and amber are ink.

### Marks

The one exception, and it is not the interface's: the colours a person marks their own things with. A channel's dot and the person's identity card wear a mark; nothing ohm says or offers ever does.

| Token | Value | Name |
| --- | --- | --- |
| `--ohm-mark-navy` | #0409a6 | Navy |
| `--ohm-mark-petrol` | #0f5a66 | Petrol |
| `--ohm-mark-forest` | #1e4d3b | Forest |
| `--ohm-mark-ochre` | #8f6418 | Ochre |
| `--ohm-mark-clay` | #a4502f | Clay |
| `--ohm-mark-burgundy` | #6e1b2d | Burgundy |
| `--ohm-mark-plum` | #4b2a4f | Plum |
| `--ohm-mark-ink` | #17171c | Ink |

- **Eight, and no more.** Deep and a little muted, built out from navy: two cool neighbours, two warm opposites, one warm accent and two near-neutrals. They sit together on paper and none shouts.
- **The same in both schemes**, and each carries paper-light text at AA, so a mark can be a card's whole colour.
- **Filled or edge.** `Mark` draws a dot filled with a mark, or as an edge of it only; with no mark it is a faint ring. Apps keep a mark as `burgundy` or `burgundy:edge`.
- **Never a signal.** A mark means only "this is mine, and I chose it". State is still forest, light green and red.

## Shape

Corners grow with the surface. Tailwind's `rounded-*` scale is mapped onto these, so shadcn components take them.

| Token | Size | Tailwind | Use |
| --- | --- | --- | --- |
| `--ohm-radius-chip` | 8 | `rounded-sm` | Chips, small marks |
| `--ohm-radius-item` | 12 | `rounded-md` | Menu items, rows |
| `--ohm-radius-row` | 14 | `rounded-lg` | List rows |
| `--ohm-radius-field` | 16 | `rounded-xl` | Fields |
| `--ohm-radius-card` | 24 | `rounded-2xl` | Cards, panels, menus |
| `--ohm-radius-sheet` | 28 | `rounded-3xl`, `rounded-4xl` | Sheets, dialogs, pill buttons |

## Depth

**Shade.** Five steps from one light source above. Each is a tight contact shadow and a soft ambient one No edges: a surface is lifted by its shadow in light and by its tone in dark.

**Dark has no shade and no edges.** Shadows and hairlines on black read as murk and seams, so in dark every shade step and edge is empty. An elevated surface is set apart only by its raised tone (`--ohm-card`, #121212, above the #000 page); the sidebar only by its own tone.

| Step | Utility | Tailwind | Use |
| --- | --- | --- | --- |
| 1 | `shade-1` | `shadow-xs` | Rows, chips |
| 2 | `shade-2` | `shadow-sm` | Cards |
| 3 | `shade-3` | `shadow-md`, `shadow-lg` | Floating controls |
| 4 | `shade-4` | `shadow-xl`, `shadow-2xl` | Menus, popovers, panels |
| 5 | `shade-5` | | Dialogs, windows |

**Frost.** Translucent fills over a blurred, saturated backdrop, each with a catch-light along its top edge (`--ohm-highlight`).

| Material | Utility | Blur |
| --- | --- | --- |
| Thin | `frost-thin` | 12px |
| Regular | `frost` | 24px |
| Thick | `frost-thick` | 40px |
| Tint | `frost-tint` | 24px, forest-tinted |

- Glass needs something behind it: toolbars over content, headers over a scrolling page, panels over imagery.
- **Floating surfaces** (menus, popovers, selects, hover cards, sheets) are frosted in light and **solid and still in dark** (`--ohm-popover`), because dark glass over dark content reads as murk.
- Without blur support, or with reduced transparency, glass turns solid.
- Backdrops behind dialogs and sheets dim; they never blur.

## Motion

| Token | Value | Use |
| --- | --- | --- |
| `--ohm-duration-press` | 130ms | Press |
| `--ohm-duration-state` | 180ms | Hover and state changes |
| `--ohm-duration-open` | 240ms | Opening |
| `--ohm-duration-close` | 160ms | Closing |
| `--ohm-ease-out` | cubic-bezier(.23, 1, .32, 1) | Most motion |
| `--ohm-press-scale` | .97 | How far a pressed control settles |
| `--ohm-duration-rise` | 520ms | An object arriving: the identity card as it is being made |
| `--ohm-duration-sweep` | 900ms | Light passing once across the identity card when something on it changes |

A press eases into a slight scale; nothing jumps. Reduced motion shortens every duration to nothing.

## Icons

Lucide, shadcn's set, at one stroke (2) with round caps and joins. Five sizes: `size-icon-xs` 14, `size-icon-sm` 16, `size-icon` 18, `size-icon-lg` 20, `size-icon-xl` 24. Each meaning has one picture, in `registry/ohm/lib/icons.ts`: reach for `icons.help`, `icons.delete`, `icons.community` before importing from Lucide.

## Light

The signature look for everything ohm puts out into the world rather than into the app: post thumbnails, share cards, posters. It is an overexposed photograph taken through frosted glass: a near-white field, soft forms of light and green shade far out of focus, now and then a person standing behind the glass, all under film grain. Quiet and a little uncanny, like an empty corridor lit from behind. `light.css` draws it; `Cover` (`npx shadcn add @ohm/cover`) composes it from a seed. Never use it for interface.

| Token | Day | Dusk | Job |
| --- | --- | --- | --- |
| `--ohm-light-glow` | #fbfcfa | #eef4f0 | Light, where it falls in |
| `--ohm-light-milk` | #f5f7f4 | #43544d | The field |
| `--ohm-light-mist` | #dbe5de | #1f2c27 | Where the light falls off |
| `--ohm-light-shade` | #5f8a6c | #121c18 | Shade and the person: the green |
| `--ohm-light-ink` | #013220 | #f4f7f4 | Type |
| `--ohm-light-grain` | .22 | | Film grain |

- **Photographs first.** A cover is usually a photograph made from `brand/prompts.json`: architecture, technology and people through frosted glass, present but soft (a lit glass volume, a hall, racks of light, a face lit by a screen), shimmering and mostly near-white, never nature. About a third of the picture holds form; the rest is open light. It goes to `Cover` as `image`, never contains text, and `fade` washes it toward the drawn light.
- **Type is a layout.** `title`: one large Coconat title. `poster`: an editorial grid at the foot (mark, a compact title, the date column, a row of spaced Coconat capitals in `labels`). `split`: the picture above, paper below, small type crossing the seam, with a `byline`.
- **Drawn light when there is no photograph.** Soft and random. No lines, bands, frames or hard edges. Each post gets its own `seed`; the same seed always draws the same light. About one seed in three brings a person; `figure` asks for one or keeps it out.
- **Tones:** `day` by default, `dusk` for a second series; never mixed in one set. **Ratios:** wide 1200 × 630 (share card), square, portrait 4:5, story 9:16.
- **Type:** titles in Coconat; mark, number, dek and byline in small Helvetica Neue 500; labels in spaced Coconat capitals. No logos, icons or other hues.
- Everything scales with the cover's width, so export from the page at full size, never by scaling a smaller one.

## Identity card

A reusable identity object, independent of onboarding state. Its fixed default footprint is
376 × 282 (4:3); it never grows to fill a parent. Below that width it fits the available space
and keeps the ratio. The large avatar and bounded pointer tilt stay the same in both themes.
Its corners are rounder than a sheet's (`--ohm-identity-radius`) and its edge is soft (`--ohm-identity-edge`): a faint light along the top, a faint shade along the bottom, so it reads as a wrapped card rather than a cut one.
It has two finishes. **Glass** is the approved cloudy forest glass. **Matt** is flat colour with
no sheen, only a faint light where the pointer is: the colour is the person's own [mark](#marks),
and without one the card is paper with ink on it. Under the DID, a wallet's address reads the
same way, in fours. `onOpen` makes the card itself open the person's profile. The name uses `text-h2`, matching a section heading (24/32),
and the name, address text and DID share a leading edge. The address sits in a pill drawn as an edge only, with no fill, so the pill reaching past that edge reads as intended. That shared edge sits 12px inside the card's padding, picture included, so the pill's own edge lands on the padding. The app supplies identity and profile
props and handles the workspace action; this component never fetches account data.

**While someone makes their card** (onboarding), three options turn it from a record into something being built, and each leaves the other uses of the card as they are:

- `handle` is the person's `@handle` as a plain line under the name, in the muted ink, with no pill and no arrow. The name and the handle are two things.
- `onPickPhoto` makes the picture a button. Without a photo it shows a plus where the initial would be: the photo is added on the card, in its place.
- `image` (matt finish) puts the person's own picture behind the card instead of a colour: it covers the card, a soft shade rises from the bottom edge so the name stays readable, and the words take the paper-light ink, as on a mark.
- `building` gives the card motion: it rises a little and settles as it arrives (`--ohm-duration-rise`); a soft band of light crosses it once (`--ohm-duration-sweep`) whenever `changeKey` changes, as the name, handle, photo or colour change; a new photo eases in; the colour fades from one mark to the next. No other movement. Reduced motion keeps the card still.

## Rules

1. **One source.** Colour, size, radius, shadow, duration and font live in `tokens.css`. Components use tokens or the Tailwind keys mapped onto them.
2. **Theme, don't fork.** Upstream components stay as upstream wrote them; the look comes from the foundations. The few necessary changes are listed and applied by `scripts/vendor.mjs`.
3. **Separate with space, then tone, then shade. No edges.** No hairlines around panels, cards or the sidebar; lines only inside a menu or list to group its items.
4. **States.** A page's loading state is blank or a `LoadingDot`; skeletons only inside lists. Errors and confirmations are notices. Empty places say what goes there and offer the action that fills them.
5. **Accessible.** WCAG AA contrast in both schemes, 44px touch targets on coarse pointers, a visible focus ring, reduced motion and transparency honoured.
6. **Buttons hug their label.** A button is as wide as its words and padding, never a bar across a column, on any screen size. A view's actions sit together in a row, the primary one first, and wrap when the row runs out of room: at the start edge of the content, except in a single centred panel that carries one task (signing in, onboarding), where the content and its actions are centred and two ways of doing the same thing are parted by a line with “or”. A link-style secondary action ("Not now") sits in the same row. On a muted surface (a muted panel, an inset), a secondary button is the surface's own tone and disappears: use `outline` there.
7. **Fields fit what they hold; a single-line field is never the column's width.** An input is as wide as the longest thing a person will type into it, and never wider than 20rem on any screen: an email, a handle or a web address 16rem (`max-w-64`), a handle with its domain beside it 20rem (`max-w-80`), a six-digit code 10rem (`w-40`), a short group 7rem (`w-28`). There is no full-width single-line field, in any case. Set the width on the `Field`: a vertical `Field` stretches its children, so a width on the `Input` is lost. Only free text (a note, a description, a pasted code in a `Textarea`) takes the column's width.
