# Robbie design language

One visual language for every client (web, desktop, phone, watch), so a person who learns it on one
screen can read it on any other. Kind is never carried by colour alone: every kind has a shape, an
icon and a colour, and every state has an outline or a badge as well as a colour.

## Brand

| Token        | Value     | Use                                                    |
| ------------ | --------- | ------------------------------------------------------ |
| Navy         | `#0B1638` | Brand ink; dark surfaces are `#070E20` and `#0B1638`   |
| Cyan         | `#16C7D9` | Primary action, focus, links                           |
| Memory Gold  | `#F4B942` | Reserved: something a person confirmed or corrected    |
| Signal White | `#F7FAFC` | Light surface                                          |
| Slate        | `#53627A` | Secondary text on light                                |
| Recording    | `#E5484D` | Only while the microphone is live                      |

Icons come from [Lucide](https://lucide.dev) (ISC) everywhere: `lucide-react` on the web, vector
drawables named `ic_lucide_*` on Android.

## What is stored, and how it looks

| Kind                 | Shape          | Icon                                                                 | Light     | Dark      |
| -------------------- | -------------- | -------------------------------------------------------------------- | --------- | --------- |
| Claim (a belief)     | rounded square | `quote`                                                              | `#0072B2` | `#3D9BE0` |
| Note (evidence)      | hexagon        | `file-text`; `mic` for audio                                         | `#2F7A2F` | `#4FB35A` |
| Mission              | diamond        | `flag`                                                               | `#B8860B` | `#C99412` |
| Entity               | circle         | `user`, `building-2`, `folder-kanban`, `map-pin`, `tag` by entity type | `#C06A99` | `#D474A8` |

The palette passes the lightness, chroma, normal-vision and 3:1 contrast checks on white and on
`#070E20`. Two pairs fall in the colour-vision floor band (protan ΔE 6–7), which is allowed only
because shape and icon always travel with the colour.

## Standing of a claim

| Standing   | Outline                         | Badge                    |
| ---------- | ------------------------------- | ------------------------ |
| Held       | solid fill                      | none                     |
| Proposed   | hollow, dashed outline          | none                     |
| In doubt   | orange ring (`#C2410C` / `#FB923C`) | `triangle-alert`     |
| Contested  | double red ring                 | `swords`                 |
| Withdrawn  | faded, struck through           | none                     |

A note's processing state uses the same idea on the hexagon: dotted while waiting, dashed while it
is being transcribed, solid when it is ready, and a Memory Gold ring once a person corrected it.

## Relations

| Relation        | Stroke                           |
| --------------- | -------------------------------- |
| supports        | solid, filled arrow              |
| rests on        | long dashes, open arrow          |
| counts against  | thick red, bar end               |
| contradicts     | thick red dotted, `swords` badge |
| belongs to      | fine dotted, no arrow            |
| names           | dash-dot, dot end                |

## Rules for every screen

- One obvious primary action per screen. On the home screens that action is capture.
- "Needs you" comes first: what waits for a person (in doubt, proposals, open questions, failed
  notes) is counted, ordered by urgency, and one tap from its screen.
- Touch targets are at least 48 dp / 44 px. Text contrast is at least 4.5:1.
- Motion explains a change and stops when the system asks for reduced motion.
- Empty, loading and error states are designed, never blank, and never show 0 for something that
  could not be read.
- Dark and light themes are both chosen, not inverted.
