# Accessibility conformance — EN 301 549

> **What is not published with this file.** The evidence column refers to
> `bugs/`, the reported defects, which is kept with the private repository.
> Identifiers of the form `D10` and `F42` point into the development record,
> [`docs/PLAN.md`](PLAN.md), which is published here. Everything else this
> table refers to — the tests, the stylesheet, `docs/USAGE.md` and the test
> procedure — is in this repository.

ACC-09. How far Kathara GUI meets **EN 301 549 V3.2.1 (2021-03)**, the European standard for
the accessibility of ICT, which Polish law binds public bodies to. It is a thesis deliverable
for Capability 6 and was written last, on 2026-10-27, so that it describes the interface as
finished. The interface changed after that (F43–F58); each change was checked against
the table and the rows it touches were updated.

## Scope and result

**Product.** Kathara GUI, commit `817f01c` and later, served by its own Python process on
`127.0.0.1` and used in a desktop browser.

**Which clauses apply.** The application is a web page, so **clause 9 (Web)** applies; it
restates the 50 WCAG 2.1 success criteria at levels A and AA, numbered `9.` + the WCAG
number. Clause 11 (non-web software) does not apply to content rendered by a browser, and
clause 12 (documentation) is covered at the end. Clauses for hardware, two-way voice
communication, video and relay services do not apply.

**Result: partial conformance.** Of the 50 criteria, none fails; the claim is partial because
six are not evaluated, all by decision:

| Status | Count |
|---|---|
| Supports | 33 |
| Does not support | 0 |
| Not applicable | 11 |
| Not evaluated | 6 |
| **Total** | **50** |

- **Not evaluated, by decision (6).** Screen readers are out of scope (D10 in `PLAN.md`,
  2026-10-25). Six criteria can only be confirmed by listening to the interface through
  assistive technology. The markup they depend on exists (roles, labels, a live region, an
  accessible tree view), and the axe-core audits find nothing wrong with it, but an
  automated audit is not a confirmation, so they are not claimed.
- 1.4.12 Text spacing was the seventh until 2026-10-29, when it was measured and passed
  (see its row).
- 1.3.5 Identify input purpose applies since the exam lock (F48) added a field for the
  author's own password. It was not applicable while the lock was removed (F51), and
  applies again since it was restored (D13); see its row.
- Checked against the interface added on 2026-10-29, 2026-10-30 and 2026-11-02: the Feature switches section, its
  lock and the sealed export (F48, F51, D13), the Zones section and zones on the canvas (F49),
  **Restart** in the Laboratory panel (F50), devices dragged from the palette (F52), the
  host parts beside the interface labels (F53), link labels slid along their links (F55),
  the Text labels section and text labels on the canvas (F56), side panels hidden and shown
  (F57), zones that let the pointer through while a lab runs (F58), and **Zones from OSPF
  areas and BGP ASes** in the Zones section (F59), an ordinary labelled button. Rows 1.3.5, 1.4.1,
  1.4.3, 1.4.10, 1.4.11, 2.1.1, 2.4.1, 2.4.3, 2.5.1, 2.5.2, 3.3.2 and 3.3.4 were updated; none
  fails.
- Checked against the interface changed on 2026-11-04 (F60): two paragraphs in the Scenario
  panel, **Run on Quagga** and **Converted to FRR**, naming the routers whose files an import
  copied or converted. They are static text in the existing hint style beside the "Imported
  from outside this application" paragraph, with no control, colour or motion of their own,
  so no row changes. The Running configuration explanation now names Quagga's files too
  (F61): wording only. On a Quagga router the Routing daemons group has one more explanation
  (F62). It is shown only while ⓘ is on, in the existing `field__hint` style, like the
  Privileged hint above it: text only, so no row changes.

## How it was evaluated

| Evidence | What it shows | Result on 2026-10-27 |
|---|---|---|
| `tests/test_contrast.py` | Parses the real colour tokens out of `styles.css` and computes WCAG contrast ratios for 18 text pairings and 7 non-text pairings, in the light and dark themes, and the device pictures against the canvas (F46) | 85 passed, together with the reflow tests (2026-10-29). Lowest text ratio 5.08:1 (light) and 6.33:1 (dark); lowest non-text ratio 3.44:1 (light) and 3.52:1 (dark) |
| `tests/test_reflow.py` | Parses the stylesheet: panels in `rem`, able to shrink, stacking into one column before 320 CSS px | passed (above) |
| axe-core, in `npm --prefix frontend test` | Structure, roles, names and labels, run 18 times over the tree view, the panels and the whole application in several states, among them with panel sections collapsed and moved (F43), with ⓘ's explanations showing (F44), the Feature switches section (F48), the Zones section with a zone listed (F49), the Text labels section with a label listed (F56) and the application with the devices panel hidden (F57) | 498 frontend tests passed on 2026-11-02 |
| Frontend keyboard tests | Tree navigation with arrow keys, Enter and Delete; panel resizing with arrow keys; collapsing and moving panel sections (F43); Escape closing dialogs and returning focus; the skip link | passed (above) |
| `docs/TEST-PROCEDURE-WINDOWS.md` §6 | A person, on Windows 11 in Edge: keyboard only (6K), greyscale and deuteranopia filters (6A), 200% zoom and 150% system scaling (6B), dark mode, Windows contrast themes and animations off (6C) | the 15 steps of the accepted run passed; 6K.5 and 6K.6, added for F43 and F44, passed on 2026-10-29; 6C.4, added for the device pictures (F46), and 6K.7, for hiding a side panel (F57), passed on 2026-11-01 |
| Inspection | Reading the source and the interface against the criterion | — |

*axe-core cannot check contrast under jsdom, because it needs real pixels; that is why the
palette is checked by `test_contrast.py`, and the rendered result by eye in steps 6A and 6C.*

## Clause 9 — Web

### 9.1 Perceivable

| Clause | WCAG criterion | Level | Status | Evidence and remarks |
|---|---|---|---|---|
| 9.1.1.1 | 1.1.1 Non-text content | A | Not evaluated (D10) | Icons and status glyphs are paired with visible words. Their text alternatives are read only by assistive technology. axe reports no missing alternative. |
| 9.1.2.1 | 1.2.1 Audio-only and video-only (prerecorded) | A | Not applicable | No audio or video. |
| 9.1.2.2 | 1.2.2 Captions (prerecorded) | A | Not applicable | No audio or video. |
| 9.1.2.3 | 1.2.3 Audio description or media alternative | A | Not applicable | No audio or video. |
| 9.1.2.4 | 1.2.4 Captions (live) | AA | Not applicable | No audio or video. |
| 9.1.2.5 | 1.2.5 Audio description (prerecorded) | AA | Not applicable | No audio or video. |
| 9.1.3.1 | 1.3.1 Info and relationships | A | Not evaluated (D10) | Landmarks, labelled regions and an ARIA tree mirroring the graph exist; axe finds no violation. Confirming them needs a screen reader. |
| 9.1.3.2 | 1.3.2 Meaningful sequence | A | Not evaluated (D10) | The reading order matters only to assistive technology. Moving a panel section reorders the DOM, not only the picture, so reading order follows what is on screen (F43). |
| 9.1.3.3 | 1.3.3 Sensory characteristics | A | Supports | Instructions and statuses name things in words; nothing is identified by shape, position or colour alone. Inspection. |
| 9.1.3.4 | 1.3.4 Orientation | AA | Supports | No orientation lock; a narrow window stacks the panels into one column. `test_reflow.py`. |
| 9.1.3.5 | 1.3.5 Identify input purpose | AA | Supports | The one field holding the user's own information is the exam author's password (F48, D13): `autocomplete="new-password"` where it is set, `current-password` where it is asked to unlock, so a password manager can fill it. The sealed export's opening password is `new-password` when chosen; when importing it is `off`, because it is a key handed out with the file, not the user's own. No other field collects information about the user. |
| 9.1.4.1 | 1.4.1 Use of colour | A | Supports | Every status has a glyph and a word (ACC-03); the two working panels differ by edge style as well as colour. A device's kind is told by its picture's shape and named in the tree view; selection is a ring (F46). An interface's host part (F53) is in the accent, but it is its own text after the name, so the colour only eases reading. Frontend test "labels severity in words, not only by colour"; `test_the_two_panels_are_not_told_apart_by_colour_alone`; procedure 6A.1–6A.3 under greyscale and deuteranopia filters. |
| 9.1.4.2 | 1.4.2 Audio control | A | Not applicable | The application makes no sound. |
| 9.1.4.3 | 1.4.3 Contrast (minimum) | AA | Supports | Lowest text contrast 5.08:1 (light) and 6.33:1 (dark), against 4.5:1 required. `test_contrast.py`; rendering checked by eye in 6C.1. The host parts beside the interface labels (F53) are the accent on the canvas, 6.67:1 and 8.11:1, the pair already tested as "accent text". Text labels on the canvas (F56) are the text colour on the background colour, the pair every other piece of text uses. |
| 9.1.4.4 | 1.4.4 Resize text | AA | Supports | Procedure 6B.1 (200% browser zoom) and 6B.2 (150% system scale and text size). Sizes are in `rem`. |
| 9.1.4.5 | 1.4.5 Images of text | AA | Supports | All text is text. Inspection. |
| 9.1.4.10 | 1.4.10 Reflow | AA | Supports | Below 60 rem the three columns stack into one, and no panel is wider than 320 CSS px. `test_reflow.py`; 6B.1 and 6B.3 by hand. A panel section's header (heading, ▲, ▼) wraps rather than overflowing (F43). ⓘ's strip of explanations becomes one column at 320 px with nothing overflowing, measured in Chrome (F44). A hidden panel's strip (F57) lies across the page when the columns stack, with nothing scrolling sideways at 700 px, measured in Chrome. The topology canvas is two-dimensional content, which the criterion exempts. 400% zoom was not tried by hand. |
| 9.1.4.11 | 1.4.11 Non-text contrast | AA | Supports | Lowest control boundary or focus indicator 3.44:1 (light) and 3.52:1 (dark), against 3:1 required. `test_contrast.py`; Windows contrast themes in 6C.2, with `forced-colors` rules in the stylesheet. The ▲ ▼ buttons and the drop line added by F43, and the ⓘ button of F44, use the existing `--border-strong`, `--accent` and `--focus` tokens, so the same tests cover them. The device pictures (F46) measure 2.86–4.76:1 on the light canvas and 3.74–6.21:1 on the dark; the server's light blue was short of 3:1, so every picture is outlined in `--border-strong`, checked by `test_a_device_picture_too_light_for_the_canvas_is_outlined`. A zone (F49) is outlined in `--border-strong` with a dashed line, its fill a 7% tint that carries no information, so the outline is what must be seen, and it is the token already measured above; its resize handles likewise. |
| 9.1.4.12 | 1.4.12 Text spacing | AA | Supports | Measured on 2026-10-29 in Chrome, light and dark, with the criterion's spacing applied to every element (line height 1.5, paragraph spacing 2, letter spacing 0.12, word spacing 0.16 em) and every text-bearing element checked for content larger than its box. Nothing new overflowed. The one box that already overran, the 18 px issue badge (its line 2 px taller than its inside), was made to grow instead. The two other reports were a decorative grip glyph and a segment node's hidden handles, not text. |
| 9.1.4.13 | 1.4.13 Content on hover or focus | AA | Supports | The only hover content is the browser's own `title` tooltip, which the user agent controls. Inspection. |

### 9.2 Operable

| Clause | WCAG criterion | Level | Status | Evidence and remarks |
|---|---|---|---|---|
| 9.2.1.1 | 2.1.1 Keyboard | A | Supports | Every function, including building a topology, which is otherwise done by dragging on the canvas, works from the keyboard through the tree view, the panels and shortcuts (ACC-01). Panel sections, which can be dragged, are also moved by their ▲ and ▼ buttons and collapsed by their headings (F43). ⓘ is an ordinary button in the top bar's tab order (F44). Zones, which are dragged and resized on the canvas, are added, named, reshaped, fitted round the selected devices and deleted from the Zones section (F49); frontend test "adds a zone round the selected devices, from the keyboard". Restarting a device (F50) acts on the devices selected, which the tree view selects too. A link's label, dragged along its link on the canvas (F55), is moved by a slider in the Collision domains section. Hiding a side panel and showing it again (F57) are ordinary buttons, and so is **Zones from OSPF areas and BGP ASes** (F59), whose zones are then edited in the Zones section like any other. A text label (F56) is added, worded, sized, put above the selected devices and deleted from the Text labels section; frontend test "adds a label from the keyboard with its words ready to type over". Frontend keyboard tests; procedure 6K.1–6K.4. |
| 9.2.1.2 | 2.1.2 No keyboard trap | A | Supports | Tab passes through every region and out again; Escape closes dialogs and returns focus to the button that opened them. 6K.1; frontend test "closes Save as with Escape and returns focus to its button". |
| 9.2.1.4 | 2.1.4 Character key shortcuts | A | Supports | The only single-character shortcut, **C** for connect mode, is turned off by the **Single-key shortcuts (C)** switch in the top bar (F42). It is on by default and not remembered between launches. Frontend tests "ignores C once single-key shortcuts are off" and "answers C again once single-key shortcuts are back on". Ctrl+S, Ctrl+Z, Ctrl+A, Delete and Escape are not character-key shortcuts. |
| 9.2.2.1 | 2.2.1 Timing adjustable | A | Not applicable | No time limits, exam mode included. |
| 9.2.2.2 | 2.2.2 Pause, stop, hide | A | Not applicable | Nothing moves, blinks, scrolls or updates on its own; the lab's state is checked on request, never on a timer (NFR-10). |
| 9.2.3.1 | 2.3.1 Three flashes or below threshold | A | Supports | Nothing flashes. Transitions are suppressed under `prefers-reduced-motion` (ACC-06); 6C.3. |
| 9.2.4.1 | 2.4.1 Bypass blocks | A | Supports | "Skip to topology" is the first tab stop. Frontend test "offers a skip link to the topology"; 6K.1. While the devices panel, which holds the topology, is hidden (F57), the link is left out rather than leading nowhere; the top bar, the canvas and each panel or its strip remain landmarks. |
| 9.2.4.2 | 2.4.2 Page titled | A | Supports | "Kathara GUI". |
| 9.2.4.3 | 2.4.3 Focus order | A | Supports | Focus follows the visual order, and dialogs return focus where it came from. A panel section moved by ▲ or ▼ keeps focus on the button pressed, or on the other arrow once it reaches the end (F43; frontend tests). Hiding a side panel moves focus to the strip that replaces it, and showing it moves focus to its Hide button (F57; frontend test "hides a whole panel and shows it again, focus following the press"). 6K.1–6K.4. |
| 9.2.4.4 | 2.4.4 Link purpose (in context) | A | Supports | The page's links say where they go ("Skip to topology"). Inspection. |
| 9.2.4.5 | 2.4.5 Multiple ways | AA | Not applicable | A single-page application, not a set of web pages. |
| 9.2.4.6 | 2.4.6 Headings and labels | AA | Supports | Panels and blocks are headed by what they hold, ⓘ's strip by "What the buttons do"; fields are labelled visibly. A collapsible section's heading stays a heading, with its button inside, and the move buttons are named after their section ("Move Laboratory up"). Inspection; axe `label` rule. |
| 9.2.4.7 | 2.4.7 Focus visible | AA | Supports | A `:focus-visible` outline on every control, contrast-checked as "focus indicator" in `test_contrast.py`. 6K.1. |
| 9.2.5.1 | 2.5.1 Pointer gestures | A | Supports | No path-based or multi-touch gesture is needed: the canvas has zoom buttons, and everything done by dragging is also done by keyboard, panel sections included (▲ ▼, F43). A device dragged from the palette onto the canvas (F52) is also added by pressing the same button, with one click or from the keyboard. A link's label dragged along its link (F55) is also moved by a slider. A text label dragged onto the canvas or across it (F56) is also added, and placed above the selected devices, by pressing buttons. |
| 9.2.5.2 | 2.5.2 Pointer cancellation | A | Supports | Buttons are native and act on release. Moving a device by drag completes on release and is reversed by one Undo (UX-05, UX-06). A panel section dropped somewhere unintended is moved back by dragging again or with ▲ ▼; the browser cancels a drag released outside the panel. A device dragged from the palette is added only when released over the canvas; released anywhere else, nothing happens, and a device added by mistake goes with one Undo (F52). A link's label slid along its link moves on release, and one Undo puts it back (F55). A text label dragged from its panel is added only when released over the canvas, and a label added or moved by mistake goes back with one Undo (F56). |
| 9.2.5.3 | 2.5.3 Label in name | A | Not evaluated (D10) | Concerns speech input matching visible labels to accessible names; not evaluated with assistive technology. |
| 9.2.5.4 | 2.5.4 Motion actuation | A | Not applicable | Nothing responds to device motion. |

### 9.3 Understandable

| Clause | WCAG criterion | Level | Status | Evidence and remarks |
|---|---|---|---|---|
| 9.3.1.1 | 3.1.1 Language of page | A | Supports | `<html lang="en">`. |
| 9.3.1.2 | 3.1.2 Language of parts | AA | Not applicable | The interface is in English throughout; only names the user types may be in another language. |
| 9.3.2.1 | 3.2.1 On focus | A | Supports | Focus never triggers an action. Pressing ⓘ opens its strip without moving focus (F44; frontend test). Inspection; 6K. |
| 9.3.2.2 | 3.2.2 On input | A | Supports | A rename is committed on Enter or on leaving the field, not per keystroke. Frontend test "commits a rename on blur rather than per keystroke". |
| 9.3.2.3 | 3.2.3 Consistent navigation | AA | Supports | One page; the top bar and panels are always in the same place. The order of sections within a panel changes only when the user moves them, which the criterion allows (F43). |
| 9.3.2.4 | 3.2.4 Consistent identification | AA | Supports | The same function has the same name wherever it appears. Inspection. |
| 9.3.3.1 | 3.3.1 Error identification | A | Supports | Errors are shown on screen in words, naming the device and interface at fault (F23, F24, F29). |
| 9.3.3.2 | 3.3.2 Labels or instructions | A | Supports | Every field has a visible label; axe `label` rule. Longer explanations of what a control does are shown on request with ⓘ (F44). Instructions that depend on the current state, such as what the next click in connect mode does, are never hidden. A password field, the author's or the sealed export's, says its minimum length and when the two entries differ (F48, D13). |
| 9.3.3.3 | 3.3.3 Error suggestion | AA | Supports | Refusals say how to fix them: an address pool with host bits set names the two pools it could have meant (F29); a name clash is refused as it is typed (F34). |
| 9.3.3.4 | 3.3.4 Error prevention (legal, financial, data) | AA | Supports | Changes to the user's saved data are reversible (Undo) or confirmed first: replacing a scenario on import (F39), stopping a lab and redeploying (UX-07, UX-16, UX-17), and restarting a device, which loses what was not captured (F50). A password is typed twice before it locks the switches or seals an export, because it cannot be recovered (F48, D13). |

### 9.4 Robust

| Clause | WCAG criterion | Level | Status | Evidence and remarks |
|---|---|---|---|---|
| 9.4.1.1 | 4.1.1 Parsing | A | Supports | The DOM is generated by React, which cannot produce unbalanced or malformed markup. WCAG 2.2 treats this criterion as always met for HTML. |
| 9.4.1.2 | 4.1.2 Name, role, value | A | Not evaluated (D10) | Native controls and ARIA roles are used, and axe finds no violation; a collapsible section's heading button carries `aria-expanded` and `aria-controls` (F43), and ⓘ carries `aria-pressed` and the name "Explain the buttons" (F44). Confirming them needs a screen reader. |
| 9.4.1.3 | 4.1.3 Status messages | AA | Not evaluated (D10) | Status messages go to a live region (frontend test "announces edits in a live region"); whether they are announced can only be confirmed by a screen reader. |

## Clause 12 — Documentation

| Clause | Requirement | Status | Evidence and remarks |
|---|---|---|---|
| 12.1.1 | Accessibility and compatibility features | Supports | `docs/USAGE.md` §7 lists the accessibility features, what is tested and how, and that screen readers are out of scope. |
| 12.1.2 | Accessible documentation | Supports | Plain Markdown text, readable at any size and in any viewer. |

## Open

- **The six D10 criteria** stay not evaluated unless screen readers return to scope.
