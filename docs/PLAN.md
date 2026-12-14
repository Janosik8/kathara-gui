# Kathara GUI — Development Plan

**Living document.** It tracks what was planned against what actually exists, and it is
expected to change as the application teaches us things. Superseded decisions are struck
through rather than deleted, because the reason something changed is usually worth more
than the decision itself.

- **Last updated:** 2026-10-30
- **Current phase:** every MUST closed (2026-10-27), and on 2026-10-29 every remaining
  requirement either built or dropped by the user (D11). Phase 7 (release, evaluation) and
  the thesis text remain; the text is not begun.
- **Maintaining it:** update the phase table and the capability matrix at the end of each
  phase; add to Decisions when a choice is made that a future reader would otherwise
  question; add to Findings when reality contradicts the plan.

Status legend: ✅ done · 🔨 in progress · ⬜ not started · 🚫 out of scope (deliberate)

---

## 1. What this project is

Building network labs in Kathará means hand-editing `lab.conf`, `.startup` scripts and FRR
configs. The real pain is **iteration**: an instructor writes an exam, decides it is too easy
or too hard, and redoes the addressing plan and collision domains by hand — repeatedly.
Students hit the same wall turning a topology idea into working files.

This tool replaces that loop with a visual editor that owns the files, deploys with one
click, and pulls running configuration back out of live containers.

> Engineering thesis, Teleinformatics, AGH University — Jan Ogiegło

> **What is not published with this file.** One document the record refers to is
> kept with the private repository: `bugs/`, the reported defects and the
> requests that became requirements. References to it below point at material
> that is not here. The test procedure and the conformance table, which this
> note used to name as well, are published alongside this file as
> [`docs/TEST-PROCEDURE-WINDOWS.md`](TEST-PROCEDURE-WINDOWS.md) and
> [`docs/CONFORMANCE.md`](CONFORMANCE.md); the thesis cites them directly.
> Everything else the record describes is in this repository.


### Prior art, and the gap

Cite these in the thesis; do **not** claim nothing exists.

| Tool | Does | Doesn't |
|---|---|---|
| Netkit-Lab-Generator (official) | form-based config, topology graph preview | no drag-drop, no deploy, no config retrieval |
| NetGUI-Kathará | topology design, 3D viz export | no live state |
| Katharsis | start/stop labs, container shell | no editor |
| net-vis | parses `lab.conf` → visualization | read-only |

**The gap:** nothing combines drag-drop editing + one-click deploy + live config extraction
+ accessibility. That combination is the contribution.

---

## 2. Capability traceability

The nine capabilities from the thesis specification, mapped to where they are built.
Useful for the biweekly supervisor check-ins.

| # | Capability | Phase | Status | Notes |
|---|---|---|---|---|
| 1 | Visual topology & addressing design | 2, 3 | ✅ | editor and addressing assistant both complete; devices dragged from the palette onto the canvas (F52); host parts beside the interface labels, behind a switch (F53); link labels slid along their links (F55); text labels placed anywhere, sized (F56) |
| 2 | Iterative development, variants | 5 | ✅ | round trip, reopen and foreign import done; zones (F49); variants dropped, Save as instead (D11) |
| 3 | Automated configuration & deployment | 1, 4 | ✅ | generation and one-click deploy both done |
| 4 | Infrastructure verification & diagnostics | 4 | ✅ | pairwise ping per collision domain |
| 5 | State extraction & scenario management | 5 | ✅ | capture → zip → reopen → redeploy, proven end to end |
| 6 | Accessibility & usability (EN 301 549) | 2, 6 | ✅ | every ACC requirement done; conformance table `docs/CONFORMANCE.md` (partial, by D10) |
| 7 | Real-time collaboration | — | 🚫 | seam only; master's thesis material |
| 8 | Feature toggling / exam mode | 3, 6 | ✅ | enforced, stored in the scenario folder, set in the Feature switches section, sealed on export (F48); the author's lock, removed as unenforceable (F51), restored by the user as a deterrent (D13, F54) |
| 9 | Auto-layout for legacy imports | 1, 5 | ✅ | layered, crossing-minimising, measured; BGP labs by autonomous system (F49) |

### Scope boundary

Capability 7 and the AI assistant are **deliberately not implemented**. The supervisor
reviewed the original MoSCoW list and said *"it is too much"*, directing toward capabilities
1–5 plus usability, and calling the AI chat interface *"an addition, outline for a master's
thesis"*. Neither should need a rewrite of the editor to add later:

- **Collaboration — the substrate is built.** `store/operations.ts` applies discrete,
  described edits through a pure reducer, which is what Yjs or any CRDT would mount onto.
  This is real code, exercised by the undo history (NFR-13).
- **AI — nothing is built, and nothing should be.** No `AIProvider` protocol exists; writing
  an empty one would be a stub pretending to be a seam. The claim worth making in the thesis
  is only that the same operation log is the natural interface for an assistant, because a
  proposed operation goes through the validation and undo that already exist.

*Neither bullet should be written up as an implemented feature. Checked against the tree on
2026-09-10: the reducer exists; there is no AI code, and no WebSocket channel yet.*

---

## 3. Architecture as built

```
  User's browser (Chrome / Edge / Firefox / Safari)
   React + TypeScript, pre-built static assets
    React Flow → canvas    axe-core → a11y CI
    (an xterm.js terminal and PDF.js manuals were planned, FR-32, FR-34; dropped, D11)
              │
              │ HTTP, 127.0.0.1 only, token-gated
              ▼
   Python FastAPI  (installed via uv/pip, serves the SPA too)
    domain/   pure logic, no I/O — fully tested
    kathara/  adapter over the Kathara Python API
    project/  the scenario folder: lab directory, settings, zip I/O
              │
              ▼
   Docker daemon → Kathara containers
```

```
src/kathara_gui/
  main.py              FastAPI app; loopback + token + Origin guard          ✅
  cli.py               `kathara-gui` entry point; ephemeral port, opens browser ✅
  fsutil.py            write_text_lf — the CRLF guard                        ✅
  domain/              PURE: no Docker, no filesystem, no network
    model.py           Topology / Node / Interface / CollisionDomain         ✅
    naming.py          cross-platform-safe device names                      ✅
    codec/labconf.py   Topology ⇄ lab.conf, incl. position comments          ✅
    codec/startup.py   .startup generation, and parsing one back on import   ✅
    codec/frr.py       (dropped: `daemons` is read in project/scenario.py,   ✅
                       and frr.conf is carried verbatim, never parsed)
    layout.py          layered, crossing-minimising auto-layout              ✅
    drift.py           what changed since the lab was deployed (FR-21)       ✅
    addressing.py      IP allocation + conflict detection                    ✅
    asgroups.py        BGP autonomous systems as groups of devices (F49)     ✅
    areas.py           OSPF areas, per interface, as groups of devices (F59) ✅
    clusters.py        laying groups out, and zones round them (F49, F59)    ✅
  kathara/
    connection.py      Kathará's manager, reconnected after a Docker restart ✅
    readiness.py       stdin-free startup waiting                            ✅
    runner.py          deploy / undeploy / status / conflict detection       ✅
    state.py           vtysh config → files; live addresses → the model      ✅
    diagnostics.py     exec ping across direct links                         ✅
    reconciler.py      (folded into runner.status; no separate module)       ✅
    probe.py           preflight: Docker? Kathara? WSL2?                     ✅
  project/
    labdir.py          writes the Kathara lab tree                           ✅
    scenario.py        the folder as document: save/load/export/import        ✅
    examlock.py        the author's lock on the switches; sealed .kgx (F48, D13) ✅
  features.py          feature-toggle gate (exam mode)                       ✅
  api/                 topology, addressing, lab, project, preferences       ✅
  project/session.py   the open scenario, its folder and its dirty flag      ✅
frontend/src/
  store/operations.ts  pure reducer over described edits (D4)                 ✅
  store/alignment.ts   align and distribute a selection                       ✅
  a11y/TopologyTree.tsx  the accessible interface to the canvas               ✅
  canvas/TopologyCanvas.tsx  React Flow canvas                                ✅
  canvas/DeviceNode.tsx  device with labelled interface attachment points     ✅
  canvas/layout.ts     which face each interface sits on                      ✅
  panels/              palette, inspector, addressing, domains, lab           ✅
  panels/ScenarioPanel.tsx  save, open, export, import, capture               ✅
  panels/LabTitle.tsx  the scenario name, edited in the header                ✅
  panels/PanelResizer.tsx  ARIA separator: drag or arrow keys                 ✅
  panels/PanelSection.tsx  collapsible, movable panel sections (F43)          ✅
  panels/PanelToggle.tsx  hiding a whole side panel and showing it (F57)     ✅
  panels/Explain.tsx   explanations behind ⓘ (F44)                            ✅
  panels/ScenarioDrawer.tsx  the scenario's details, under the header         ✅
  canvas/addresses.ts  the host part of an address, cut at its octet (F53)    ✅
  canvas/SegmentEdge.tsx  a link to a shared segment's node                   ✅
  canvas/LinkEdge.tsx  a two-device link, its label slid along it (F55)      ✅
  canvas/linkLabel.ts  the label's place on the curve, nearest point (F55)   ✅
  canvas/icons.ts      the device pictures (F46)                              ✅
  canvas/ZoneNode.tsx  a zone: rectangle, ellipse or cloud, resizable (F49)   ✅
  canvas/zones.ts      zone geometry: fit round devices, next id              ✅
  panels/ZonesPanel.tsx  add, name, reshape, fit and delete zones             ✅
  canvas/TextNode.tsx  a text label on the canvas (F56)                       ✅
  canvas/texts.ts      where a new text label goes; its font sizes (F56)      ✅
  panels/TextLabelsPanel.tsx  add, word, size and delete text labels (F56)    ✅
  panels/ExamPanel.tsx  the feature switches and their lock (FR-28, F48, D13)  ✅
```

---

## 4. Phases

| # | Phase | Est. | Status |
|---|---|---|---|
| 0 | Vertical spike + CI | 1 wk | ✅ |
| 1 | Domain core + codec | 2 wks | ✅ |
| 2 | Topology editor | 3 wks | ✅ |
| 3 | Addressing | 1.5 wks | ✅ |
| 4 | Deploy, diagnostics, terminal | 2.5 wks | ✅ (the terminal dropped, D11) |
| 5 | State extraction + scenario packaging | 2 wks | ✅ (variants and the PDF manual dropped, D11) |
| 6 | Accessibility hardening + exam mode | 2 wks | ✅ (the browser matrix not recorded, D14) |
| 7 | Release, docs, evaluation | 1.5 wks | ✅ (docs, conformance table and install scripts; release, wizard and evaluation not done, D14) |

**~15 weeks total.**

### Where the schedule actually stands — 29 October 2026

Roughly **six and a half weeks to the 15 December deadline**. The estimate above has long since stopped
describing how the work went: phases 4, 5 and 6 advanced together, driven by testing
against real use rather than in sequence. **No MUST is outstanding.** *Since D11 (the same
day) every requirement is built or dropped, so the next sentence is history. Since D14 (2026-11-08)
nothing is left in the repository: Phase 7's release, wizard and evaluation and Phase 6's
browser matrix were closed as not done, by decision.* What remained was the
SHOULD and COULD features listed under each phase, Phase 7, and the thesis text itself.

*ACC-05 (200% zoom) closed on 2026-09-19. NFR-01 closed on 2026-10-27: the browser pass in
`docs/TEST-PROCEDURE-WINDOWS.md` reached 117 of 121 steps and the tester accepted it as the
Windows run. ACC-09 closed the same day: `docs/CONFORMANCE.md`. No MUST is outstanding.
The procedure, grown to 139 steps with the features built since, was completed on
2026-11-01: 137 passed, the other 2 are *not built* (D11), and no defect was reported.
Three steps added since (9B.3 and 9C.2 for F59, 9B.4 for F60) were run by 2026-11-05 and
passed, so it stands at 140 of 142.
ACC-08, the VoiceOver and NVDA passes, was on
this list until 2026-10-25, when D10 put screen readers out of scope.*

The Windows machine was an open item from Phase 0 and the critical path until 26 September,
when the project moved onto it. Its first two days found six defects that no other check
could have (F18, F20–F22, and the Ctrl+C traceback), all of the same kind: something
correct in principle that did not survive a real Windows console. The manual run in
`docs/TEST-PROCEDURE-WINDOWS.md` found the rest, and was completed: 140 of 142 steps
passed, the other 2 dropped (D11).

The second thing the plan understates is the **evaluation** in Phase 7 — "time to build a
lab, GUI versus by hand, plus the accessibility results". That needs people, and finding
them takes calendar time rather than working time. It is the part of an engineering thesis
that most often gets cut for lack of a week, and it is the part that turns a working
program into a defended claim. *Not done, by the user's decision (D14, 2026-11-08).*

### Phase 0 — Vertical spike + CI ✅

*Planned:* prove the Kathara integration path before building any UI; stand up a 3-OS CI
matrix and an install smoke test.

*Delivered:* `scripts/spike_vertical.py` passes against a real Docker daemon — deploy →
`exec` ping (3/3 packets, 0% loss) → `retrieve_files` pulled a file generated at runtime
inside the container → undeploy. **No `docker-py` fallback needed.** Package scaffolding,
FastAPI app with the security guard, CI matrix, install smoke test.

*Deviations:* used a standard `src/kathara_gui/` layout rather than the planned
`backend/app/` — it packages correctly for `uv tool install` and avoids import shadowing in
tests.

### Phase 1 — Domain core + codec ✅

*Planned:* typed model, `lab.conf` codec both directions with position comments, `.startup`
generation, golden-file tests.

*Delivered:* `domain/model.py`, `domain/codec/labconf.py`, `domain/codec/startup.py`,
`project/labdir.py`. Validated three ways rather than against our own parser alone:

1. **Round-trip** — a hand-written legacy lab survives parse→serialize→parse unchanged;
   serialization is idempotent, so saving an unedited lab produces no diff churn.
2. **Kathara interop** — `LabParser.parse()` reads our generated labs and sees the intended
   machines, links, wiring and images, while ignoring the `# kgui:` block entirely.
3. **Live deploy** — a codec-generated lab deploys and its routers ping each other using
   addresses that came from the model.

*Deviations:* added `Node.extra_options` (not planned) to pass through `lab.conf` options the
model does not interpret; added forgiving import with warnings rather than exceptions.

### Phase 2 — Topology editor ✅

**Done**

- Backend topology API — read / replace / reset / import `lab.conf` / export `lab.conf`,
  with model validation surfacing the domain's own wording rather than a generic 422.
- `project/session.py` — the edited document, mutex-guarded, one obvious place to change
  when collaboration arrives.
- Frontend toolchain: React 19.2, Vite 8.2, TypeScript 7, Vitest 4, `@xyflow/react` 12.11.
  Builds straight into `src/kathara_gui/static/`; wired into CI with type check, tests and
  an uploaded build artifact.
- **Operation-log store (D4)** — `store/operations.ts` is a pure reducer over described
  operations; `store/topology.ts` adds snapshot undo/redo. Fully tested without React.
- **Canvas** — React Flow, drag to move (committed on drag *end*, so undo stays useful),
  selection, grid snap. A collision domain with exactly two members draws as a direct edge;
  three or more get an explicit domain node, because a Kathara collision domain is a shared
  medium and drawing it as a cable would be a lie.
- **Accessible tree** — ARIA tree with roving tabindex, arrow/Home/End navigation,
  expand/collapse, Enter to select, Delete to remove. Announces each interface's
  *neighbours*, so the graph structure is available without sight rather than merely
  enumerated. Two axe-core audits, clean.
- Live regions (polite for edits, assertive for errors); `describe()` lives beside the
  operations so no new operation can ship unannounceable.
- Theme tokens with `prefers-color-scheme`, `prefers-contrast` and `prefers-reduced-motion`
  support; status never encoded by colour alone.

- **Link creation** — a Packet-Tracer-style **connect mode**: turn it on, click one device,
  click another, and a link appears. The mode persists so several links can be drawn in a
  row, and Escape always leaves it.
  *Superseded: a two-dropdown ConnectForm, and drag-between-handles on the canvas. The form
  tested well in isolation but read as counter-intuitive in use — a topology editor should
  let you draw, not describe. Both were removed rather than left as a third path.*
  The same mode drives the tree via Enter, so pointer and keyboard users share one mental
  model instead of separate mechanisms. Mode state is an `aria-pressed` toggle with a
  running instruction in prose, and the half-made link is announced ("first end of the new
  link"), not just highlighted.
  Either end may be a **device or a collision domain**, so a third device joins a shared
  segment by clicking the device and then the link. A two-member domain has no node of its
  own, so the link itself is the click target; keyboard users pick the domain from an
  interface row, which already names it.
  *Known gap:* the tree has no pointer affordance for expanding a device — expansion is
  `ArrowRight` only. In connect mode a click picks the row rather than expanding it, so a
  mouse user reaches domains via the canvas. A disclosure control would close this.
- **Inspector** — name, kind, image, memory, daemons and per-interface addresses. Text
  fields commit on blur or Enter, never per keystroke, so one rename is one undo step.
  Enabling any protocol daemon also enables `zebra`.

- **Multi-select** — `aria-multiselectable` tree and canvas, Ctrl/Cmd to extend, matching the
  platform convention. Selection is pruned automatically when an edit or an undo removes a
  device, so an alignment can never act on something that no longer exists.
- **Arrange** — align left/right/top/bottom, centre on either axis, distribute horizontally
  or vertically. Pure functions returning a position map, applied as one `moveNodes`
  operation so a whole alignment is one undo step. An alignment that would change nothing
  returns an empty map and dispatches nothing, rather than creating an empty undo entry.
  Controls are disabled with the reason stated until the selection is large enough.
- **Delete** — from the tree (per the ARIA pattern), from the toolbar, and via the Delete
  key, which is suppressed while the user is typing in a field.
- App-level integration tests driving the application as a keyboard user would.

**Findings**

- Linking two devices is modelled as a single `link` operation rather than two `connect`s,
  so one user intent is one undo step.
- **The original `--border` token failed WCAG 1.4.11 in both themes** (1.59:1 light,
  1.45:1 dark), so every button, input and canvas control had an effectively invisible
  boundary. Surfaced by a user noticing the zoom controls, not by any automated check.
  Fixed with a two-tier system: `--border` separates areas, `--border-strong` bounds
  anything interactive and clears 3:1 on every surface it is used against.
  `tests/test_contrast.py` parses the real token values out of `styles.css` and asserts the
  ratios, so the palette cannot drift back. It does not prove *rendered* contrast — only
  that the palette is sound — so the manual browser pass stays.
- **axe-core cannot check colour contrast under jsdom** — it needs a real canvas. The
  automated audits therefore cover structure, naming and roles only; contrast must be
  verified in a real browser in Phase 6. Do not read a clean headless axe run as a contrast
  pass.

Verified end to end: `kathara-gui` serves the built SPA, assets load, and the API answers
with the session token.

### Phase 3 — Addressing ✅

`domain/addressing.py` splits the work in two. **Allocation** proposes subnets per collision
domain and hosts per interface, preserving anything set by hand unless asked to renumber —
the tool assists the designer rather than overruling them. **Validation** reports seven
problem classes, led by the one the specification singles out: two different subnets on one
collision domain, the failure where every interface is up, every address is individually
valid, and nothing can reach anything.

Also handled: duplicate addresses, addresses outside the planned subnet, overlapping
subnets, network/broadcast used as a host (with `/31` correctly exempt per RFC 3021),
unparseable addresses from an imported lab, and missing addresses as a *warning* rather than
an error.

The UI validates as you type, debounced. The rules run **on the server** rather than being
reimplemented in TypeScript, via a stateless `POST /check` that takes the in-browser
topology — otherwise the editor and the exported lab could disagree, and a student would be
told something different from what the instructor's export produces.

**Capability 8 arrived early.** The plan put feature toggling in Phase 6, but the calculator
had to be disableable from the start, so `features.py` is built and enforced now: a
withdrawn feature returns 403 and changes nothing. Phase 6 adds the editing interface and
persists the flags into the scenario folder.

**Findings**

- `allocate` silently did nothing when an interface referenced a collision domain that was
  not in `collision_domains` — a topology can legitimately arrive that way over `PUT`. The
  references are the source of truth, so it registers the domain instead.
- Background validation initially shared a `busy` flag with allocation, which disabled the
  Assign buttons for 400ms after *every* edit and made them feel dead. The two states are
  separate.
- **Allocation wiped the canvas.** `/allocate` ran against the *session* topology, which is
  empty until the user saves, and the editor then adopted the empty result. The same
  client/server divergence had already been identified and solved for validation via the
  stateless `/check` endpoint — the reasoning simply was not carried across to allocation.
  Both now take the caller's topology.
  The frontend test missed it because the mock returned a fixed correct-looking response
  rather than echoing its input; a mock that does not honour the real contract cannot catch
  a contract bug. It now echoes, and asserts the topology is actually sent.

### Phase 4 — Deploy, diagnostics, terminal ✅

**Done**

- `kathara/probe.py` — environment preflight reporting a *remedy*, not just a fault. The UI
  shows blockers and refuses to offer Deploy.
- `kathara/runner.py` — deploy / undeploy / status, through the **generated files on disk**
  so what runs equals what an export produces. `status()` reconciles against Docker rather
  than trusting the last action.
- `kathara/diagnostics.py` — pairwise ping within each collision domain (Capability 4);
  unaddressed links are *skipped*, not failed.
- `kathara/connection.py` — every module takes Kathará's manager from here. It pings the
  daemon first and reconnects when a Docker restart has killed the pooled connections (F36).
- `api/lab.py` — probe, status, deploy, undeploy, verify, features. All plain `def`, so
  FastAPI runs the blocking Docker work in a threadpool.
- `LabPanel` — deploy controls, per-device state, link results, the lab directory and a
  copy-able command to open a shell on a chosen device (`docker exec`, since F20).
  Every state is a glyph **and** a word, with border thickness varying as well as hue.
- Workspace: labs are written to `./kathara-labs/<name>` beside the launch directory,
  `--workspace` overrides, and a saved lab deploys from its own folder.
- Deploy asks before stopping anything already running, and warns when another lab holds
  the name.

**Remaining (all closed)**

- ~~xterm.js terminal over WebSocket (`connect_tty`), FR-32.~~ Dropped by the user, D11;
  **Copy command**, in the Laboratory panel, copies the `docker exec` command instead.
- ~~Redeploying a single device (FR-19).~~ Built on 2026-10-29: **Restart** in the
  Laboratory panel, F50.
- ~~Noticing an external `kathara lclean` while the editor sits completely idle.~~ Answered
  by D9: the design is locked while deployed, and **Check for changes** asks Docker on
  request. Still no timer, for NFR-11.
- **First Windows run, 2026-09-26: the whole stack works.** The human pass in the browser
  followed and was accepted on 2026-10-27 (NFR-01). Windows 10 Pro 19045, Docker Desktop
  29.8 (WSL2, Linux containers), Python
  3.14.7 (chosen by uv; nothing actually pins 3.13, whatever F2 says), Node 24.
  - `uv sync`, `npm ci`, `npm run build`, the frontend suite, the unit tests and ruff all
    pass.
  - **All 32 Docker integration tests pass**, after a detour through a full disk and the
    images it damaged (F18).
  - The acceptance run in §9 passed against the real server on this machine, driven over
    the same HTTP API the interface uses: the server serves the built SPA and refuses a
    missing token (401) and a foreign Origin (403); the probe reports the environment;
    allocation addresses an OSPF triangle and the checker flags a planted mismatch; the
    saved files contain no CRLF; deploy takes 3.5 s and a status check 0.26 s; all three
    links verify; an address changed inside r1 is reported by the on-request check; capture
    brings it onto the canvas, writes r2's hand-typed `ospf router-id` to `frr.conf`,
    regenerates `r1.startup` and leaves no drift (bug 20 confirmed fixed against real
    containers); stop, reopen (positions restored) and redeploy, and both changes are still
    there. OSPF configured by hand in `vtysh` converged in 46 s and survived capture, stop
    and redeploy.
  - The API-driven run found no Windows-specific defect. Paths with spaces and
    backslashes, LF output, the npipe Docker connection and the Kathará Python API all
    behaved. **The first minute of the run by hand found one immediately (F20):** the
    panel's shell command could not work on Windows. Fixed the same day.
  - ~~**Still to do by hand:** the rest of the run, clicking through the interface in a
    browser, keyboard-only.~~ Done: `docs/TEST-PROCEDURE-WINDOWS.md`, accepted 2026-10-27. The API run proves the machinery; it cannot prove the interface
    is usable, as F20 showed.
  - ~~Stopping the server leaves a deployed lab's containers running, which contradicts
    §9's "Ctrl+C leaves no orphaned containers".~~ Decided on 2026-09-27, from the user's
    notes on test step 0.6: the containers **keep running on purpose**, and the
    application says so. See the D9 addendum. §9 is updated to match.

**Findings**

- Integration tests confirm diagnostics catch the specification's troubleshooting case: two
  interfaces up, both addresses individually valid, different networks, no connectivity.
- **A lab's identity is its *name*, not its directory.** `Lab.hash =
  generate_urlsafe_hash(name)` (`Lab.py:76`), so two labs called `untitled` in different
  folders are one lab to Kathará, and deploying one stops the other. An earlier commit
  message claimed the opposite; the test that appeared to prove it had given the two labs
  different names, so it demonstrated nothing about the same-name case.
  A routine redeploy and the destruction of an unrelated lab are indistinguishable from
  inside a deploy, so deploy now reports the conflict and changes nothing until confirmed —
  warning specifically when a device running under our lab name is absent from our topology,
  since that means something else holds the name.
- Test isolation bit twice: `mockClear()` leaves implementations in place, so a stubbed
  failure leaked into every later test. Defaults are re-established with `mockReset()`.
- **Every router was running `kathara/base`, which has no FRR.** `DEFAULT_IMAGES` and
  `Node.effective_image` existed in the model and were never called by anything; `serialize`
  writes an image line only when one is set, so Kathará fell back to its own default. The
  generated `/etc/frr/daemons` was being written into containers with no FRR to read it, and
  routing labs could not work at all. Fixed at creation rather than in `serialize`, because
  emitting `effective_image` would add image lines to imported labs that never had them and
  break the non-destructive round trip (FR-13).
- `Session.lab_dir()` used the session's own topology, but a deploy computes the directory
  *before* adopting the request — so every lab was written to a folder named after whatever
  was there previously, usually `untitled`. It now takes the topology being acted on.
- **Getting stats back from Kathará is not proof that a device is running.** `status` treated
  the mere presence of a `DockerMachineStats` object as "running" and never read its
  `.status` field, which Docker keeps populating after a container stops. A lab left
  overnight therefore reported itself healthy while every `kathara connect` answered with a
  409 "container is not running". Devices now carry an `exited` state, distinct from
  `stopped` because the container still owns its name and must be cleared before redeploying
  — see F6.

### Phase 5 — State extraction + scenario packaging ✅

the scenario folder and its zip export; running-config capture;
import/export; ~~variants~~ (dropped, D11); auto-layout for coordinate-less legacy imports;
~~PDF manual~~ (dropped, D11).

- ~~`project/kgui.py` — the package format.~~ Deleted, see below. Zip holding `kgui.json`, an authoritative
  `topology.json` and the generated `lab/` tree; fixed timestamps so the same scenario saves
  byte-identically. Extraction refuses any member escaping `lab/`, because opening a
  submitted exam is exactly the case where a hostile archive would land.
- `kathara/state.py` — running-config capture ✅. Proven against live containers:
  configure `router bgp 65099`, capture, undeploy, deploy, and the ASN is still there.
- **The `.kgui` package was deleted.** `lab.conf` already round-trips the entire model, so
  the package's `topology.json` was a *second* source of truth — and it silently won over an
  edited `lab.conf` inside the same archive. The scenario folder is now the document,
  `kgui.json` sits inside it for the exam toggles, and the export is a plain zip anyone can
  unpack. One format, one source of truth, and a file a student can read without the tool.
- `project/scenario.py` — the folder as document: save, load, export, import ✅.
- `domain/layout.py` — layered crossing-minimising auto-layout ✅.
- `api/project.py` — the router that makes both reachable ✅. Save and Open within the
  workspace, Download and Upload for scenarios crossing the machine boundary, capture, and
  `lab.conf` import/export. This is what FR-11/12/14/24/25/26 actually required: a format
  nobody can invoke satisfies none of them.
- `panels/ScenarioPanel.tsx` — the interface for all of it ✅.
- Not started: variants (FR-15), PDF manual, lab library.

**Findings**

- **A macOS Finder zip would not import.** Right-click-Compress adds a parallel `__MACOSX`
  tree of resource forks, which made the archive look like it had two root folders, so the
  wrapping directory was not stripped and the import was refused as "not a Kathará lab".
  Reported as simply "import zip does not work"; the archive was fine and the reader was
  wrong. Junk entries are now discounted before the wrapper is worked out, and the
  unwrapping descends rather than peeling one layer, so a folder zipped twice also opens.
  Found alongside it: a directory entry in an archive crashed the extractor with an
  `IndexError` — a 500 where a refusal belonged.
- **Nothing said the canvas had drifted from the running lab (FR-21).** Change an address,
  press Verify links, and the results describe the old one. Both halves are correct —
  diagnostics ping real containers — but the silence made a correct answer look like a
  fault. The session now keeps the topology as deployed and the difference is listed in
  words, since the useful question is *which* thing differs, not whether something does.
- **Imported collision domains had no subnet.** Kathará's format records which devices share
  a domain, not what network it is, so an imported lab showed a bare `K` where it should
  have shown `K · 10.10.0.0/24` — on the panel and on the diagram, which already knew how to
  draw a subnet and simply had none to draw. Derived from the members' own addresses, but
  only where they agree: a domain carrying two different networks is the specification's
  headline fault, and inventing a subnet for it would hide the thing the user must see.
- **Importing a lab appeared to lose its configuration.** A Kathará lab keeps its addressing
  in `<device>.startup` and its daemons in `<device>/etc/frr/daemons`, so reading only
  `lab.conf` produced a topology the addressing validator reported as unaddressed — while
  the addresses sat on disk beside the file being read. Both the modern `ip address add`
  and the Netkit-era `ifconfig … netmask …` forms are now parsed back into the model.
- **Capture did nothing for a PC.** A host runs no routing daemon, so `vtysh` has nothing to
  report; its addressing lives in `.startup`, which is *generated from the model*. Writing
  that file directly would be overwritten by the next save, so the capture reads live
  interfaces into the model instead and lets the file follow.
- **A renamed or deleted device left its files behind.** `write_lab` overwrites what it
  generates and preserves everything else, which is right for a manual or student notes but
  meant `r1.startup` and `r1/etc/frr/frr.conf` outlived `r1`. `lab.conf` was correct so
  deployment was unaffected, but an exported scenario carried a device that no longer
  existed and reimporting brought it back. Pruning is keyed on the *previous* `lab.conf`
  rather than on what is lying in the directory: Kathará only copies a folder into a
  container when it is named after a machine, so a `docs/` folder is inert to Kathará and
  must stay inert here — deleting by pattern would eat a student's notes.
- **The header "Save" button was writing nothing to disk.** It called `PUT /api/topology`,
  which pushes the document into the server's memory — so a user who pressed Save, saw
  "Saved", and stopped the process lost the work. It now writes the scenario folder.
- **A package is a file and a lab is a directory.** `Session.mark_saved` set the path that
  `lab_dir` returns, so saving `exam.kgui` would have had deployment generate a lab *inside*
  a path that is not a directory. They are now separate, and opening a package points the
  lab directory at the extracted files so a resumed scenario deploys the configuration it
  was captured with.
- **The lab could not be renamed.** `setLabMetadata` existed in the reducer and nothing
  dispatched it, so the name was fixed at "untitled" for the life of a session. The same
  shape of defect as the router images and the package format: the capability was built and
  simply had no way in. It mattered more than a cosmetic field, because the name decides the
  lab directory, the saved file name and Kathará's identity for the lab — the conflict
  dialog advises renaming as the fix for a collision, which was impossible to act on.
- **Captured configuration has to come from `vtysh`, not `retrieve_files`.** The plan said to
  pull `/etc/frr/frr.conf` off the container. FRR keeps its live configuration in memory and
  that file only matches after someone runs `write memory`, which in a teaching lab nobody
  does — so reading it would have appeared to work while capturing a stale file or nothing.
  Asking the daemon for its running configuration also lands the result where Kathará copies
  from on the next deploy, so resume is capture-then-deploy with no restore step.

### Phase 6 — Accessibility hardening + exam mode ✅

*Planned:* high-contrast and CVD-safe themes; UI scaling to 200%; axe-core in CI; manual
VoiceOver **and** NVDA passes (dropped by D10, 2026-10-25); browser matrix;
server-enforced feature toggles.

**Done** — mostly as a side effect of taking the reported defects seriously rather than as a
dedicated phase:

- CVD-safe palette, with contrast asserted against the real stylesheet (`test_contrast.py`).
- Reflow to 200% zoom and to a 320-pixel viewport, likewise asserted (`test_reflow.py`).
- axe-core runs in the frontend suite on every commit — eighteen audits (counted 2026-10-30).
- Every pointer control has a keyboard equivalent, the panel dividers included.
- Feature toggles enforced server-side and carried in the scenario folder.

**Not done, by decision (D14)**

- Browser matrix — Chrome, Firefox and Safari were used throughout, but no run was
  recorded.
- ~~An interface for an instructor to set the toggles (FR-28). The gate exists and is
  enforced; nothing can change it from the defaults, which is the same
  built-but-unreachable shape that hid the router images, the package format and the
  scenario name.~~ The **Feature switches** section, 2026-10-29 (F48); called **Exam**
  until the user renamed it on 2026-10-30.

### Phase 7 — Release, docs, evaluation ✅

**ACC-09, the EN 301 549 conformance table, is written here and deliberately not before.**
*Written on 2026-10-27 as `docs/CONFORMANCE.md`: of the 50 WCAG 2.1 A and AA criteria in
clause 9, at first 30 supported, 12 not applicable, 7 not evaluated (six by D10, plus 1.4.12, not
yet tested) and one not supported, 2.1.4: the single key C could not be turned off. Fixed
the same day by a switch in the top bar (F42), so 31 supported and none failing. 1.4.12
was measured on 2026-10-29 and passed after one badge was made to grow, so 32 supported
and 6 not evaluated, all by D10. The exam lock (F48) the same day made 1.3.5 apply, and it
was supported, until the lock was removed the next day (F51) and 1.3.5 was not applicable
again: 32 supported, 12 not applicable. Restored with the lock on 2026-10-30 (D13): 33
supported, 11 not applicable.*
It is a document, not code, and it states what the finished interface does; writing it while
the interface is still changing would mean rewriting it with every change. The evidence it
will draw on is accumulating already — `tests/test_contrast.py` for 1.4.3 and 1.4.11,
`tests/test_reflow.py` for 1.4.10, the axe-core pass in the frontend suite for structure and
naming, and the tree view for 2.1.1. Under D10 it claims partial conformance: the criteria
that only a screen reader can confirm are marked not evaluated, out of scope by decision.


~~GitHub Release with pre-built frontend~~ (not done, D14: `install.cmd` / `install.sh`
build it, F45); per-OS install instructions incl. Docker/WSL2 setup (`docs/USAGE.md`);
~~first-run wizard~~ (not done, D14); ~~3–4 curated example labs~~ (dropped, D11);
~~evaluation chapter (time-to-build-a-lab GUI vs. manual)~~ (not done, D14), the a11y
results in `docs/CONFORMANCE.md`.

---

## 5. Decisions

**D1 — `topology.json` is the source of truth; `lab.conf` is a build artifact.**
*The `topology.json` half was superseded in Phase 5, when the `.kgui` package was deleted:
the model in memory is the source of truth while editing, and on disk the scenario folder,
with `lab.conf` carrying the whole model, is the document (see Phase 5 and `DESIGN.md` §5).*
Import works both directions, but the GUI never round-trips through text as its own storage.
That inversion is what makes iterative editing cheap.

**D2 — Node positions live in `lab.conf` comments.**
```
# kgui:node r1 pos=120,340 kind=router daemons=zebra,ospfd
r1[0]="A"
```
Kathara ignores comments, so the output stays an ordinary lab. A shared raw lab directory
keeps its layout with **no sidecar file** to lose. Verified against Kathara's own parser.

**D3 — Feature toggles must be enforced server-side.**
Exam mode that only *hides* the subnet calculator is bypassable from browser devtools in
seconds. The gate belongs behind the API.

**D4 — All topology edits are discrete operations, never direct mutation.**
An operation log over the store. This is the whole reason collaboration can be added later
without a rewrite. Costs nothing now.

**D5 — Generated files are LF-only, always.**
They execute inside Linux containers regardless of host. One `write_text_lf()` helper, with
a test asserting no `\r` in any generated artifact.

**D6 — Distribution is a Python package, not standalone binaries.**
*Superseded D6a: PyInstaller + Tauri producing signed `.app`/`.exe`.* Docker is already a
hard prerequisite, so anyone able to run Kathará can install Python. Dropping binaries
removed PyInstaller, Tauri, target triples, the binary build matrix, code signing and the
Apple Developer certificate — the largest risk in the plan — for essentially no loss in
reach. A Tauri wrap remains possible later and changes no application code.

> **The thesis description promised standalone executables.** The paragraph was rewritten
> on 2026-11-01 (§8, item 2) and the change shown to the supervisor.

**D7 — Unmodelled `lab.conf` options are preserved verbatim.**
Importing a hand-written lab and exporting it again must not silently delete `port`,
`sysctl` or `env`. Essential for migrating an existing scenario library.

**D8 — Import is forgiving.**
Unparseable lines become warnings, not exceptions. Refusing an entire messy legacy lab is
useless to someone trying to migrate.

**D9 — A deployed lab locks the design.** *Decided by the user, 2026-09-26.*
While a lab is deployed the canvas is read-only: every edit, whether from a button, a
shortcut, a drag or a tree key, goes through one guard in `App.tsx` that refuses it and
says why. Devices can still be selected and read. There are three ways out of the running
state:

- **Capture running state**: the containers' configuration is written to the scenario
  folder and shown on the canvas, and becomes the new baseline the lab is compared against.
- **Stop → Capture, then stop**: keep what was changed inside the containers.
- **Stop → Stop and discard container changes**: throw it away. The canvas stays at the
  last deploy or capture, which is all it can be, since it could not change in between.

*Superseded: a two-way drift warning, re-checked (debounced) after every canvas edit, with
the header turning colour whenever either side had moved.* It worked, but it asked the user
to reason about two sources of truth that could both change at once, and bug 20 showed how
easy that was to get wrong: capturing reported the capture itself as a difference. With the
canvas locked, only one direction is left, a change made inside a container. That is
checked **on request** ("Check for changes"), not on a timer. Polling every few seconds was
considered and rejected: it would load the host running the simulation (NFR-11) to answer a
question nobody had asked, and the question only arises after the user has been in a
terminal. Adding a check when the window regains focus remains an option if the button
turns out to be missed in practice.

The lock is enforced in the interface, not on the server. Unlike exam mode (D3) it protects
the user from confusion rather than from themselves, and the API already takes the caller's
topology on every lab call.

*Addendum, 2026-09-27 — labs outlive the application, on purpose, and it says so.* Stopping
the application does not stop its lab: that is what lets the page come back locked after a
restart. But someone pressing Ctrl+C could not see it. From the user's notes on the first
Windows test run (step 0.6):

- **At exit**, the application counts every Kathará device of the current user and, if any
  remain, says how many devices in how many labs are still deployed and how to stop them.
  The check is wrapped so that a late second Ctrl+C or an absent daemon can't turn a clean
  stop back into a traceback (F22).
- **"Stop every lab"** in the Laboratory panel runs Kathará's `wipe(all_users=False)`, the
  same as `kathara wipe`. It covers every lab of the current user, including ones this
  application never opened, and never another user's. As the user asked, it captures
  nothing and offers no save option. It asks once, stating how many devices in how many
  labs will stop, because UX-07 requires it. It is available while the design is locked,
  since it is a lab action, not an edit, and afterwards the design unlocks. On a machine
  without the Kathará CLI, like this one, it is the only practical way to clear
  everything.

**D10 — Screen readers are out of scope.** *Decided by the user, 2026-10-25.*
The application is not made, or verified, usable with a screen reader (NVDA, VoiceOver,
JAWS). That drops two requirements to *Explicitly out of scope*: **ACC-08**, the manual
VoiceOver and NVDA passes, and **ACC-02**, the graph conveyed non-visually. Users who are
deaf or hard of hearing need nothing from the application, because it makes no sound and
has no audio or video content.

What stays in scope is unchanged: keyboard operation (ACC-01), no status carried by colour
alone (ACC-03), contrast (ACC-04), 200% zoom and reflow (ACC-05), the reduced-motion and
contrast preferences (ACC-06), and the automated audit (ACC-07).

*What was built for screen readers stays in the code.* The ARIA tree, the live region and
the accessible names cost nothing to keep. axe-core goes on enforcing them, and the tree is
also the keyboard way to build a lab (ACC-01). They are kept, not claimed: nothing says they
work with a screen reader, because nobody has checked.

*Consequence for ACC-09.* The EN 301 549 conformance table is still written, but it states
**partial** conformance. Criteria that only assistive technology can confirm, such as 1.3.1
Info and relationships, 4.1.2 Name, role, value and 4.1.3 Status messages, are marked "not
evaluated — out of scope by decision (D10)", not claimed on the strength of the automated
audit alone.

> **The thesis specification promised to "adhere strictly" to WCAG 2.1.** It has been
> revised to match (`docs/DESIGN.md` Appendix A, Capability 6 and Capability 4 Scenario A), and
> the change was shown to the supervisor, as D6's was.

**D11 — What is not built, by decision.** *Decided by the user, 2026-10-29.*
Asked which of the remaining features to build, the user chose the exam lock (note 1, as
tamper-evident), the exam-switch screen (FR-28), zones with the BGP clusters (FR-10, test
9B.2), restarting one device (FR-19) and the NFR-11 measurement. Everything else is dropped,
not deferred:

- **Variants of a scenario (FR-15)** and **duplicating a group of devices** (test 2B.2):
  Save as already makes a variant.
- **A terminal inside the application (FR-32).** **Copy command** copies the `docker exec`
  command, which opens a real terminal with everything a terminal does.
- **Example scenarios shipped with the application (FR-33).**
- **A PDF viewer beside the topology (FR-34).**
- **The AI provider seam (NFR-14)**, and **autosave** (§8, item 0): both stay out.

They move to `REQUIREMENTS.md` §5 and are marked WON'T in its tables. The thesis should say
so rather than leave them unexplained, since FR-32 and FR-33 are in the specification.

**D12 — No lock on the exam switches.** *Decided by the user, 2026-10-30; superseded the
same day by D13, which restored the lock.*
The author's password on the switches (F48) is removed, because it promised what a local
application cannot keep (F51). What stays: the switches, set in the Feature switches section and
enforced by the server against the page (D3), and the sealed export, which does what it
claims. Exam restrictions in this application guide a student; they do not police one. An
exam that has to be policed needs machines the student does not control, which is a matter
for the lab room, not for this application.

**D13 — The lock on the exam switches is restored, as a deterrent.** *Decided by the user,
2026-10-30, superseding D12.* Re-reading the specification, Capability 8 Step 3 says that
"when students open the exam, these app capabilities are locked". Two stronger designs were
weighed with the user (F54): a policy file only an administrator can write, which does
enforce on lab computers a student does not administer, and an exam signed with an
instructor's private key, which defeats every file swap but not rebuilding the topology as
an ordinary scenario. The user chose the earlier lock (F48) as it was. It keeps a switch
from being changed in the application without the author's password, and shows the author
an edit made to `kgui.json` in place; it does not show a copy of the original put back
before handing in (F51), and every document that describes it says so.

**D14 — The repository work is finished; what is left undone stays undone.** *Decided by
the user, 2026-11-08.* Every requirement was built or dropped (D11), and the test procedure
passed 140 of its 142 steps, the other 2 describing features D11 dropped. Five items from the
original plan were never done, and are closed as not done rather than kept open:
- the **browser matrix** (Phase 6): Chrome, Firefox and Safari were used throughout, but no
  run was recorded;
- a **GitHub Release** with the frontend pre-built (Phase 7): the install scripts build it
  instead (F45);
- a **first-run wizard** (Phase 7);
- the **evaluation** (Phase 7), the time to build a lab with the application against by
  hand, which needed test users;
- **privileged mode run elevated** (F30): Deploy's check and message are tested, but no
  privileged container was started from the application running as administrator.
Nothing in the repository is open after this decision.

---

## 6. Findings that constrain the build

**F1 — Never call Kathara's `exec(..., wait=True)` from application code.**
It calls `select.select([sys.stdin], …)` so an interactive CLI user can press a key to skip
the startup wait. A web backend has no terminal stdin: it raises under pytest and would be
wrong when running detached. Use `kathara/readiness.py`, which polls Kathara's own
`/tmp/EOS` marker with `wait=False`.

**F2 — Python 3.12, 3.13 and 3.14 all work.** Originally assumed 3.14 was too new. CI
covers 3.12/3.13 on all three OSes and 3.14 on Linux. *Correction, 2026-09-26: this said
development was pinned to 3.13, but there is no `.python-version` and `pyproject.toml` only
bounds the range (`>=3.12,<3.15`). On the Windows machine uv chose 3.14.7, and everything
passes on it.*

**F3 — `get_lab_from_api` / `update_lab_from_api` exist** and are better state-reconciliation
primitives than the hand-rolled polling originally planned for Phase 4.

**F4 — `create_startup_file_from_string` takes the Machine object, not its name.**

**F6 — Docker does not restart Kathará containers, and stopped ones keep their names.**
Restarting Docker Desktop, rebooting, or letting the machine sleep leaves a whole lab
`exited`: still listed by `kathara list`, still holding every container name, but refusing
every connection. Two consequences the interface has to honour — a status check must read
each container's actual state rather than its existence, and a conflict check must count
exited containers, since deploying over one fails exactly as it would over a live one.

**F11 — A programmatic move is not a drag, and the difference is load-bearing.**
The canvas re-measures handle positions from a fingerprint of where they sit, and position
was deliberately excluded from it so that dragging would not force sixty re-measures a
second. That conflated *moving* with *dragging*: tidy layout, align and distribute all move
a device without a drag, and left the interfaces and links attached where the device used to
be until the user nudged it by hand. Position is now included and collapsed to a constant
only while a node is actually being dragged. The test that locked in the old behaviour —
"does not change when a node merely moves" — is a reminder that a test can preserve a defect
as faithfully as it preserves a feature.

**F10 — Barycentre ordering oscillates, so the best pass must be kept.**
The classical crossing-reduction step is usually described as if it converges. It does not:
measured on a dense twelve-node graph, the final sweep left seventeen crossings where the
plain breadth-first order it started from had four. Scoring every pass and returning the
best turns a method that can make things worse into one that cannot. Worth stating in the
thesis, because the textbook description omits it.

**F9 — Rooting a layered layout at the busiest vertex is the wrong choice.**
The obvious heuristic puts the *distribution* switches of a campus lab in the first row,
because each carries several hosts and so outranks the core router on degree. Rooting at the
graph's centre — the vertex whose furthest neighbour is nearest — reproduces how anyone
would draw it by hand: core, distribution, access.

**F50 — One device restarted from its files, the rest left running (FR-19).**
The requirement was marked "spike before promising it", because Kathará's API looked
lab-wide. It is not: `undeploy_lab` and `deploy_lab` both take `selected_machines`. The
spike, on this machine with a four-router lab: restarting r1 took **3.3 s** (stop 0.5 s,
start 2.8 s), r2's container kept its id, and a ping across r1's link worked afterwards.
The feared conflict with regenerating the lab directory did not appear: the design is
read-only while the lab runs (D9), so writing the lab again before the restart rewrites
only what the model owns, unchanged, and a hand-edited `frr.conf` is carried, not
replaced.

`runner.restart` refuses a device it does not know and one that is not running (an exited
device needs the lab deployed again), and reports the time taken. In the Laboratory panel,
**Restart** acts on the devices selected on the canvas and asks first, because what was
configured inside the container and not captured is lost, the same warning as Stop. Three
Docker tests cover it: only the chosen container changes, a file edited in the lab folder
takes effect, and the refusals. In the real application, driven through headless Chrome:
r1 clicked on the canvas, **Restart r1**, the dialog, confirm; "Restarted r1 from the lab
folder in 4.1 s", r1 in a new container and the other three in their old ones.

**F49 — Zones, and an imported BGP lab laid out by autonomous system (FR-10, 9B.2).**
A zone is a named rectangle, ellipse or cloud drawn behind the devices. As the supervisor
asked, it is independent of them: dragging a zone moves no device, and dragging a device out
of a zone leaves the zone where it is, so a zone means only what its author says it means.
It is stored in `lab.conf` as `# kgui:zone <id> shape=… pos=x,y size=w,h name=…`, beside
the position comments, so Kathará ignores it and the lab stays an ordinary one (NFR-05);
the name is percent-encoded so a space or `=` cannot break the line, and a damaged zone
line is dropped with a warning rather than failing the import.

On the canvas a zone is a React Flow node with `zIndex -1` and `elevateNodesOnSelect` off,
or selecting it would have drawn it over the devices. The minimap draws zones transparent;
drawn solid they hid the devices in it. Each change is one operation (add, update, remove),
so undo works per change as for devices (UX-06). From the keyboard, the **Zones** panel
does everything the pointer does: add round the selected devices, name, shape, fit,
delete.

The resize handles were hard to hit, the user found on 2026-10-30: React Flow draws them
10 px square and each edge as a 1 px line, and nothing beyond that catches the pointer. Each
corner now catches it over a 32 px square (WCAG 2.2's 2.5.8 asks 24 px) and each edge over a
16 px band. React Flow keeps the corners one size on screen at any zoom but not the edges,
which at zoom 0.59 shrank to 7 px; `ZoneNode` passes one screen pixel in canvas units to
the stylesheet as `--zone-px`, so the band stays 16 px. Measured in headless Chrome at that
zoom: a press 10 px outside the drawn corner and one 7 px outside the edge each resized the
zone, and in a forced-colours theme the edge is still drawn, in `CanvasText`.

For 9B.2, an import with no layout reads `router bgp N` from each device's `frr.conf` or
`bgpd.conf` (FRR or Quagga). With two ASes or more, each AS is laid out on its own with the
layered layout and placed side by side, inside a zone named `AS N`. A device without BGP,
such as a host, joins an AS when all its neighbours are in it; otherwise it stays outside.
Measured in the real application with a three-AS lab: three zones, AS 100, AS 200 and
AS 300, each round its own routers, and dragging one moved no device.

**F51 — The exam lock could be defeated without leaving a trace, so it was removed.**
*Its finding stands; its outcome was reversed the same day, when the user restored the lock
as a deterrent (D13, F54).*
Found by the user on 2026-10-30, a day after F48. Copy `kgui.json` before the exam; edit the
switches, or delete the lock, or replace it with a lock of your own made in a scenario of
your own; sit the exam with everything on; put the original copy back before handing in.
The instructor unlocks a file that really is the one they signed, and it reports intact.
The check could only ever see the file in front of it, and a file swapped back is
indistinguishable from one never touched. Simpler still, the application is open-source
Python on the student's machine, and `features.py` can be edited to ignore the switches.

No local mechanism closes this. A signed log of each session can be deleted or restored
from a copy like the file it records; anything the application can write, the owner of the
machine can rewrite, and the application itself is theirs to change. The claim F48 made,
"a student can edit their copy, but not without it showing", was false, and the procedure
step written to demonstrate it (8.5) would have passed while proving nothing.

So the lock is gone (D12): the four `/api/project/exam/*` endpoints, the password fields in
the Exam section, the signature in `kgui.json`, and `examlock.py`, whose sealing half is
now `project/sealing.py`. A scenario saved by the earlier build still opens: its
`exam_lock` is ignored and dropped by the next write (tested). The switches and the sealed
export stay, described for what they are. 1.3.5 in the conformance table is not
applicable again, since no field holds the user's own credential.

**F63 — `frr.conf` overrides the per-daemon files a `write` produces (2026-11-24).**
Measured in `kathara/frr:latest` while writing chapter 3, after the user asked why a
deployed container held no `frr.conf`. Three facts, each verified in the image rather than
reasoned about:

1. **The image ships no `frr.conf` and turns integrated config off.** `/etc/frr/vtysh.conf`
   is 35 bytes and holds exactly `no service integrated-vtysh-config`. A fresh container has
   only `daemons`, `support_bundle_commands.conf` and `vtysh.conf`.
2. **`write` therefore saves per-daemon files, never `frr.conf`.** On the user's deployed
   r1: `frr.conf` 144 B at 13:59 (deploy time) with `network 0.0.0.0/0 area 0` and nothing
   else; `ospfd.conf` 213 B at 14:00 with `area 3 stub` and `area 7 stub`;
   `ospfd.conf.sav` 200 B at 13:59 with only `area 3 stub` — two writes, each rotating the
   previous file into `.sav`, and `frr.conf` untouched throughout.
3. **On the next boot those per-daemon files are ignored when `frr.conf` exists.** Tested in
   throwaway containers: with `frr.conf` and an `ospfd.conf` carrying `area 3 stub`, the
   running configuration came up *without* the stub area; with the same `ospfd.conf` and no
   `frr.conf`, it came up *with* it. `/usr/lib/frr/frrcommon.sh` starts each daemon with no
   `-f` and then calls `vtysh -b`, which applies `frr.conf`; `daemon_prep` returns early
   (line 147) when `frr.conf` is readable, so the per-daemon files are not even created.

So `write memory` inside a Kathará FRR container fails three times over: it writes the wrong
files, those files die with the container, and even if they were rescued — through
`kathara-desktop`'s runtime filesystem browser, say — putting them back in the lab folder
would change nothing, because `frr.conf` is still there and wins. The file that survives is
the stale one; the file holding the work is ignored.

This is why the capture asks `vtysh -c "show running-config"` and writes the answer *into*
`frr.conf` (`kathara/state.py`), which was already right for a different reason — that file
is usually stale. It is also the mechanism behind the `kathara-desktop` row of the chapter-3
comparison: reaching a container's files is not the same as recovering its configuration.

No code change. `project/scenario.py` claimed `frr.conf` "is all `kathara/frr` reads", which
overstates it; the docstring now states the precedence rule and cites the image. Chapter 3
§3.3.3 and §3.6.2 were corrected to match.

**F62 — A daemon ticked on a Quagga router never started (2026-11-05).**
The user ticked BGP and RIP on bb0 of the imported Netkit lab (F60, `kathara/quagga`), typed
`router bgp 1` in `vtysh`, and `show running-config` did not show it. `etc/quagga/daemons`
said `bgpd=yes` and `ripd=yes`, but there was no `bgpd.conf` or `ripd.conf`. The image starts
a daemon only if its own file exists (`bgpd.service` has
`ConditionPathExists=/etc/quagga/bgpd.conf`, which the user's `systemctl start bgpd`
reported), and Quagga's `vtysh` accepts a command for a daemon that is not running and drops
it without a word. FRR has no such gap, because one `frr.conf` serves every daemon.

Measured in the image: with `bgpd=yes` and no `bgpd.conf`, `systemctl start quagga` starts
only zebra and ospfd, and `router bgp 1` is gone from `show running-config`. With a one-line
`bgpd.conf` and `ripd.conf` owned by root, bgpd and ripd start, and `vtysh -d bgpd` returns
`router bgp 1`. Saving now writes, for each Quagga daemon a Quagga router runs, a one-line
`etc/quagga/<daemon>.conf` if it has none ("Created by Kathara GUI so that Quagga starts
bgpd; a capture fills it"). An existing file is never touched. The daemon list moved to
`domain/model.py` (`QUAGGA_DAEMONS`, `Node.quagga_daemons`), shared by the save and the
capture. With ⓘ on, the Routing daemons group of a Quagga router says that a daemon runs
only once ticked and redeployed, and that until then `vtysh` drops its commands.

Verified on the user's own zip, `netkit-lab_ospf-multiarea.zip`, through the API against
Docker. The test imported it, ticked BGP and RIP on bb0, and deployed. `router bgp 1` and
`router rip` stayed in the running configuration, and a capture wrote them to `bgpd.conf`
and `ripd.conf`. After a stop and a deploy both were still running, and OSPF was `Full`
beside them. Two unit tests in `tests/test_legacy_import.py`, one Docker test
(`test_bgp_ticked_on_a_quagga_router_runs_and_is_captured`, 52 in all), one frontend test.
Procedure step 9B.4 was extended.

**F61 — Capture on a Quagga router wrote where only FRR reads (2026-11-04).**
The user imported the Netkit lab (F60, on `kathara/quagga`), typed `area 9 stub` on bb0 and
captured. The capture had asked `vtysh` for the whole running configuration and written it
to `bb0/etc/frr/frr.conf`, whatever the image. `kathara/quagga` never reads that file: each
Quagga daemon is its own process and reads `/etc/quagga/<daemon>.conf`, and
`etc/quagga/ospfd.conf` was unchanged. **The next deploy would have lost the captured change
without a word**, and every router of the lab had a stray `frr.conf`.

A Quagga router is now captured daemon by daemon. `vtysh -d <daemon> -c "show
running-config"` (checked in the image: Quagga's `vtysh` has `-d`) gives one daemon's
configuration, and it is written to that daemon's file, zebra always and then each enabled
daemon. A stray `etc/frr/frr.conf` or `etc/frr/daemons` beside it is removed. Quagga never
reads it, and the area reader would take it for the router's configuration. The capture
message names what was removed. The notes about addresses held in the routing suite say
"Quagga" and "its /etc/quagga files" for such a router, not "FRR" and "frr.conf". FRR
routers are captured as before.

Measured on a copy of the user's lab: `area 9 stub` typed in bb0, captured to
`bb0/etc/quagga/zebra.conf` and `ospfd.conf`, `bb0/etc/frr/frr.conf` removed, and after a
stop and a deploy `show running-config` on bb0 has `area 0.0.0.9 stub`.
`tests/test_state_capture_quagga.py` (3 tests, Docker faked) and one Docker test that
configures, captures and redeploys (`test_a_capture_on_quagga_survives_a_redeploy`, 51 in all).
Procedure step 9B.4 was extended with the same.

The full Docker run after F60 had one failure, `test_a_netkit_lab_runs_on_quagga` (49 of
50). It passed alone, with the deploy tests beside it, and in its own file of four. Its
output was filtered away, so the reason is not known. The full run was repeated with every
failure's output kept, and all 51 passed in 7 min 41 s. Most likely the first run's
convergence wait (90 s) ran out under load. It is recorded here in case it comes back. If
it does, its "never appeared" message will show which check timed out.

**F60 — Netkit and Quagga labs import with their routing, and every device with an image (2026-11-04).**
The user imported Netkit's `netkit-lab_ospf-multiarea` and saw its addresses, but no
daemons, no areas, no zones and no image. Netkit keeps Quagga's files in `<device>/etc/zebra`
(`daemons`, `ospfd.conf`), and the import read only `etc/frr/daemons`, and areas only from
`etc/frr` and `etc/quagga`. Loading the lab with the old code gave all eleven routers
`daemons=[]`, `image=None` and no zones. There was a worse problem behind the missing image. `lab.conf` gets
`[image]` only when a device has one, and `Node.effective_image` was used nowhere, so an
imported router with no image **deployed as Kathará's `kathara/base`, which has no routing**.

Three changes. **Recognised:** the daemons file and the routing files are read from
`etc/frr`, `etc/quagga` and `etc/zebra`, in that order, and any of them makes the device a
router. **Images:** a device with no image is given one on load. **Routing files in
`etc/zebra` or `etc/quagga` mean the lab was written for Quagga**, so such a router gets
`kathara/quagga`. Any other router gets `kathara/frr`, and a PC, server or switch gets
`kathara/base`, which is Kathará's own general image. The inspector shows the image and
`lab.conf` carries it. An image the lab names is kept. **Files moved where the image reads
them:** `kathara/quagga` reads `/etc/quagga`, so on import Netkit's `etc/zebra` is copied
there unchanged, and the Scenario panel names those routers (`scenario.adopt_legacy_routing`,
run on the staged copy in the workspace, never on the user's folder).

A router that names an FRR image but has only Quagga's files is the one case converted. It
gets `etc/frr/frr.conf`, with `zebra.conf` first and then each enabled daemon's file, plus
FRR's `daemons`. Each file's `hostname ospfd`, the telnet passwords and `log file
/var/log/zebra/…` (a folder the FRR image lacks) are left out. Netkit's `ospf cost 90` under
an interface becomes `ip ospf cost 90`, the only spelling FRR has, and `ospf router-id`
under `router ospf` is left alone. In every case the originals stay where they were.

The first version converted every router with no image to FRR, following the user's rule
that a router with no image gets FRR. The user then decided that `/etc/zebra` itself says
the image is Quagga, so a Netkit lab now runs as it was written. Converting was only
needed because the wrong image had been chosen.

A Kathará Quagga lab (`[image]="kathara/quagga"`) stays as it is. Saving one used to
replace its `systemctl start quagga` with FRR's, which that image lacks. Now a Quagga
image's startup starts Quagga, and its daemons file is written to `etc/quagga`.

Measured in containers. The user's lab came up on Quagga with its files unchanged. bb1 had
five Full adjacencies, and r2 (stub area 1.1.1.1) and r4 (stub area 3.3.3.3) had every
network and the stub default within 75 s. Converted to FRR in the first version, it had
come up the same way on FRR 10.5.3. The four area zones were drawn on import.
`tests/test_legacy_import.py` (13 tests), one API test, one frontend test, and
`tests/test_legacy_import_integration.py`. The integration file deploys a three-router,
two-area lab three ways, waiting for OSPF to converge: Netkit's layout on Quagga, Kathará's
Quagga layout, and Netkit's layout naming FRR, converted (3 Docker tests, 50 in all). The
first run failed with no adjacencies anywhere, because the test fixture had given every
router the same `ospf router-id`. That was a fault in the fixture, not the conversion.

Not read, and lost from `.startup` on a save as before: BIRD (`etc/bird/bird.conf`),
configuration typed in `.startup` with `vtysh -c`, and daemons started there by hand.

**F59 — Tidy layout and zones by OSPF area and BGP AS (2026-11-02).**
The user asked for Tidy layout to keep autonomous systems and OSPF areas together, drawn
as in their own labs `test-kgui-ospf` and `kathara-lab_ospf_frr-multiarea`: the backbone in
the middle, every other area beside it, the border routers in the backbone. They also asked
for zones round the areas, as a separate button and on import, as F49 already did for ASes.
The user decided three points. Tidy layout moves devices and never zones. The button draws zones
where the devices stand and moves none. **A router whose `frr.conf` says nothing about OSPF is
in no area**: its area cannot be known, so it is not guessed from its neighbours.

An area belongs to an interface: `network P area A` (P may be wider than the subnet, A plain
or dotted) or `ip ospf area A` under the interface. `domain/areas.py` reads both, longest
prefix first, and gives a border router to the backbone. A host or a switch takes its segment's area. The
others spread as in F49, but never through a router in no area. `domain/clusters.py`
lays areas out round the backbone, each above or below its border routers. ASes stay side by
side with their areas nested inside. A device in no area is placed beside what it is wired
to, not apart: placed apart at first, r4, r6 and r7 of `test-kgui-ospf` made 5 crossings,
where the plain layout makes 2.

Measured with `count_crossings`:

| Lab | User's own layout | Plain layered | Grouped |
|---|---|---|---|
| `test-kgui-ospf` | 0 | 2 | 0 |
| `kathara-lab_ospf_frr-complex` (AS 10 with four areas, AS 100) | 6 | 5 | 1 |

The kgui-test copy of `kathara-lab_ospf_frr-multiarea` has no `frr.conf`, only `daemons`, so
there is nothing to group it by; the complex lab is the same network with an external AS.
Checked in the running application against copies of both labs. Tidy layout said "Tidied the
layout by OSPF area: Area 0, Area 2". The button drew Area 0, moved the existing Area 2 round
r5, and left Area 1, Area 3 and Zone 1 alone (no device of theirs is known). The complex lab
imported without coordinates opened with AS 10 enclosing its four areas and AS 100 beside it.
`tests/test_areas.py`, 21 tests.

The user then reported that the zones were "not well suited": they enclosed border routers
whole, so r3's interface in Area 2 was drawn inside Area 0. In their own drawing of
`test-kgui-ospf` each border router sits on the edge of the zone, half in each area. An
area's zone (`clusters._area_zone`) now encloses its own devices and segments, which
`areas.area_edges` lists, and only reaches the centre of each border router's picture. A
segment that lies only between border routers is not padded, so it does not push the edge
past them. A segment with one device left on it is placed with the frontend's own stub
rule. The import draws its zones the same way, after the layout. Checked in the running
application on the user's tidied lab: Area 0's edge passes through r1, r2 and r3, and Area 2's
top edge through r3. Two more tests make 23.

The user then showed the result on `test-kgui-ospf-bad-zones`, by then with r4 configured
in Area 1. The layered backbone put r1 and r2, both border routers of Area 1, at
different heights, so Area 1's zone ran through one and wrapped the other, and overlapped
Area 0. Their rule: border routers of the same pair of areas stand on one line of the
zone, and a router in several areas stands on a corner. The backbone is now laid out as
a rectangle (`clusters._backbone_block`). Each other area is given a side
(`_sides`, a search over at most 4^6 assignments). The search never puts two areas of
one router on opposite sides. Each border router stands on the side facing its other
area, or on the corner between two sides. The areas go beside their sides, and those
between two corners make the backbone long enough to fit. A border router's zone edge
gets room beside it along the edge it stands on, unless it is in three areas or more
(a corner). Two smaller faults turned up on the way. A stub segment, drawn 150 px off
its device, pushed a zone over the next one, so the layout now reserves room for it.
Segments the user had dragged kept their old places in the zone calculation, although
Tidy layout releases them. On the user's lab, after Tidy layout, Area 0, Area 1 and
Area 2 tile without overlapping: r1 and r2 on the line between Area 0 and Area 1, r2 on
a corner, r3 on the line between Area 0 and Area 2. Crossings are 0. The complex lab now
has 1 crossing, where it had 2, and its four area zones share edges and do not overlap.
The application gave the same positions and zones, saved from Tidy layout and the button.
`tests/test_areas.py`, 24 tests.

**F58 — While a lab runs, a zone lets the pointer through (note 7).**
The tester's note 7 (`bugs/new-requirements-test-procedure.txt`): with a lab deployed, a drag that started on a zone did nothing,
when it should have moved the canvas "as if there was no zone". A zone covers much of the
canvas, so this left little room to pan. The zone cannot be edited while the lab runs (D9),
so there is nothing for it to answer, unlike a device, which answers a drag with the reason
it does not move (test 3A.3). While locked, a zone is now neither draggable nor
selectable, and it carries `pointer-events: none`, so a press on it lands on React Flow's
pane, which pans. React Flow sets `pointer-events: all` on every node that can be clicked;
the node's own `style` is applied after that, so the value holds. Text labels (F56) still
behave like devices: a drag on one while the lab runs says why it stays put.

Checked in headless Chrome against a lab really deployed (r1 and r2 running, then stopped).
At a point inside the zone and clear of the devices, the element under the pointer was the
zone before the deploy, and a drag from there moved the zone with the viewport unchanged.
With the lab running, the element under that point was `react-flow__pane`. The same drag,
120 px across and 60 down, moved the viewport by exactly 120 and 60, and the zone in the
model stayed at (−40, −40). A drag on r1 still said "The lab is running, so the design is
read-only."

**F57 — A side panel can be hidden completely, and shown again (note 6).**
The tester's note 6 (`bugs/new-requirements-test-procedure.txt`) asked to hide a side panel entirely and bring it back easily.
Each panel now has **« Hide** (devices) or **Hide »** (details) at its top, above the
sections, so it does not scroll away. A hidden panel leaves a strip 2 rem wide, the height
of the canvas, at its edge, its words running down it: **Show devices panel** or **Show
details panel**. One press brings the panel back. Focus moves with the press, to the strip
or back to the Hide button, so the keyboard is never left on a control that has gone. The
strip is a landmark of its own ("The devices panel, hidden"), as the panel was; axe flagged
it while it stood outside every landmark. Hidden or not is stored with the rest of the
layout (note 3, F43): `hidden` in each panel's entry in `.kgui-preferences.json`, false for a
file written before. Stacked below 60 rem, the strip becomes a bar the width of the page.

axe found a second problem. "Skip to topology" leads into the devices panel, so with that
panel hidden it led nowhere. It is now left out while that panel is hidden.

Checked in headless Chrome at 1400 × 900. With both panels shown, the canvas was 760 px
wide; it was 1064 px with the devices panel hidden by Enter, and 1336 px with both hidden.
Each press left focus on the strip that replaced the button. Both stayed hidden through a
reload, and two presses brought both back, focus on **Hide »**. At 700 px wide, with the
panels stacked, the strip lay across the page, and nothing scrolled sideways.

**F56 — Text labels, placed anywhere at a size of their own (FR-51).
Asked for by the user on 2026-10-30. A zone's name is fixed in its top-left corner, and the
user wanted to put it anywhere: elsewhere inside the zone, or outside it. Rather than make
one zone's name movable, they asked for a tool for free text: words placed anywhere on the
canvas, with a font size chosen for each. A text label belongs to nothing, like a zone: a
zone's title, a note beside a link, a heading over the lab. A zone whose name is left empty
draws no name, so a text label can take its place wherever it reads best.

A text label is `TextLabel` in the model (`id`, `text`, 1 to 200 characters, `position`,
`size` from 8 to 96 px, 16 by default), kept in `Topology.texts` and saved as
`# kgui:text t1 pos=176,-48 size=32 text=Backbone%20area` in `lab.conf`. The words are
percent-encoded, as a zone's name is. A record that cannot be read is reported and left out,
as for a zone. The **Text labels** section of the left panel has **Add text label**. Dragged
onto the canvas, it puts the label where it is dropped. Pressed, it puts one above the
selected devices, or above the lab, and that is the keyboard way. Either way the new label's
words are selected in the panel, ready to type over. There each label has **Text**, **Font
size (8–96 px)**, refused with a reason outside that range, **Move above selected devices**
and **Delete**. On the canvas a label is dragged like a device, selected by a click and
removed with Delete; every change is one undo step, and while a lab runs it stays put. It
is drawn above the zones and behind the devices, in the text colour on the background
colour, the pair every other piece of text uses.

Checked in headless Chrome, using the browser's own drag and drop and real mouse events.
**Add text label** was dropped inside an unnamed zone. The label appeared at the drop point,
its words selected in the panel. "Backbone area" was typed over them and the size set to 32.
The label was then dragged up and out, until it sat wholly above the zone. After Ctrl+S,
`lab.conf` held the record above, and a reload kept it. A click selected it, Delete removed
it, and Ctrl+Z brought it back. In the dark theme it is #EEF1F6 on #14181F.

**F55 — A link's label slides along its link (FR-50).
Asked for by the user on 2026-10-30: crossing links of much the same length put their
collision-domain labels at one midpoint, one on top of another, and none could be read. A
label can now be dragged, and stays on its own link wherever it is let go: the place is the
bezier's parameter, from 0.05 to 0.95 from the first device, and a drag puts the label at
the point of the curve nearest the pointer (`canvas/linkLabel.ts`, sampled then refined).
0.5 is the middle, where React Flow put the label before and where it stays until moved.
The place is `label_at` on the collision domain, saved as `label=0.3` on the `# kgui:cd`
record in `lab.conf`, which Kathará ignores; a place that cannot be read is reported and
the label goes to the middle. One drag is one undo step, "Moved the label of A"; a press
that does not move still selects the link, and while a lab runs the label stays put and
the status says why, as for a device. The keyboard way is in the **Collision domains**
section: a slider, "Label of A along the link", 5% to 95% in steps of 5, committed when
the key or pointer is released, and **Middle** to put it back. A shared segment's label is
its own node and was already moved by dragging.

The label is HTML above the canvas now (`EdgeLabelRenderer`), not React Flow's SVG text,
styled to look as it did. Checked in headless Chrome with real mouse events, on three links
of one length crossing at one point, all three labels on top of one another: a drag with
the pointer wide of the line left the label 0.01 px from its link, measured against the
rendered path; `label=0.386` was in `lab.conf` after Ctrl+S, and reopening kept it; two
arrow keys on the slider made two steps, 50% to 60%, and one Undo went back to 55%; then
no two labels overlapped. A click on a label selected its link and did not move it.

**F54 — The exam lock restored, knowing what it cannot see (D13).**
On 2026-10-30, reading Capability 8 again, the user asked for the lock back in a form a
file swap could not defeat. Three were set out. A **policy file** in a system location
(`C:\ProgramData\kathara-gui\policy.json`, `/etc/kathara-gui/policy.json`) that outranks
every `kgui.json`: real enforcement where students are not administrators and cannot run
software of their own, and nothing at all on a student's laptop. An **instructor-signed
exam**: the switches inside the sealed `.kgx`, signed with a private key the instructor
keeps, read from there and never from `kgui.json`, the signing key's fingerprint recorded
in the submission for the instructor to check. That closes swapping `kgui.json` and
re-sealing the package, but a student can still rebuild the topology as an ordinary
scenario, work there with everything on, and at the end capture the running routers into
the genuine exam. And the **earlier password lock** (F48).

The user chose the earlier lock. It was never committed, and was recovered from this
session's record: `examlock.py` exactly as it was, the session's lock methods, the four
`/api/project/exam/*` endpoints, the lock form in the Feature switches section and their
tests, merged into what had changed since (the fourth switch, FR-49, is signed with the
others and refused while locked, which a new test checks; the section keeps its new name).
A `kgui.json` written while the lock was gone has no `exam_lock` and opens unlocked.
Checked in the real application: lock, a change refused with 423, the calculator 403, a
sealed export imported under another name still locked (428, 403, 200), the switches
disabled on the page, a wrong password 403, and unlocking after `kgui.json` was edited by
hand showing "changed outside this application".

**F53 — The host part of each address beside its interface label, behind a switch (FR-49).**
Asked for by the user on 2026-10-30, as a fourth switch in the Feature switches section:
ticked, every `eth` label on the canvas carries the end of its address in the accent
colour, `eth0 .1` for 192.168.0.1/24. "A proper end of the address" was the condition: the
part shown begins at the first octet the prefix does not wholly cover, so /16 gives `.0.1`,
/20 gives `.17.5` (the prefix ends inside the third octet, and an octet is never cut), /8
gives three octets, and /31 and /32 the last. IPv6 works the same by groups, with leading
zero groups folded into `::` (`2001:db8::1/64` gives `::1`). The prefix is the address's
own; one written without takes its collision domain's pinned subnet's. The rule lives in
`canvas/addresses.ts`, with a test per case.

It is `interface_addresses` in `Features`, so it is stored in `kgui.json` and travels with
an export like the others, but unlike them it was off by default (on since 2026-11-01,
below), so no canvas changed until someone asked, and nothing enforces it: it is a view,
and the addresses are in the Details panel either way. A `kgui.json` from before it has no
key and opened with it off (tested).
The accent is 6.67:1 on the light canvas and 8.11:1 on the dark, the pair `test_contrast.py`
already measures as text. Checked in headless Chrome in both themes: `eth0 .1`, `eth1 .0.1`,
`eth1 .17.5`, `eth0 .0.10`, and a bare `eth0` for an interface without an address.

First built inline (`eth0 .1`), which widened every label, and on a router with several
interfaces on its top or bottom the addresses ran into each other. So, as the user asked,
the host part sits on the label's far side from the device: under a label below the
device, over one above it, outside one beside it. Top and bottom labels then grow in
height rather than width. Measured in headless Chrome on a router with ten interfaces,
three on top, two on each side and three below: the label boxes that touch are the same
four pairs with the switch on as with it off, so the addresses add no overlap. Those four
touch as bare names already, three to a side of a small router; that is older than F53.

On 2026-11-01 the user asked for the switch to be **on by default**: the addresses are what
the diagram is read for. `Features.interface_addresses` defaults to true, so a new scenario
and a `kgui.json` from before the switch both open with it on (the test that pinned "off"
for an old file now pins "on"); a scenario saved with it unticked keeps it unticked.

**F52 — Drag and drop from the palette was in the specification and in no requirement (FR-48).**
Found by the user on 2026-10-30: the capabilities said nothing of drag and drop, though the
specification asks for it twice, as "(Drag & Drop)" on the MUST topology editor and as
Scenario 1A's "drag and drop router icons". The palette had been buttons only, a choice
made for the keyboard (`Palette.tsx` said so) that dropped the pointer half with it. No
requirement row held it, so nothing showed it missing; it is FR-48 now, a MUST.

Each **Add …** button is now also an HTML drag source carrying
`application/x-kgui-device`; the canvas accepts only that type, so a file dragged over it
is left to the browser, and turns the drop point into canvas units with React Flow's
`screenToFlowPosition`. The device is placed with its picture under the pointer, on the
same 16-unit grid that a dragged device snaps to; the offset from a device's corner to its
picture's centre, 36 × 24 units, was measured in Chrome. A drop goes through the same
`edit` as everything else, so it is one undo step, and is refused with the usual notice
while the lab runs. Pressing the button still adds the device, placed automatically.
Measured in headless Chrome with the browser's own drag and drop (CDP drag interception):
the drag carried `router`, the canvas accepted it, and r2 appeared selected with its
picture within the grid's snap of the drop point, at zoom 1.38.

**F48 — The exam switches locked by the author, and a sealed export (FR-28, note 1).**
*Restored on 2026-10-30 by the user's decision (D13, F54), as a deterrent.*
*The lock below was removed the next day (F51, D12); the switches and the sealed export
stay. Kept as written, because the reasoning it rested on is what failed.*
The note asked for an encrypted export with a password guarding the switches. The user
chose *tamper-evident* over *tamper-proof*, because the second cannot be had: the student's
copy is on the student's machine, and whatever the application can read, the student can
edit. So the design says what it guarantees and nothing more:

- The **Exam** section sets the three switches (FR-28). They are written to `kgui.json` at
  once, without a Save, because a switch that waited for Save would look set and not be.
- **Locking** them takes an author's password. `kgui.json` then holds an `exam_lock`: a
  salt, a verifier and an HMAC-SHA256 signature over the switches, the key derived with
  scrypt. Not the password, and nothing from which it is cheap to find. While locked, the
  server refuses to change a switch (423), and the subnet calculator stays refused (403)
  if the switches say so: D3, enforced on the server.
- **Unlocking** with the password checks the signature. If someone edited `kgui.json`
  outside the application, the instructor is told the switches were changed outside it.
  That is the guarantee: a student can edit their copy, but not without it showing.
- **A sealed export** (`.kgx`) is the scenario's zip encrypted with AES-256-GCM, the key
  derived from an opening password with scrypt. It cannot be opened as a zip; Import asks
  for the password (428 without one, 403 for a wrong one). The password travels in a
  header, never in the URL.

Limitation, measured: the verdict on the signature is given when the instructor unlocks;
a page reload does not repeat it. `cryptography` is a new dependency, for AES-GCM; scrypt
and HMAC come from the standard library.

**F47 — Several selected devices already moved together (UX-03).**
The audit listed UX-03 as not started, with "it may already work". It did: React Flow drags
a selection as one, and `committedMoves` already gathered the batch into one `moveNodes`,
so the whole drag costs one undo (UX-06). A unit test said so; nothing in the documents
did. Recorded, and a step added to the procedure (3E.7), rather than built.

**F46 — Devices drawn as pictures, not framed boxes (UX-08).**
Every device was a bordered box with a small glyph (◆ ▬ ▢ ▤) and a border style per kind.
It is now drawn as the user's Cisco-style picture from `icons/`, with its name and loopbacks
under it and no frame. The user chose those files, the frameless look and the blue. The
Add buttons show the same pictures.

The files are small CMYK JPEGs (44–102 px wide) on opaque white, which the dark theme
showed as a white box. `scripts/icons_to_png.py` converts them once to transparent PNGs in
`frontend/src/canvas/icons/`. It removes the white by flood fill from the image's border,
so the white arrows and screens inside the pictures stay.

*Measured.*
- **Contrast (WCAG 1.4.11).** The pictures' blue is 2.86–4.76:1 on the light canvas and
  3.74–6.21:1 on the dark. The server's light blue fell short in light, so every picture
  has a 1 px outline in `--border-strong`, which is held at 3:1 already.
  `test_contrast.py` fails if a picture falls short with that outline gone; it was seen
  to fail.
- **Tests.** A frontend test fails if two kinds share a picture (mutation-checked).
- **Headless Chrome.** Screenshots in light, dark and at 200%: links still end at the eth
  labels, and no box shows.

*Open.* At 200% the pictures are slightly soft, being about 77 px wide. Cisco's usage
terms were checked on 2026-11-01 and allow the icons unmodified (§8, item 7).

**F45 — An installed copy had no interface: a 404 at every page (note 5).**
The tester's note 5 (`bugs/new-requirements-test-procedure.txt`) asked for one console step that installs everything, and a
command that works without `uv run`. Trying the documented route, `uv tool install .`, the
user got "404 Not Found" at every page. The command already existed as `kathara-gui`. What
had never worked was installing it. The user then kept the name and dropped `kgui`.

*Cause.* The build backend, hatchling, leaves out everything `.gitignore` lists, and
`src/kathara_gui/static/`, the built interface, is gitignored because it is a build
product. The wheel held the server and no page. `main.py` mounts the interface only if it
exists, so `/` fell through to a 404.

*Why nothing said so.* The startup warning for a missing build (`frontend_staleness`)
only fires in a source checkout, because an installed copy has no `frontend/` to compare
with. CI's install job, written to guard exactly this promise, installed without building
the interface and ran `--check`, which passed because it never looked. NFR-02 had been
marked done on that basis.

*Fix.*
- `artifacts` in `pyproject.toml` ships the interface in the wheel.
- An installation without one now says so, at startup, on the page at `/`, and by
  failing `--check`.
- CI's install job installs the built interface first.
- `install.cmd` (Windows) and `install.sh` (macOS, Linux) do the whole sequence: check
  uv and Node and say how to get them, build, install with `--reinstall-package` so a
  `git pull` reaches the installed copy, check the installed command by its full path,
  and put it on PATH. `install.cmd` is a `.cmd` because the user's Restricted PowerShell
  refuses `.ps1` (F20–F22), and it keeps CRLF through a `.gitattributes` exception.

Measured: `test_packaging.py` builds the wheel and looks inside; it failed before the fix
with only Python files listed. The `--check` and missing-page tests were each seen to fail
with their change removed. On this machine, under
`powershell.exe -ExecutionPolicy Restricted`, `install.cmd` installed over the broken
copy; after `uv tool uninstall` it installed fresh; and with uv hidden from PATH it
stopped with the winget command. The installed `kathara-gui`, started from another folder,
served the editor in Chrome and wrote labs to that folder's `kathara-labs`.

*Bug 38, the same day, on a clean Windows 11 machine.* The tester followed the README,
whose recommended install was still `uv tool install git+https://…`. That can never
carry the interface, because it is not in git, and the page duly said "has no interface".
They then cloned and double-clicked `install.cmd`, which closed in under a second, so its
message went unread. It had stopped at its first check, for uv or Node, since a real
install takes minutes. Reinstalling from a clone was reproduced here in a separate uv tool
folder and works. Fixed:
- `install.cmd` waits for a key before closing whenever `cmd` was started just to run it
  (a double-click, or PowerShell), on success and failure alike. It is told apart from an
  open Command Prompt by `%cmdcmdline%` containing the script's own path.
- The README's install section is rewritten around clone (or ZIP) plus the installer, and
  warns against the `git+https` routes.
- The "no interface" message names the `git+https` case and how to get the project folder.
- `uninstall.cmd` / `uninstall.sh`, asked for by the tester: they remove the command and
  say what is kept (labs, deployed containers, uv, Node.js, Docker), and the `.cmd`
  waits for a key in the same way. They were tried in a separate uv tool folder:
  installed, still running, not installed, and with no uv. uv removed the command even
  while it was running; the running copy carried on until stopped.

Measured under Restricted PowerShell: with uv hidden it prints the winget command, waits
and exits 1; a full run installs, passes its check, waits and exits 0. Then, on the clean
Windows 11 machine, the tester uninstalled the broken copy with `uninstall.cmd`, installed
with `install.cmd` and ran `kathara-gui` from another folder: steps 0.9 and 0.10 passed.
`docs/USAGE.md` keeps the by-hand uv route next to the scripts, with the build step first.

**F44 — Explanations on request, behind ⓘ (note 4).**
The tester's note 4 (`bugs/new-requirements-test-procedure.txt`) asked for an ⓘ in the top bar that shows what every button does,
hidden by default, "just button labels should be visible to preserve as much space on the
bars as possible". The user chose, on 2026-10-29: the top bar *and* the panels'
explanatory paragraphs; the top bar's descriptions in one strip under the header; and off
on every launch, not stored with the panel layout.

*What hides and what stays is the whole design.* Behind ⓘ go sentences explaining what a
control does: Assign addresses against Renumber all, what Tidy layout does, "Leave a subnet
blank…", how to join an existing network in connect mode, what Capture copies, the
privileged and loopback hints. What stays is anything that says what the application is
doing *now*: "Add a device before deploying", what the next click in connect mode does,
"Deploy the lab first", the calculator being disabled by the exam, and every status,
dialog and result. Hiding those would hide why a button is disabled. Export and Import keep
their first-press strip (F41, bug 37): it is how those buttons work, not commentary on
them.

`Explanation` (`frontend/src/panels/Explain.tsx`) renders only while a context says ⓘ is
on. The privileged checkbox sets `aria-describedby` only while its hint exists, so it never
points at a missing id.

Measured: 5 new frontend tests and one added panel test, each seen to fail with its feature
disconnected (explanations always shown, never shown, the description always pointed at,
one top-bar button left undescribed). Two existing tests changed for the right reason: ⓘ is
now the bar's last button, and the privileged hint needs ⓘ on. In Chrome: off at load with
the panels showing labels and status only; on, the strip and the panel explanations; at
320 px the strip is one column with nothing overflowing; off again after a reload.

**F43 — Side-panel sections collapse and move, and the layout outlives the launch (note 3).**
The tester's note 3 (`bugs/new-requirements-test-procedure.txt`) asked for right-panel sections that collapse with one button each
and that the user can rearrange. The user chose, on 2026-10-29: both panels, not only the
right; dragging the header, with ▲ and ▼ as the keyboard way; and the arrangement
remembered between launches in a preferences file, which F42 had declined for the C
switch. Each section is now a `PanelSection` (`frontend/src/panels/PanelSection.tsx`) whose
heading is a disclosure button.

*The lock had to move.* One disabled fieldset wrapped three sections on each side (D9). A
collapse button inside it could not be pressed while a lab ran, and a fieldset around
several sections cannot be reordered. Each section now has a fieldset of its own around its
*body*, with the header outside it, so arranging stays possible while the design is
locked. That changes nothing in the design.

*A collapsed section can hide a question.* "Capture, then stop" in Laboratory writes its
result into Scenario. With Scenario collapsed, the result would have sat behind a heading.
A section opens when something in it needs an answer or reports: Scenario on a capture or
import warnings, Laboratory on a conflict, a verify question or diagnostics.

*Where it is stored.* `GET`/`PUT /api/preferences` reads and writes `.kgui-preferences.json`
in the workspace. It is a dot-file, so the Open list, which skips dot-entries, never shows
it. A missing or mangled file gives the defaults. Unknown ids are dropped, and a known
section missing from the file returns after the one that precedes it by default, so a
section added later cannot be lost by an older file. Writes are debounced, and a failed
write is reported once.

Measured: 6 server tests and 11 frontend tests, each frontend test first seen to fail with
its feature disconnected. One did not: "refuses a section from the other panel" passed with
the panel check removed, because the drop reads a panel-specific type and gets nothing.
It now checks what the check actually controls, that the drag is not accepted and no drop
line is drawn. In Chrome against the running server: collapse, ▲▼, a stored layout coming
back after a relaunch on another port, and a drag dispatched as real `DragEvent`s. The
automation tool's synthetic mouse drag does not start native drag and drop, so a drag by
hand was left to the tester, and passed in step 6K.5 on 2026-10-29.

**F42 — The C shortcut could not be turned off (WCAG 2.1.4, found writing ACC-09).**
The single key C toggled connect mode from anywhere outside a text field. WCAG 2.1.4 asks
that a one-letter shortcut can be turned off, remapped, or limited to the component that
has focus, because speech input and slips of the hand type letters nobody meant as
commands. No test and no procedure step had looked for it; reading the code against the
criterion did. The user chose a switch in the top bar, **Single-key shortcuts (C)**, on by
default, over limiting C to the canvas and tree. It is not remembered between launches, by
decision: the server takes a new port each run, so browser storage would not survive, and
a preferences file in the workspace was declined. (Since F43, on 2026-10-29, such a file
exists for the panel layout. The C switch was left out of it: the decision for that switch
stands until the user revisits it.) Two frontend tests cover it; the first
was confirmed to fail with the switch disconnected. 9.2.1.4 in `docs/CONFORMANCE.md` is now
*Supports*. Escape, Delete and the Ctrl shortcuts were never in scope: they are not
character keys.

**F41 — Export and Import explained themselves where nobody looked (bug 37, test 9A.1).**
Two reports with one cause: something the user needed to know was said in a place the
eye does not go.
- **Bug 37.** The Scenario panel carried a paragraph on what Export and Import do, in the
  middle of the right panel, nowhere near the buttons it described since F39 moved them
  to the top bar. The tester asked for it to appear when the button is pressed, and for
  the second press to do the work. Export and Import now open a strip under the header
  (`ScenarioDrawer`, like New, Save as and Open), with **Download .zip** or **Choose a
  file…** and Cancel. Pressing the same top-bar button again does the same as the strip's
  button. The paragraph is gone from the panel. The Import strip also says that a zip is
  named after its file (F40), and warns of unsaved changes, as Open does. A name clash
  still turns the same strip into "Replace a scenario?".
- **Test 9A.1.** The step expected the application to say a lab came from outside it, and
  it did, in the status bar, once, as "Opened legacy, imported from outside this
  application." The tester did not see it. The Scenario panel now says so for as long as
  that scenario is open, with the reason it matters: Kathará records no kinds or
  positions, so the kinds were guessed and the layout drawn, and a kind can be changed in
  the device panel.

Checked with the frontend suite, now 406 tests including the axe audits: the first press
only explains, both second presses act, the strip's heading takes focus, and the panel
no longer carries the paragraph. The strips themselves need the tester's eye.

**F40 — A zip renamed for a student still imported as the instructor's lab (test 8.2).**
The tester exported `strict exam`, renamed the download `student.zip`, as a student handed
an exam would, and imported it. The page answered "There is already a scenario called
'strict exam'": F39 named an import after the `LAB_NAME` inside, so renaming the file did
nothing. F39's reason was narrower than its rule. It was there for the ` (1)` a browser adds
to a second download, which marks a copy of the same lab. A name the user typed on purpose
says which lab it is.
**The fix:** a zip is named after its file, with a trailing ` (N)` dropped, and `LAB_NAME`
in the staged `lab.conf` is rewritten to match before anything is adopted. So the folder,
the lab and Kathará's identity are still one name (F34). `scenario.set_lab_name` changes
that one line, or adds it at the top, and leaves the rest of the file and `kgui.json` alone.
A `save()` would have regenerated `lab.conf` and dropped any lines a foreign lab holds that
the parser does not understand. A file name that cannot be a lab name (`group.a,v2`) becomes
`suggest_lab_name`'s nearest (`group a v2`) rather than a refusal. Unchanged: a bare
`lab.conf` is still named from `LAB_NAME` (its file is called "lab"), a request with no file
name keeps the lab's own, the 409 prompt and the 423 refusal for a running lab. Checked
against the running server: `strict exam` with all three switches off, exported, then
imported as `student.zip`, opened as `student` with the switches still off and `lab.conf`
saying `LAB_NAME="student"`, beside an untouched `strict exam`. `strict exam (1).zip` still
got the Replace prompt. `student` deployed under Kathará's hash of "student" (`zXNQKChF…`),
next to two labs already running, and undeployed cleanly. The tester's retest of 8.2 passed.

**F39 — Import replaced a scenario of the same name without a word, and named the folder
after the file (test 5C.1).** Importing a zip moved it over any workspace folder with the
zip's name, discarding what was there: a captured `frr.conf`, notes, a week's work. And the
folder took the *file's* name, not the lab's, which broke F34's rule from the other side: a
browser saves a second download of "base exam" as "base exam (1).zip", and the import made
a folder of that name holding a lab called "base exam" — two labs with one name, which
Kathará treats as one.
**The fix:** the folder is named after the lab inside (`LAB_NAME`, else the file's stem, as
before for a lab that names itself nowhere), compared case-insensitively as Save compares.
A scenario of that name already in the workspace is answered with **409**, and the page
asks "Replace a scenario?" with **Replace it** / **Cancel**, adding the unsaved-changes
warning when there is one; only Replace sends `?replace=true`. A replacement removes the
old folder entirely rather than merging into it, because a merge would keep device folders
the new lab does not have. A scenario whose lab is **running** is never imported over
(**423**, "Stop its lab before importing over it"): the containers would be running one
design and the folder holding another. Checked against the running server with a zip made
by `Compress-Archive` from the tester's own `base-exam` folder, saved as "base exam
(1).zip": it went into `base-exam`, the second import was refused and left a marker file in
place, and the confirmed one removed it. Also, at the tester's request, **Export** and
**Import…** moved from the Scenario panel to the top bar after **Open…**.

**F38 — Connect mode sat below the collision domains, and "on" was easy to miss (bug 36).**
The left panel ran palette → collision domains → connect mode, so the control for the
second step of the work came after the list that only exists once that step is done. It
now runs palette → connect mode → collision domains. While on, the button is filled with
`--accent`, not just outlined, and keeps ◉ against ○, so colour is still not the only sign
(ACC-03). The tester asked for blue "if it does not interfere with accessibility", so it
was measured rather than assumed: `--accent-fg` on `--accent` is 6.67:1 light and 8.76:1
dark (4.5 needed), and the filled button against the panel is 6.11:1 and 7.28:1 (3
needed). Both pairs are now in `tests/test_contrast.py`. Under a Windows contrast theme
the fill becomes `Highlight`/`HighlightText`.

**F37 — A capture could change an address but never remove one (test 4B.2).** Delete
eth0's address inside a container, press Capture, and the canvas still showed it.
`recover_addresses` overwrote an interface only with an address the container reported, and
`ip -o -4 addr` lists only interfaces that have one, so a deleted address had nothing to be
replaced by and survived. The status check had the same blind spot twice: `live_addresses`
dropped a device that answered with no addresses at all, and `describe_live_drift` skipped
an interface missing from the answer as "not read". So **Check for changes** said nothing
either, including about the eth0 half of 4B.1's moved address.
**The fix:** a device that answered is recorded even when empty, and an interface absent
from its answer has no IPv4 address — Kathará creates every `ethN`, so absence cannot mean
the interface is missing. Capture clears it (an IPv6 address is kept, since only IPv4 is
asked for), and the status check reports "r1 eth0 has no address in the running container
but was deployed as …". A device that could not be read is still not reported as changed.
Tested against a real container (`test_an_address_deleted_inside_a_container_is_cleared`).
**Asked next: offer a capture before verifying.** Verify links pings from the containers to
the design's addresses, so until a capture it tests an address that may be gone. It now
reads the containers first (about 50 ms each) and, only when their addresses differ from
the design, asks **Capture, then verify** / **Verify the design as it is** / **Cancel**.
Not asked every time: a question whose answer changes nothing trains the user to click
through it, and verification depends only on addresses, which is exactly what is compared.
Measured end to end on two `kathara/base` PCs: pc2's address deleted inside the container
gives ✕ Fail (100% loss) uncaptured, and – Skipped ("Both ends need an address") after the
capture.
**Then: two addresses on pc1's eth0, and the capture saw only the first.** Deliberate —
the model keeps one address per interface (`test_a_secondary_address_does_not_displace_the_primary`)
— but it was dropped without a word. Secondary addresses are real (renumbering, two subnets
on one segment, a VRRP virtual address) but rare in these labs, and supporting them would
reach allocation, validation, verification and the `.startup` generator. Decided with the
user: keep one, and say what was left out. The capture message now names a second address
("…the design keeps one address per interface, so it was not captured"), and an address on
an `ethN` the design lacks. One set in `vtysh` is told apart, as it survives in `frr.conf`:
`frr_loopbacks` became `frr_interface_addresses`, reading every interface, not only `lo`.
Measured on real containers: `ip addr add` on pc1 and `ip address` in r1's `vtysh` give one
sentence each, the right one.

**F36 — After a Docker restart, the application's own connection was dead too (test
3E.3).** Deploy a lab, quit Docker Desktop, start it again, press Deploy: "Could not deploy:
(232, 'WriteFile', 'Trwa zamykanie potoku.')". The tester's guess was the exited containers
holding their names. They were part of it, but the error was not about them:
- **The connection was stale.** Kathará's manager is a process-wide singleton, and its
  Docker client keeps a pool of connections (`max_pool_size=cpu_count()`), opened before the
  restart. On Windows each is a named pipe, and a dead one raises `pywintypes.error`, whose
  only base class is `Exception`. urllib3 retries a dropped connection only when it is an
  `OSError`, so each stale pipe failed once, in turn.
- **The masking.** `find_conflicts` and `status` read any exception as "no daemon, so
  nothing is running". The deploy therefore saw no conflict, and the panel showed the
  devices as stopped rather than **◼ Exited**.

Reproduced without restarting Docker, by closing the pooled pipe handles under a live
client: a plain `ping()` then raised `pywintypes.error (6, 'WriteFile', …)`.

**The fix** is `kathara/connection.py`: every caller takes the manager from `manager()`,
which pings first. On a connection failure it calls `client.close()` and tries once more;
that empties the whole pool, and the client opens fresh pipes when next asked. With the
pool repaired first, "no daemon, so nothing is running" is only reached when Docker really
is off, and then it is true. Two more changes went in with it:
- **What the user is told.** With no daemon, the message says to start Docker Desktop,
  instead of the pipe API's tuple in the system's language (3E.3's own expectation).
- **What the tester asked for.** A lab whose containers have *all* exited is cleared and
  deployed without asking: nothing runs in them to capture, and the F32 dialog would offer
  a capture that cannot work. If any container is running, Deploy still asks.
- **Kathará's own way out.** On the retest, a deploy after the restart ended in Kathará's
  "Kathara has been left in an inconsistent state! Please run `kathara wipe`.", which it
  raises when a lab's Docker network has gone. The CLI it names is a separate install on
  Windows, so the message now ends ", or press Stop every lab.", the panel's button that
  does the same thing. That button was disabled whenever no device was detected, which is
  exactly when this state can arise. At the tester's request it is now always available,
  and when nothing is detected its question says it clears what Kathará has left behind.

**F35 — Four reports from the bug list, and one each was a word too many or too few
(bugs 32–35).**

- **The overlap warning said too much (bug 32).** "Collision domains A (10.9.0.0/24) and B
  (10.9.0.0/24) have overlapping address space. That is intended when…", with a sentence
  each on VPNs, VRFs and ambiguous routes. The tester reuses the subnet on purpose and
  asked for the fact alone: "Collision domains A and B have the same subnet, 10.9.0.0/24."
  Subnets that overlap without being equal keep the subnets in the sentence.
- **Assign addresses kept addresses that contradicted the plan (bug 33).** It kept every
  typed address, so with `10.0.0.0/24` typed for domain A, an interface on A still holding
  `192.168.5.1/24` was left there, and the result was the mixed-subnet error it is meant to
  prevent. An address outside its domain's planned subnet is now replaced, and the notice
  names each one with the address it had. Fixing it uncovered the opposite case: a domain
  with *no* planned subnet whose members already agreed on one (r1 at `172.16.9.1/24`) was
  given a subnet from the pool, so the next member got `10.0.0.1/24` beside it. That
  domain now keeps the subnet its members are on, and the pool does not hand it out again.
- **Link checks could not be closed (bug 34).** The capture result had a ×; the link
  checks under it did not. They do now.
- **A container removed in Docker Desktop went unremarked (bug 35).** Reproduced on real
  containers: after `docker rm -f` of r2, the status endpoint reported r2 as `stopped`,
  correctly. But Check for changes counted only address changes, so it said "No changes
  found inside the containers", and the device list changed by one glyph. The check now
  says which devices are gone (or exited, or that the whole lab is), and the Laboratory
  panel warns, as it already did for exited containers, with what to do: Redeploy, or Stop.

Also from the retest of F34: the Open list ran the lab name into the device count
("base exam2 devices"), because both are inline spans; a " · " now separates them. And,
asked for at the same time, each scenario whose lab is running is marked in that list with
a green dot and the word "running". The listing asks Docker once for every container of
the user and matches them by Kathará's hash of the lab name, which since F34 belongs to one
scenario only; measured on real containers, a deployed lab is marked and its neighbour is
not, and the mark goes when it stops. The word carries the status, not the colour
(ACC-03), and is part of the button's accessible name; `--running` has its contrast checked
in both themes like the rest of the palette.

**F34 — Two labs could share a name, and a lab's folder was not its name (test 3E.2).**
The tester asked for three things: two labs must never be named the same, the folder should
be named exactly as the lab, and a lab renamed and deployed without saving must not be left
running from its old folder. All three had one cause. A lab's name, its folder and its
Kathará identity were three things that could drift apart:

- The folder was `safe_dir_name(name)`, so `base exam` lived in `base-exam`.
- A rename in the header changed the name and left the folder alone.
- Deploying wrote the lab into whatever folder the session held, and marked it saved.

So the rename-then-deploy case ran a lab called `final exam` from `base exam`'s folder. And
the 3E.2 setup (Save as `clash-b`, rename it back to `clash`) made two folders that Kathará
treated as one lab.

They are now one thing. `Session.persist()` is the only way a scenario reaches disk, used
by Save, Save as, Export and Deploy:

- The folder is the name exactly.
- A name another folder in the workspace has is refused, compared case-insensitively, with
  409 and "There is already a scenario called …".
- A renamed lab's folder is renamed with it. That keeps a captured `frr.conf` and notes,
  goes through a temporary name for a case-only change, and gives a readable refusal if
  Windows holds the folder open.

The name rule (`lab_name_problem`, mirrored as `labNameProblem`) allows letters in any
script, digits, spaces, `-` and `_`, up to 48 characters, and refuses reserved Windows
names. The header and Save as check it as the name is typed, against the other scenarios'
names. As with F28, the model is not tightened, so a lab written elsewhere with a comma in
its name still opens and can be renamed. A folder from before the change (`base-exam`)
takes the lab's name at the next Save, and the status line says so.

One test changed meaning. `test_a_name_cannot_escape_the_workspace` used to check that
`../escaped` was *transformed* into a harmless folder. Such a name is now refused outright,
because a name that is not a folder name can no longer become a different one silently.

Measured:
- `tests/test_lab_names.py` covers the rule, the rename keeping `frr.conf`, case-only
  renames, refusals that touch nothing, and deploy-as-save.
- A docker test renames a lab and deploys it without saving, and finds it running from the
  renamed folder.

**F33 — A scenario reopened while its lab ran was shown as stopped (test 3E.2).** Deploy A,
open B, open A again: A came up editable, with Stop disabled and nothing to capture. Opening
a scenario cleared the lab status and never asked Docker. Only the startup check did, and
F29 had made that check lock the design. So the case in which a running lab is easiest to
lose track of, two scenarios open in turn, was the one not covered. Opening now runs the same
check as a reload, with the design locked until the answer arrives.

The server had the matching fault. It held one deployed-snapshot per session, so while A
ran, B's status was measured against A's snapshot and could report drift that was not
there. The snapshot is now kept per lab folder: B finds none, and A finds its own when
reopened. `tests/test_session.py` covers this, and a docker test deploys A, opens B (not
running, no drift), and reopens A (running).

*Addendum, 2026-10-25, from the retest.* Reopening worked, and it was found from a second
instance of the application too. But New, Open and Import were still disabled while a lab
ran: D9's lock had covered them because opening another scenario would have left the
running lab with nothing on screen to find it by. That is what F33 now provides, so the
reason was gone, and the tester wants to open another lab while one runs. All three are
enabled. The Open list says that the running lab keeps running and how to get back to it.
One race came with it: a scenario opened while the previous one's status check was still
out could be locked by the late answer, so only the latest check now counts. The Open list
also named each scenario twice, as its lab name and as its folder, which F34 made the same;
the folder is now shown only when it differs (a folder from before F34, or one made by
hand).

**F32 — Redeploy said nothing about what it would lose (test 3E.1).** A redeploy asked
before stopping the running lab, through the generic "Something is already running" dialog.
That dialog did not say what Stop's dialog says: whatever was configured inside the
containers goes with them. When only this lab's own devices are running, the redeploy now
gets the Stop dialog's choice:
- **Capture, then redeploy**, which captures into the folder the redeploy reads, so the
  configuration comes back up;
- **Redeploy and discard container changes**;
- Cancel.

When another lab shares the name, there is no capture button, because a capture would read
that lab's containers.

**F31 — A loopback set in vtysh was captured twice, and then could not be removed.**
Not from the test run but from a question: the tester asked whether Kathará sets loopback
addresses in Linux or in `vtysh`. The answer is either, and the capture in F30 handled only
the first. An address typed as `interface lo` / `ip address 10.255.9.9/32` was seen twice:
`vtysh` reported it in the running configuration, written to `frr.conf`, and `ip addr`
reported it on `lo`, so it went into the model and from there into `.startup`. Each copy
restores it on its own. Removing it in the editor took it out of `.startup` only, the next
deploy brought it back from `frr.conf`, and the canvas showed an address as gone that the
container still had.

The address now has one owner, the one who set it. `frr_loopbacks()` reads the
`interface lo` block of the captured configuration, and those addresses are left out of the
model, so they live only in `frr.conf`. The capture message says so ("r1: 10.255.9.9/32 on
lo is set in FRR (vtysh), so it stays in frr.conf; change it there"), because otherwise the
capture would look as if it had missed it. A docker test sets the address in `vtysh`,
captures, checks that it is in `frr.conf` and not in `.startup`, then stops and redeploys
and finds it on `lo` again, next to the one from the canvas.

At the same time the Loopback (lo) section became rows, as the tester asked: one field per
address, **+** beside the first to open another, **−** on each to remove it, and always at
least one row, so the place for the first address is visible without hunting for a button.
Rows opened and not yet filled stay in the inspector, since an empty address is not an
address. After Enter the cursor stays with the address, which reappears as a saved row in
the same place.

**F30 — Four features from the tester's notes, each checked against Kathará or FRR
itself (bugs 23, 28–31, test step 3B.1).**

- **Every FRR daemon (bug 29).** The list had eight daemons, typed by hand. It now has
  the twenty that the `kathara/frr` image's `/etc/frr/daemons` can switch on, plus
  `zebra` and `staticd`, each with a few words on what it is for. A docker test reads
  that file from the image and fails if FRR gains a daemon we do not offer. A second one
  deploys a router with `ldpd`, `eigrpd`, `bfdd` and `vrrpd` and finds each one running.
  **Apply to all routers** copies one router's set to the rest, as one undo step.
- **Loopbacks (bugs 28 and 30).** `Node.loopbacks`, extra addresses on `lo`, travels
  everywhere an interface address does:
  - in `lab.conf`, as a `# kgui:lo` record;
  - in `.startup`, as `ip address add … dev lo`;
  - on import, from `ip … dev lo` and from the Netkit form `ifconfig lo:0 …`;
  - on capture, from the container's `ip addr`, so an address added inside the container
    reaches the `.startup` (bug 30). Measured on a real container: the canvas's
    loopback is on `lo` after deploy, and one added by hand is captured.
  - on the canvas, under the device's name, and in the tree, read with the device.
  `127.0.0.0/8` is refused, because every container already has it. One address on two
  devices is a warning: wrong for a router ID, right for anycast.
- **Overlapping subnets are a warning (bug 23).** A VPN or VRF lab reuses one subnet on
  either side on purpose. Calling that an error told a student that a correct design was
  wrong, and unlike two subnets on one wire, nothing fails when it runs.
- **Privileged mode (bug 31).** A typed field, written as `r1[privileged]="true"`, which
  Kathará's own parser reads (tested). Kathará starts a privileged container only when it
  runs as administrator on Windows or as root on macOS and Linux, and otherwise fails
  with "You must be root", which means nothing on Windows. So Deploy checks first and
  says what to do. **Never verified on a real container**, which needs the application
  started elevated; left so by decision (D14).

**F28 — Kathará's rule for device names is stricter than portability, and only portability
was checked (bugs 25 and 26).** Kathará accepts a device name only if it matches
`^[a-z0-9_]{1,30}$` (`Kathara.model.Machine`). The editor checked what survives on every
host filesystem, which allows `R1`, `edge-1`, `spine.01` and 48 characters. So the editor
accepted all of those, and the deploy then failed with "Invalid device name `R1`.", naming
the device but not the rule. The model was deliberately not tightened: a lab written
elsewhere with such names must still open, or it cannot be renamed. Instead the rule is
checked in two places:

- A rename is refused with a suggestion (`Edge-1` → `edge_1`).
- Deploy lists every device Kathará would refuse before it calls Kathará.

`test_the_rule_is_kathara_s_own` runs each name through Kathará's own `Machine` class, so
the two cannot drift apart. Bug 26 was a separate fault: the rename check compared names
case-insensitively, as it must for macOS and Windows, but compared against every device,
including the one being renamed. So `R23` → `r23` clashed with itself.

**F29 — The second round of test notes, 3A.1–3B.4, each with the suite passing.**

- **A pool with host bits set was quietly reinterpreted (3B.1).** `192.168.0.0/8` was
  parsed with `strict=False`, read as `192.0.0.0/8`, and the lab was addressed from
  192.0.0.x. It looked as if nothing had happened. Guessing whether the address or the
  mask is the mistake is worse than asking, so it is refused, and the message names both
  readings: `192.0.0.0/8`, or `192.168.0.0/16` to keep the address.
- **The lock gave reasons only to the keyboard (3A.3).** Shortcuts were refused with a
  message. But a disabled button fires no click, and a device that is not draggable
  simply does not move, so a mouse user met silence everywhere except the lab-rename
  field. Now a press on a disabled control says why. A drag is allowed to start, none of
  its moves is applied, and it says why. The header turns red as well (3A.2): 10.3:1 for
  the title in light mode and 10.6:1 in dark, with a solid badge at 7.9:1 and 8.2:1,
  asserted in `test_contrast.py`.
- **The lock had a gap after a reload (3A.6).** It was reported as cosmetic: "it came after
  a second but it works". In fact the design was rendered before the server had said
  whether the lab was running, which takes about a second because Docker has to be asked.
  The design was editable during that second, so an edit could change a running lab's
  design, which is exactly what D9 forbids. It is now locked until the answer arrives,
  under a neutral "Checking whether the lab is running…" rather than the red header,
  because usually it is not running.
- **Links to a shared segment all ended at the top of its node (3B.4).** The node is React
  Flow's default node, whose single target handle sits on its top edge, so a link from
  below crossed the label. Each link now aims at the node's centre and stops at its pill
  outline (`pillBoundary`, unit-tested on the flat sides and on the end caps). Only the
  drawing itself needs a check by hand.
- **Smaller items.**
  - A × closes the capture result and the Laboratory panel's message (3A.1).
  - **New…** starts an empty scenario (bug 27). The server's session reset already
    existed and had never been exposed. It matters that New resets the server too: Save
    writes to the folder the session has open (F25), so a new scenario that kept that
    folder would overwrite it.
  - The Addressing hint says in plain words that **Assign addresses** keeps every subnet
    and address you typed (bug 24).

**F20 — The "open a shell" command did not work on Windows at all.**
The first thing the user tried by hand on Windows was the command the Laboratory panel
offers to copy, `cd <lab dir> && kathara connect r1`. It failed with "'kathara' is not
recognized", and would have failed three ways over:

1. The Kathará CLI is a separate installer on Windows. The PyPI `kathara` package this
   application depends on provides the Python library but no `kathara` command.
2. Windows PowerShell 5.1, the default shell, has no `&&`.
3. In `cmd`, `cd` without `/d` does not change drive.

Every automated check had passed, because the command was only ever displayed, never run.
The panel now leads with `docker exec -it <container> <shell>`, using the container name
and shell Kathará records in the container's labels, now carried in the status response.
Docker is already a hard prerequisite, so this works in any terminal from any directory.
The Kathará form is offered second as `kathara connect -d "<dir>" <device>`, with no `cd`
and no `&&`, quoted for paths with spaces. Verified against the running lab: the displayed
command, run non-interactively, reached r1, r2 and r3. This is the kind of defect NFR-01's
manual run exists to find, and it confirms that the API-driven run could not replace it.

**F25 — Save wrote into another scenario's folder (test steps 1B.1 and 1B.3).**
Save as `homework`, reopen `homework`, move a router, Save, and the change landed in
`base-exam`. Save chose its folder from the *lab name* whenever no new name was given, and
Save as had renamed only the folder, so the copy still carried `LAB_NAME="base exam"`.
Export did the same, and would have zipped the original rather than the copy. It also
explained the Open list, where two scenarios both called "base exam" differed only by
folder. And it explained 1B.3, reported as "with validation off, an address was not saved
to `r4.startup`": the address had been saved exactly as typed, into
`base-exam\r4.startup`, while the tester (correctly) looked in `homework`. Two changes:

- Save and Export write to the folder that is open (`Session.path`). Only a scenario
  never saved is placed by its name. The new tests reproduce the step and fail without
  the fix.
- Save as renames the scenario to the new name, not just its folder. Two scenarios with
  one name look identical in Open and clash in Kathará, which identifies a running lab
  by its name. It's refused while the lab is deployed, for the same reason.

**F27 — A shared segment's node could not be moved, and could not be deleted (test steps
1D.1 and 1D.2).** A collision domain with three or more members is drawn as a node of its
own, but that node was never part of the model: its position was computed on every render
as the centroid of its members. So it followed its devices when they moved, and a drag of it
did move it on screen, but the drag was then discarded (`if (!change.id.startsWith("cd:"))`)
and the next render, on the click on the canvas, put it back. Clicking it outside connect
mode did nothing either, because the click was routed only to connect mode's "pick this
end". Delete therefore had nothing selected, and the tester had to delete the segment one
member link at a time. Two changes:

- `CollisionDomain` has an optional `position`, carried in the existing
  `# kgui:cd A subnet=… pos=x,y` comment so it survives saving and opening and leaves the
  lab an ordinary Kathará lab. While it is unset the node sits between its members, as
  before. Dragging it sets it as one undoable edit, `moveDomain`. **Tidy layout** clears it
  in the same undo step, because the layout algorithm places devices on the assumption that
  each segment sits between them, and a pinned segment would undo its work.
- Outside connect mode a click on the node selects it, the way a click on a link selects
  that link, and Delete removes the whole segment (`removeLink`). It is drawn with a heavier
  solid border, not only a colour change, so the selection reads in greyscale.

Drift compares interfaces only, so moving a segment is not reported as a difference from the
running lab. jsdom can't drag or click React Flow nodes, so the tests cover the model, the
operation, the codec round trip and the geometry. The two steps themselves need retesting by
hand.

Also from the same notes: **Ctrl+S saves** (bug 22), also from inside a field, where it
blurs the field first so a half-typed address is committed and saved. And **Save, Save as
and Open are together in the top bar**. Save as and Open used to sit in the Scenario panel
while Save was in the header. Their form and list now open in a strip under the header,
in the page flow rather than floating, so they reflow at 200% zoom (ACC-05). Escape closes
it and focus goes back to the button. Export and Import stayed in the panel at first, on
the argument that moving a scenario off the machine is a different act from saving it. The
tester looked for them in the top bar anyway (test 5C.1), so they joined it after Open;
the panel keeps the explanation of what each one does.

**F26 — Deleting a link left a gap in interface numbers, and Kathará refuses gaps (test
step 1B.3).** Link r2 to r1 (eth0) and to r3 (eth1), delete the r1–r2 link, deploy:
"Could not deploy: Interface `0` missing on device `r2`." Kathará's `LabParser` rejects a
device whose interfaces are not numbered 0, 1, 2… without a hole
(`NonSequentialMachineInterfaceError`), and it rejects the whole lab, not the one device.
The model promised gap-free numbering, but only kept the promise when *adding* an interface
(`next_interface_number`); `disconnect` and `removeLink` just filtered theirs out. Nothing
caught it because every test built its topology forwards. The fix keeps the invariant at
every removal instead of repairing it at deploy: the interfaces above the removed one move
down, keeping their domains and addresses, so what the canvas shows is what runs. Renumbering
only at generation time was rejected for exactly that reason — the canvas would say eth1
while the container had eth0, and every diagnostic and drift message would name the wrong
interface. Scenarios already saved with a gap are renumbered when opened or imported, with a
warning per interface moved. On opening, that happens *after* addresses are read back from
the `.startup` files, which still name the old interface. Verified on real containers with
the tester's own `homework` folder (`r2[1]="B"` and no `r2[0]`): it now opens with r2 on
eth0, all three routers deploy, and r2's `eth0` is up. A test feeds a gap to Kathará's own
parser, so if Kathará ever relaxes the rule, that test is where it shows.

**F24 — Three defects from test section 1A, each invisible to the suite.**

- **Clicks on a device were swallowed (1A.5: "I often have to click a router 2 or 3
  times").** React Flow passes `nodeClickDistance` to d3-drag as its click distance,
  and the default is **0**: one pixel of hand movement between press and release turns
  the click into a drag, and the click never fires. It affected every click on a
  device, most visibly in connect mode, where each click is a step. Now 5 px, and
  devices don't drag at all in connect mode, where a press can only mean "this end".
  jsdom has no pointer geometry, so only the test run by hand can confirm the fix.
- **A new device could land on an existing one (1A.2).** The next grid slot was chosen
  by device count, which after a deletion points at an occupied slot. Now the first
  slot that nothing occupies.
- **"abc" as an address was not flagged, and the panel said all was well (1A.12).** The
  model refuses a malformed address outright, so the addressing check, which has a rule
  for exactly this, never ran: the request was rejected with a 422. The interface
  ignored the failure and kept showing "No addressing problems found". A refused check
  now shows as an addressing error. The server's validation location
  (`nodes → 0 → interfaces → 1 → ip`) is kept on the error, so the message names the
  device and interface ("r1 eth0: 'abc' is not a valid address…"), in the panel and in
  the failure banner alike. A check that fails for any other reason says so, instead of
  leaving the previous answer standing.

**F23 — Every failed request was invisible on screen (test step 0.8).**
The step was "launch with a workspace path containing a space". Save then failed every
time, and the only sign was "Not saved yet" staying put. Two defects stacked:

1. **The path wasn't the space; it was a line break.** The command wrapped in the
   terminal with the closing quote on the next line, so the workspace was
   `'C:\Temp\kgui test\n'`. Windows can't create that, the server answered every Save
   with WinError 123 as a bare 500, and the application had started as if nothing were
   wrong. Now `--workspace` trims surrounding whitespace, refuses a control character
   anywhere else with a reason ("Was the command split across two lines?"), and creates
   the folder at startup so a bad path fails before the browser opens. An `OSError`
   handler in `main.py` turns any file-system refusal into a readable reason, with
   control characters in the path made visible.
2. **The interface said nothing, and this is the bigger finding.** Twelve failure
   paths (save, open, import, export, capture, arrange, deploy, stop, verify, check,
   wipe, the initial load) reported through the notice channel, which is rendered only
   in the visually hidden live region. A screen-reader user heard every failure; a
   sighted user saw none of them. It was invisible to the tests too, which checked the
   live region's text and so passed. A single `fail()` in `App.tsx` now sends every
   failure to the visible, dismissable error banner, which the live region already
   announces as an alert.

Reproduced end to end with the exact argument the user's PowerShell produced: a trailing
line break is trimmed and Save writes into `C:\Temp\kgui check 08\zero-eight`; one inside
the path is refused before startup. It fits the pattern of F18–F22: the defect was real
all along, and only a person using the application saw it.

**F22 — Two more things only a real Windows console shows (bug 21).**
The user's transcript of the corrected build instructions from F21 found two more problems:

1. **`npm` would not run at all.** Windows' default PowerShell execution policy is
   *Restricted* (every scope `Undefined`, verified on this machine), and Node installs
   `npm` as `npm.ps1`. The instructions now say `npm.cmd` in PowerShell, which Node ships
   alongside it and which needs no change to security settings. Verified under
   `-ExecutionPolicy Restricted`: `npm` fails with the user's exact error, and `npm.cmd`
   runs the build. It never showed up in development because the shell the assistant
   runs commands in uses `Bypass` for its own process. That is the same blind spot as
   F20 and F21: a Windows claim tested in a shell that isn't the user's.
2. **Stopping with Ctrl+C printed two chained tracebacks.** A Windows console delivers
   Ctrl+C to every process attached to it, so the server started by `uv run` receives it
   twice. uvicorn takes the second as "force exit" and skips its orderly shutdown, so the
   lifespan task is cancelled and logged at ERROR level, and it then re-raises
   `KeyboardInterrupt` for good measure. The stop was clean but looked like a crash.
   Reproduced exactly by raising SIGINT twice 50 ms apart in-process (a single SIGINT
   exits cleanly, which is why a first attempt to reproduce it failed). Fixed with
   `lifespan="off"`, since the application has no startup or shutdown hooks, and by
   catching the re-raised interrupt. `tests/test_cli.py` guards both, and the in-process
   reproduction now ends with "Kathara GUI stopped." and exit code 0.
   *The same duplicate, later:* the user's transcript of test step 0
   (kept with the test report) showed it could also arrive **after** "stopped", during
   interpreter shutdown, where nothing catches it: "Exception ignored in atexit callback
   … KeyboardInterrupt". Reproduced by raising SIGINT from an atexit handler. `main()`
   now ignores SIGINT as its last act, since the process has nothing left to interrupt.

A question the user asked after these fixes ("`uv run kathara-gui` alone works too, where is
the difference?") exposed a quieter trap. `uv run` always runs the current backend but
serves whatever interface was last built, so after a pull that changes the frontend it
starts cleanly and silently shows the old interface against the new backend, which looks
exactly like a fix that didn't work. In a source checkout, startup now compares
`frontend/` with `static/index.html` and warns, with the platform's rebuild command,
when the build is missing or older. It only warns: it never blocks startup and never runs
npm. Verified under `-ExecutionPolicy Restricted`: silent on a fresh build, a warning after
touching a source file, silent again after `npm.cmd … run build`.

**F21 — The documentation's own commands did not run on Windows (bug 21).**
The build instructions in `USAGE.md` said `cd frontend && npm install && npm run build &&
cd ..`. Pasted into Windows PowerShell 5.1, the shell Windows 10 and 11 open by default,
it failed before running anything: "The token '&&' is not a valid statement separator in
this version." That is the same cause as F20, this time in the documents rather than the
interface. Every command a user is told to type is now one per line, and
`npm --prefix frontend …` replaces `cd frontend && …`, so the same lines work in
PowerShell, `cmd` and a Unix shell. The API examples, which used `curl` (an alias for
`Invoke-WebRequest` in PowerShell 5.1) and `$(…)`, gained PowerShell versions. Those were
**run against a live server before being written down**, and the first draft was wrong:
`ConvertTo-Json` serialises the hidden properties `Get-Content` attaches to a string, and
the server rejected the body. The lesson from F20 and F21 together: nothing written for a
user to type has been tested on Windows until it has been typed on Windows.

**F19 — A standing notice masked everything said after it.**
The live region announced `notice ?? status ?? lastAnnouncement`. Every deploy and stop
sets a notice, and only drawing a link cleared it, so after the first deploy a failed save
or capture was never announced, and neither was any later edit's own description ("Added
router r2"). A screen-reader user would have stopped hearing what their actions did for
the rest of the session. No test caught it, because each test checked one message in
isolation. Found while writing the D9 tests, where "Capture, then stop" failing had to be
heard. The two channels are now one, a successful edit clears the standing notice, and a
test asserts that edits are announced again after a stop. Worth knowing before the NVDA
pass (ACC-08), which is exactly where this would have surfaced, as "it goes quiet after a
while". *(That pass was later dropped by D10.)*

**F18 — A full disk silently corrupts Docker images, and pulling again does not repair
them.** Found on the first Windows session, 2026-09-26. Drive C: was down to 4.6 MB, and
Docker Desktop's storage went read-only
(`write /var/lib/docker/network/files/local-kv.db: read-only file system`) and then stopped
("Docker Desktop is unable to start"). Freeing space brought it back, deployment worked
again, and 23 of 30 integration tests passed. The other seven failed because every command
run *inside* a container failed: `exec /usr/sbin/ip: exec format error`. Inside the local
`kathara/base` and `kathara/frr`, `ip` and `ping` were **zero bytes**. Reading the image
straight from Docker Hub showed `ip` at 760 KB and `ping` at 90 KB, so upstream was fine
and the local copy was damaged. Neither `docker rmi` plus pull nor `docker system prune -a`
fixed it: with the containerd image store Docker keeps the unpacked layer snapshots, and
the pull reports "Download complete" without fetching a byte. A "Clean / Purge data" that
did not recreate `docker_data.vhdx` did not fix it either; **Reset to factory defaults**
did. It gave a fresh `docker_data.vhdx`, `ip` at 759,984 bytes, and all 32 integration
tests passed. Two lessons. First, a test
failure caused by the environment can look exactly like a code defect, and would have sent
the Windows run chasing a non-existent exec bug. Second, the preflight probe (FR-20) could
cheaply check that `ip` is non-empty in the images it needs; not done yet.

**F17 — A timestamp inside a file defeats reproducible output, and looks like flakiness.**
Scenario exports use fixed zip timestamps so that sending the same scenario twice produces
the same bytes. `kgui.json` then carried a `saved` field, which meant two exports matched
only when both landed in the same second — the test asserting reproducibility failed at
random, roughly once in a handful of runs, and read as a flaky test rather than the real
defect underneath. It was found by a suite run that followed a documentation-only change,
which is the tell: nothing that could have affected it had changed. The field is gone, and a
second test asserts the *absence* of any time-varying key, because the byte comparison alone
can pass by luck.

**F16 — `get_machine_stats` samples CPU and memory, and cost ten seconds a call.**
`runner.status` asked Kathará for each device's statistics and read one field from the
answer: the container's state. Measured on a five-device lab, that was **10.1 seconds** —
paid on every deploy, undeploy and verify, for numbers this application has never displayed.
`get_machines_api_objects` answers the same question in **0.05 seconds**, a two-hundredfold
difference. Worth writing up twice over: it is the single largest performance defect found
in the project, and it was invisible because the wait looked like Docker being Docker. It
also unblocked a feature — continuously re-checking the running lab as the canvas is edited
was unthinkable at ten seconds a check and is routine at fifty milliseconds. *(That
re-check was later removed by D9, which locks the canvas while deployed; the fifty
milliseconds is what makes the on-request check feel instant.)*

**F15 — An absolutely positioned control inside a scrolling box scrolls away with it.**
The panel dividers were pinned to the panel's edge with `top: 0; bottom: 0`, and the panel
was the scroll container — so the divider was reachable at the top of the panel and gone
once it had been scrolled. Splitting each panel into a fixed shell and an inner scrolling
wrapper fixes it, and gives somewhere to put `scrollbar-gutter: stable`, which was the other
half of the report: an overlay scrollbar takes no space until it appears, so it was landing
on the controls at the panel's right-hand edge.

**F14 — A control outside every landmark is a control a screen reader user meets as an
orphan.** The panel dividers were first placed between the `aside` and the `main`, which is
where they belong visually and nowhere semantically: axe's `region` rule failed immediately.
Moving each divider inside the panel it resizes fixed the violation and improved the
meaning — the control now belongs to the thing it acts on. Cheap to find because the axe
pass runs on every commit; expensive to find in a screen-reader session months later.

**F13 — Zoom is a layout problem, not an accessibility afterthought.**
ACC-05 was carried for months as "needs the Windows VM", which was simply wrong — the defect
was two panels fixed at 340 and 300 pixels with `flex-shrink: 0`. At 200% on a 1280-pixel
display the viewport is 640 CSS pixels, so the panels consumed all of it and the canvas was
pushed behind a horizontal scrollbar, which is precisely what WCAG 1.4.10 forbids. Zoom and a
narrow window are indistinguishable to a stylesheet, so supporting one supports the other.
The lesson for the write-up: an accessibility requirement parked against hardware deserves
re-reading, because some of them are ordinary bugs wearing a label.

**F12 — Contrast ratio cannot tell you whether two surfaces look like the same colour.**
The device block was a blue tint on a blue-grey panel: 1.05:1 apart in light mode and
1.013:1 in dark, which is to say invisible, and a border did not rescue it. No lightness
test could have caught that, because lightness was never the problem — hue was. The tint is
now violet, a different hue family, and a second test measures the largest per-channel
difference between each block and the panel behind it. The pair is the honest arrangement:
one test for whether text can be read, one for whether the surfaces are different colours at
all. Reported as "it blends with the background, never mind the border".

**F8 — Blue against amber does not survive greyscale, so shape has to carry it too.**
The two working panels needed telling apart. Blue/amber is the right hue pair for
protanopia and deuteranopia, but measuring the tints put them 1.02:1 apart in luminance:
identical to someone with no colour vision, and identical on a monochrome display. The
accent edges therefore differ in *style* — solid against dashed — and a test asserts the
tints really are that close, so the styling can be simplified if a future palette separates
them. The same reasoning already governs the device-state rows, and is worth stating once
in the thesis: a colour pair chosen for the common deficiencies is not automatically a
colour pair that is safe alone.

**F7 — `hostname` in `vtysh` is not a router setting, and cannot be captured.**
Kathará's FRR image runs with `no service integrated-vtysh-config`, and under it `vtysh`
handles `hostname` itself instead of passing it to the daemons — the prompt changes for that
session, `vtysh` prints "this version of vtysh never writes vtysh.conf", and every daemon's
config on disk keeps the old name. A capture therefore records the old hostname, which is
faithful rather than broken. Verified directly: in one `vtysh` session `show running-config`
lists both `hostname r1` and `hostname siemanko`; in the next, only `hostname r1`. The
supported route is the device name, which FRR takes from the container — renaming the device
in the editor and redeploying gives `hostname siemanko` in both the live configuration and
the capture. Worth stating in the thesis: it is the one place where configuring a device
through the terminal does *not* round-trip, and the reason lies in FRR, not the tool.
Rechecked on 2026-10-25 against FRR 10.5.3 (test 5A.8 reported both hostnames in a captured
file). The capture still recorded only `hostname r1` after a one-shot `vtysh -c`, an
interactive session, `write memory` and `write integrated`, and a redeploy came up as `r1`.
The daemons' files on disk keep `hostname r1` even after `write memory`. Only the session
that typed `hostname test` lists both lines. The tester's retest agreed, so the capture
stays as it is. Recording `hostname test` would put a name in `frr.conf` that the redeploy
overrides with the device name anyway.

**F5 — Windows specifics inherited from Kathará:** Docker Desktop ≥ 2.5 with the WSL2
backend, Linux containers only ("Use Windows Containers" must be off), lab drive shared in
Docker settings. The Kathara **CLI** works only under PowerShell, not cmd — which the Python
API sidesteps, retroactively validating that choice.

---

## 7. Cross-platform correctness

Dropping binaries did not drop this work; these are runtime bugs.

- **CRLF corruption** — the highest-likelihood defect. Guarded by `write_text_lf()` + tests.
- **Windows reserved names** — `con`, `prn`, `aux`, `nul`, `com1`… silently fail to create a
  directory. Guarded by `domain/naming.py`.
- **Case collisions** — `R1`/`r1` are distinct on Linux but merge on APFS and Windows.
- **Windows path length** — 260-char default limit; keep generated paths shallow.
- **Docker connection** — unix socket vs. `npipe` on Windows.
- **Browser matrix** — Safari is the usual outlier and is the macOS default.

---

## 8. Open items

*All closed: each is struck through, resolved or dropped (D11, D14).*

0. **Autosave, and what happens to Save / Save as.** Raised on 2026-09-18: the scenario is
   already a folder of text files in a known place, and deploy writes it without being
   asked, so an explicit Save is ceremony around something that is already true. Import and
   export are *not* the same thing and stay — they cross the machine boundary, which saving
   does not. Two defects have to be fixed before autosave would be an improvement rather
   than a hazard, and both are real today:

   - **`write_lab` prunes the files of departed devices.** Deleting a device therefore
     deletes its captured `frr.conf`, and undo restores the model but cannot restore the
     file. Harmless while saving is deliberate; with autosave every accidental deletion
     loses configuration immediately. Autosave must not prune — leave that to deploy and
     export, which need a clean lab anyway.
   - ~~**Renaming a scenario orphans its folder.** Verified: save as "untitled", rename to
     "bgp exam", save, and the workspace holds both.~~ Changed by F25 (2026-09-27): Save
     now writes to the folder that is open, so a rename no longer leaves a copy behind.
     ~~What remains is cosmetic: the folder keeps its old name.~~ F34 (2026-10-25): the
     folder is renamed with the lab, so this blocker is gone. The pruning one above
     remains.

   Dropped by the user on 2026-10-29 (D11): Save stays deliberate. The pruning defect
   above matters only with autosave, so it stays as it is.

0b. **Reported from 2026-10-24.** From `bugs/reported-defects.txt` 23–41 (23–31 raised on the macOS machine; 39–41 from the 2026-11-05 meeting notes, logged 2026-11-08 after the fixes were already in)
   and from the machine-2 notes in `docs/TEST-PROCEDURE-WINDOWS.md`. Each becomes a finding
   in §6 when it is fixed, and is struck through here.

   *Defects*
   - ~~**Uppercase device names** (bug 25).~~ F28.
   - ~~**Renaming `R23` to `r23`** reports that the name exists (bug 26).~~ F28.
   - ~~**A pool such as `192.168.0.0/8`** does nothing and says nothing (test 3B.1).~~ F29.
   - ~~**Edits refused while a lab runs give no message** (test 3A.3).~~ F29.
   - ~~**Links to a shared segment all end at the top of its node** (test 3B.4).~~ F29.
   - ~~**A loopback address is not captured to the startup files** (bug 30).~~ F30.
   - ~~**The lock takes about a second to return after F5** (test 3A.6).~~ F29: the design
     *was* editable during that second.
   - ~~**A loopback set in `vtysh` is captured into both `frr.conf` and `.startup`**, and
     then cannot be removed (found from a question, not a step).~~ F31.
   - ~~**A scenario reopened while its lab runs is shown as stopped**, so it cannot be
     stopped or captured (test 3E.2).~~ F33.
   - ~~**Two labs can be given the same name**, and the folder is not named as the lab
     (test 3E.2).~~ F34.
   - ~~**Assign addresses keeps addresses outside the domain's subnet** (bug 33).~~ F35.
   - ~~**Check for changes says nothing when a container is removed** (bug 35).~~ F35.
   - ~~**Deploy after a Docker restart fails** with "(232, 'WriteFile', …)", and exited
     containers should be cleared without asking (test 3E.3).~~ F36.
   - ~~**Deleting an address in a container and capturing leaves it on the canvas**
     (test 4B.2).~~ F37.
   - ~~**Importing a lab with the name of one in the workspace replaces it without
     warning** (test 5C.1).~~ F39.
   - ~~**A zip renamed `student.zip` still imports as `strict exam`**; the file's name
     should name the lab (test 8.2).~~ F40.
   - ~~**"Imported from outside this application" could not be found** (test 9A.1).~~ F41,
     passed on retest.
   - ~~**An imported, configured lab shows no daemons** (bug 39).~~ F60: the daemons file
     was read only from `etc/frr`, and Netkit keeps Quagga's in `etc/zebra`.
   - ~~**Imported routers get no image**, so they deploy as `kathara/base`, which has no
     routing at all (bug 40).~~ F60. The reported part was the missing default; **Apply to
     all routers** itself already existed from F30.
   - ~~**Configuration in `etc/zebra` is ignored in favour of an empty `frr` folder**
     (bug 41).~~ F60.

   *Requests*
   - ~~Overlapping subnets on two collision domains (a VPN lab) should be a warning
     (bug 23).~~ F30.
   - ~~Explain what **Assign addresses** keeps (bug 24).~~ F29.
   - ~~**New scenario** (bug 27).~~ F29.
   - ~~**Loopback interfaces** (bug 28).~~ F30. Rows with **+** and **−**, as asked
     afterwards: F31.
   - ~~**Capture, then redeploy**, and say that a redeploy loses container changes
     (test 3E.1).~~ F32.
   - ~~**Every FRR daemon** (bug 29), and **Apply to all routers** (test 3B.1).~~ F30.
   - ~~**Privileged mode** for a device (bug 31).~~ F30; never run elevated, by decision (D14).
   - ~~A **stronger colour for the read-only bar** (test 3A.2).~~ F29.
   - ~~A **close button on status-bar notifications** (test 3A.1).~~ F29.
   - ~~A **shorter overlap warning**, the fact alone (bug 32).~~ F35.
   - ~~A **close button on the link checks** (bug 34).~~ F35.
   - ~~"…or press **Stop every lab**" after Kathará's "Please run `kathara wipe`", and that
     button **available at any moment**, even with no lab detected (test 3E.3).~~ F36.
   - ~~**Offer a capture before Verify links** when the containers differ (test 4B.2).~~
     F37.
   - ~~**Say when a capture leaves out a second address** on an interface (test 4B.2).~~
     F37.
   - ~~**Connect mode above the collision domain list, blue when on** (bug 36).~~ F38.
   - ~~**Export and Import in the top bar** beside Open and Save as (test 5C.1).~~ F39.
   - ~~**Export and Import explain themselves on the first press**, and act on the second
     (bug 37).~~ F41, passed on retest.
   - ~~**Collapsible, rearrangeable right-panel sections** (the tester's note 3).~~
     F43, in both panels, remembered between launches.
   - ~~**An ⓘ in the top bar explaining every button**, hidden by default (the tester's
     note 4).~~ F44.
   - ~~**A `kgui` command with `kgui --help`** (the tester's note 5).~~ F45: the
     command stays `kathara-gui`, as the user chose; what was missing was an install that
     works, now `install.cmd` / `install.sh`.
   - ~~**Hide a side panel completely, and show it again easily** (the tester's note
     6).~~ F57, 2026-10-30.
   - ~~**While a lab runs, a drag on a zone moves the canvas** (the tester's note
     7).~~ F58, 2026-10-30.
   - ~~**An encrypted exam export**, with a password guarding the exam switches
     (the tester's note 1).~~ F48, 2026-10-29: the sealed export stays; the
     password on the switches was removed on 2026-10-30, because a student could defeat
     it without trace (F51, D12), and restored the same day as a deterrent (D13, F54).
   - ~~**A captured `frr.conf` holding both `hostname r1` and `hostname test`** (test
     5A.8).~~ Not reproduced on FRR 10.5.3 by four routes, and the tester's retest gave the
     same result. Not a defect: F7 holds, and capturing a hostname the daemons never
     received would write one that never takes effect.
   - ~~Test 3A.1's "Time: ____ s" is for the tester to time by hand; reword it.~~ Reworded.

   *Already built.* The machine-1 note on test 0.6 asked for a warning on Ctrl+C that
   deployed labs keep running, and for a button that runs `kathara wipe`. Both exist: the
   warning is printed by `cli.py`, and the button is **Stop every lab** in the Laboratory
   panel (D9 addendum). That is a discoverability problem, not a missing feature: the
   tester did not find the button.


1. ~~Python version~~ — ✅ resolved: 3.12–3.14 all work.
2. ~~**Rewrite the thesis paragraph** promising standalone executables (see D6); raise at the
   next check-in.~~ Rewritten on 2026-11-01 in the thesis text, in English and
   Polish: a Python application serving its interface to the browser, installed by
   `install.cmd` / `install.sh` and removed by `uninstall.cmd` / `uninstall.sh` (F45).
3. ~~**Windows and Linux test machines.**~~ Windows: resolved on 2026-09-26, a real
   Windows 10 machine, where all 32 Docker integration tests pass. ~~A manual Linux run is
   still not recorded.~~ Linux: the application works there as it does on macOS, the
   platform it was built on; CI runs the unit tests on Ubuntu, macOS and Windows, and the
   Docker tests on Ubuntu. The user decided on 2026-11-01 that no separate manual Linux
   run is needed.
4. **Apple Developer certificate** — no longer needed under D6. Closed.
5. ~~**Built-in lab library** (FR-33, SHOULD; it was MUST in the original list) is content
   authoring, not engineering. 3–4 curated examples, not a broad library.~~ Dropped, D11.
6. ~~**PDF manual viewer** (FR-34, COULD) — cheap via PDF.js. Only if ahead of schedule.~~
   Dropped, D11.
7. ~~**The device pictures' licence** (F46).~~ Checked on 2026-11-01: allowed. Cisco's
   topology icons page says "You may use them freely, but you may not alter them"
   (https://www.cisco.com/c/en/us/about/brand-center/network-topology-icons.html), and its copyright page "Use of these element icons (in an unmodified format)
   is authorized, without additional permission from Cisco" (https://www.cisco.com/c/en/us/about/brand-center/copyright-use.html). No credit line is
   required for icons. Ours are unaltered in shape and colour: `scripts/icons_to_png.py`
   only converts CMYK to RGB and makes the white ground transparent, by flood fill from the
   border, so the white arrows and screen stay; the dark theme's outline is a CSS
   `drop-shadow` around the picture, not a change to it. That is our reading, not a legal
   opinion. Recorded in `icons/NOTICE.md` and README's licence, and cited in the thesis's
   references (`docs/DESIGN.md`, References).

---

## 9. Verification

**CI, all three OSes, every commit:** unit tests (the bulk of coverage, no Docker needed);
codec round-trip; assertion that no generated artifact contains `\r`; name validation;
clean-install smoke test; axe-core from Phase 6. Docker-dependent tests run on the **Linux
runner only** — Windows runners cannot reliably run Linux containers.

**End-to-end acceptance** (mirrors thesis scenarios 3A/5A):

1. Draw a 3-router OSPF triangle.
2. Auto-allocate addressing; confirm the conflict detector rejects an overlapping subnet.
3. Deploy → 3 containers running.
4. Diagnostics → all links pass; break an interface, re-run, assert it is flagged with icon
   and text, not colour alone.
5. Change config by hand in a container, "Capture running state", assert the change is in the
   exported scenario.
6. Undeploy, reimport, redeploy → identical running config **and identical node positions**.
7. Import a lab made without this application: addressing recovered from its `.startup`
   files, and a readable layout applied to a lab that carries no coordinates.

*Steps 5 and 6 were walked through against real containers on 2026-09-10 and pass: configure
`network 10.20.0.0/24 area 42` inside r1 by hand, capture (r1 yields 11 lines to r2's 7),
save, reset, reopen — name and both canvas positions restored — then redeploy from the
reopened scenario and the OSPF area is still configured. Export and re-import as a
submission round-trips too.*

*Step 7 was walked through on 2026-09-12: a five-device campus lab with no positions, no
`# kgui:` comments and its addressing split between `ip address add` and `ifconfig` forms
imports with every address recovered, zero addressing errors reported, kinds inferred, and a
core-distribution-access layout with no crossings. Changing a PC's address inside its
container and capturing puts the new address on the canvas and in the regenerated
`.startup`.*

**Manual, per platform:** fresh install; full acceptance run on Windows 11 (done,
2026-11-01) and macOS; Linux works as macOS does and is covered by CI (§8, item 3); Ctrl+C with a lab deployed says how many devices are still running, and "Stop
every lab" then clears them (D9 addendum); legacy `lab.conf` without positions gets a
readable auto-layout; keyboard-only build and deploy. (A screen-reader pass on the canvas
tree view was on this list until D10 put screen readers out of scope.)

*"Killing containers externally makes the GUI reconcile rather than lie" used to sit in that
manual list, and the defect it describes shipped — a check nobody runs catches nothing. It is
now automated at both levels: `tests/test_runner_status.py` for the state mapping, and a
docker-marked test that stops a real container mid-lab and asserts the runner reports it
exited. Anything in the manual list that can be pinned down this way should be.*
