# Requirements

The stabilised list of what this application must, should and will not do.

Written 2026-09-08, at the supervisor's request.

**How to use it.** A change of scope means a change to this document first. An item not on
this list is not in the project — that is the point of having it. Status is updated as work
lands; priority is only changed deliberately.

> **A note on the references in this file.** Identifiers of the form `D11` and
> `F60`, and mentions of `PLAN.md` and `bugs/`, point into the project's
> development record: a decision log, sixty-three findings and the reported
> defects. That record is kept privately, because it quotes meetings. The
> requirements below stand on their own; the references are there so the
> history is traceable by the author, not because the reader needs them.


## Sources

1. The nine capabilities in `docs/DESIGN.md` Appendix A, agreed with the supervisor.
   Revised on 2026-10-25 where the application deliberately does otherwise: verification
   results in words and symbols rather than glowing links (Capability 4), no colour-blindness
   profile, scaling by the browser and system, and the system's dark or contrast theme
   (Capability 6, ACC-03–ACC-06), and import from a file rather than pasted text (9B). Also
   revised that day: screen readers are out of scope (D10 in `PLAN.md`), so Capability 6
   no longer promises "strict" WCAG 2.1 adherence. The original wording is in git; the
   revisions were shown to the supervisor.
2. Supervisor meetings, most recently on 2 September 2026.
3. Critical analysis of the Netkit Lab Generator: the absent features there are requirements
   here (see `docs/DESIGN.md` §7).
4. Constraints discovered while building — see the Findings sections of `PLAN.md`.

## Priority

Against the **~15 December 2026** submission deadline, not against ambition.

| | Meaning |
|---|---|
| **MUST** | The thesis is incomplete without it |
| **SHOULD** | Materially improves the result; planned, but droppable under time pressure |
| **COULD** | Only if genuinely ahead of schedule |
| **WON'T** | Deliberately excluded, with a stated reason |

Status: ✅ done · 🔨 partial · ⬜ not started · ✖ dropped by decision (D11, 2026-10-29)

---

## 1. Functional requirements

### Topology design — Capability 1

| ID | Requirement | Pri | Status |
|---|---|---|---|
| FR-01 | Place, rename and delete devices: router, switch, PC, server | MUST | ✅ |
| FR-02 | Connect two devices by direct interaction, not by filling a form | MUST | ✅ |
| FR-03 | Attach a device to an existing collision domain (shared segment) | MUST | ✅ |
| FR-04 | Edit device properties: image, memory, routing daemons | MUST | ✅ |
| FR-05 | Assign an address per interface | MUST | ✅ |
| FR-06 | Allocate subnets and host addresses automatically | MUST | ✅ |
| FR-07 | Pin a chosen subnet to a collision domain; allocate the rest around it | SHOULD | ✅ |
| FR-08 | Detect addressing conflicts, led by two subnets on one collision domain | MUST | ✅ |
| FR-09 | Label interfaces on the canvas (`eth0`, `eth1`, `lo`) | SHOULD | ✅ |
| FR-49 | A feature switch that shows each interface's host part beside its label (`eth0 .1`), cut at the octet the prefix ends in | SHOULD | ✅ F53 |
| FR-50 | Slide a link's label along its link, staying on it, so crossing links' labels need not sit on one another; from the keyboard too | SHOULD | ✅ F55 |
| FR-10 | User-drawn logical zones (Area 0, backbone, AS1) as a separate layer | SHOULD | ✅ F49 |
| FR-51 | Text labels placed anywhere on the canvas, inside a zone or outside it, each with a font size of its own; from the keyboard too | SHOULD | ✅ F56 |
| FR-39 | Loopback addresses on a device, any number, generated, imported and captured (those set in FRR stay in `frr.conf`) | SHOULD | ✅ |
| FR-40 | Every routing daemon FRR offers, and one action to give all routers the same set | SHOULD | ✅ |
| FR-48 | Add a device by dragging it from the palette onto the canvas, where it lands | MUST | ✅ F52 |
| FR-41 | Run a device privileged, and say what that needs before deploying | COULD | ✅ built and tested (F30); never yet deployed elevated |

*FR-39–FR-42 came from the tester's notes on 2026-10-24 (bugs 27–31, test step 3B.1); see
F30 in `PLAN.md`. FR-43–FR-45 came from test steps 3E.1 and 3E.2 on 2026-10-25; see
F32–F34.*

*FR-09 and FR-10 are from the 2 September meeting, where interface labelling was judged
important for teaching. FR-10 is a whole second object type on the canvas — roughly a week — and is
`SHOULD` for that reason.* *Built on 2026-10-29 (F49): rectangles, ellipses and clouds,
named, behind the devices, moved and resized independently of them as the supervisor
asked, and kept in `lab.conf` as `# kgui:zone` comments.*

*FR-48 was missing from this list until 2026-10-30, when the user noticed it: the
specification's MoSCoW list names "(Drag & Drop)" under the topology editor, a MUST, and
Scenario 1A has the instructor drag router icons onto the canvas. Devices were added only
by pressing a button. Built the same day (F52); the button stays, as the keyboard way.*

*FR-49 was asked for by the user on 2026-10-30: with the switch on, `eth0` on the canvas
reads `eth0 .1` for 192.168.0.1/24 and `eth0 .0.1` for 192.168.0.1/16, so the addressing
plan can be read off the diagram. Built the same day (F53), off by default; on by default
since 2026-11-01, at the user's request.*

### Scenario management — Capability 2

| ID | Requirement | Pri | Status |
|---|---|---|---|
| FR-11 | Import an existing `lab.conf` | MUST | ✅ |
| FR-12 | Export a `lab.conf` and lab directory | MUST | ✅ the export is a zip of the whole folder |
| FR-13 | Import then export must not lose unmodelled options | MUST | ✅ |
| FR-14 | Save a project to a file and reopen it | MUST | ✅ |
| FR-15 | Derive variants of a scenario (exam groups) | WON'T | ✖ D11 |
| FR-42 | Start a new, empty scenario | SHOULD | ✅ |
| FR-43 | One name per lab: unique in the workspace, and the folder is the name | SHOULD | ✅ |
| FR-44 | Another scenario can be opened while a lab runs, and reopening the running lab's scenario shows it running, with Stop and Capture | SHOULD | ✅ |

*FR-11/12 are the requirement the prior-art tool fails hardest: it is a generator, not a tool
for existing labs. They must reach the interface, not just the API.*
*FR-14: ~~the "Save" button only updated the in-memory session; there was no file.~~ Save
writes the scenario folder since Phase 5, and the folder is the lab's name (F34).*
*FR-15 was explicitly deferred by the supervisor to the next meeting, and dropped by the
user on 2026-10-29 (D11): Save as already makes a variant.*

### Deployment — Capability 3

| ID | Requirement | Pri | Status |
|---|---|---|---|
| FR-16 | Deploy the whole topology with one action | MUST | ✅ |
| FR-17 | Stop a running lab | MUST | ✅ |
| FR-18 | Ask before stopping anything already running, and say what will stop | MUST | ✅ |
| FR-19 | Redeploy a single node without restarting the lab | SHOULD | ✅ F50: restart the selected devices from their files; measured 3.3 s, the rest untouched |
| FR-20 | Check the environment first and report a remedy, not a fault | SHOULD | ✅ |
| FR-21 | Warn when the running lab differs from the topology, and say what differs | MUST | ✅ |
| FR-35 | Report each device's real state, separating a container that has stopped from one that was never started | MUST | ✅ |

*FR-35 was added after the interface reported a lab as running whose containers had all
exited overnight — Docker keeps reporting a container after it dies, and the status check
read only whether a report existed. The two states need distinguishing because a stopped
container still holds its name and must be cleared before deploying again.*
*FR-19 is the item the supervisor was most enthusiastic about. `undeploy_lab` accepts
`selected_machines`, so teardown is supported; reconfiguring one node interacts awkwardly
with regenerating the lab directory. **Spike before promising it.*** *Spiked and built on
2026-10-29 (F50): regenerating turned out harmless, because the design is read-only while
the lab runs (D9), so only `.startup` files the model owns are rewritten, unchanged.*
*FR-21 lists each difference in words rather than showing a badge, because the reported
confusion was not "something changed" but "which thing" — an address edited on the canvas
made Verify links report the old one, correctly, with nothing to explain why.*
*FR-21 was reworded on 2026-09-26 with D9. The design is now read-only while deployed
(UX-16), so the canvas can no longer be the side that moved. What remains to detect is a
change made inside a container, which is checked on request rather than on a timer
(NFR-11).*

### Verification — Capability 4

| ID | Requirement | Pri | Status |
|---|---|---|---|
| FR-22 | Test connectivity between every pair sharing a collision domain | MUST | ✅ |
| FR-23 | Report per-link results, distinguishing untestable from failed | MUST | ✅ |

### State extraction — Capability 5

| ID | Requirement | Pri | Status |
|---|---|---|---|
| FR-24 | Pull running configuration out of live containers | MUST | ✅ |
| FR-25 | Package topology, lab and metadata into one shareable file | MUST | ✅ |
| FR-26 | Reopen such a package and restore the topology and its layout | MUST | ✅ |

*The mechanisms all exist and are tested against real containers — capture, package, reopen.
~~What is missing is the interface.~~ It reached the interface in Phase 5 (Capture, Save,
Export, Import, Open), and the end-to-end case in PLAN.md §9 passes against real
containers.*

### Exam mode — Capability 8

| ID | Requirement | Pri | Status |
|---|---|---|---|
| FR-27 | Withdraw assistive features per scenario, enforced on the server | MUST | ✅ against the page; not against the owner of the machine (F51, D13) |
| FR-28 | Interface for an instructor to set those toggles | SHOULD | ✅ F48, the Feature switches section |
| FR-29 | Persist the toggles inside the scenario package | SHOULD | ✅ |
| FR-47 | A password-sealed export, and an author's lock on the toggles that reveals a change made in place outside the application | SHOULD | ✅ F48, D13 (note 1); not a copy of the original put back (F51) |

### Import of legacy labs — Capability 9

| ID | Requirement | Pri | Status |
|---|---|---|---|
| FR-30 | Preserve canvas positions across a save/load cycle | MUST | ✅ |
| FR-31 | Lay out a `lab.conf` that carries no positions | SHOULD | ✅ |
| FR-36 | Recover device configuration from a lab's own files on import; since F60 also Quagga's (`etc/quagga`) and Netkit's (`etc/zebra`), run on `kathara/quagga` (converted to FRR only for a router naming an FRR image), and an image for every device | MUST | ✅ F60 (test 9B.4) |
| FR-38 | Work out each collision domain's subnet from the addresses on it | SHOULD | ✅ |
| FR-37 | Capture live interface addresses back into the topology (one per interface; any other is named in the capture message) | MUST | ✅ |
| FR-45 | Offer to capture before a redeploy replaces the running containers | SHOULD | ✅ |
| FR-46 | Lay out an imported BGP lab's autonomous systems as separate clusters, each in its own zone; since F59 also OSPF areas round the backbone, by Tidy layout too, and zones round them on request | SHOULD | ✅ F49, F59 (tests 9B.2, 9B.3, 9C.2) |

### Supporting

| ID | Requirement | Pri | Status |
|---|---|---|---|
| FR-32 | Terminal to a running device inside the application | WON'T | ✖ D11 |
| FR-33 | Ship two to four example scenarios | WON'T | ✖ D11 |
| FR-34 | View a PDF lab manual alongside the topology | WON'T | ✖ D11 |

---

## 2. Non-functional requirements

| ID | Requirement | Pri | Status |
|---|---|---|---|
| NFR-01 | Run on macOS, Windows and Linux | MUST | ✅ Windows: whole acceptance run passes over the API, 44 Docker tests (47 since F50, passing on 2026-10-30); browser pass by hand at 117 of 121 steps, accepted by the tester on 2026-10-27; the other four are *not built*. Grown to 142 steps with later features, completed on 2026-11-01 and again by 2026-11-05: 140 passed, 2 *not built*. macOS: built and run there from the start. Linux: works as on macOS; CI runs the unit tests on Ubuntu, macOS and Windows, and the Docker tests on Ubuntu. No separate manual Linux run is needed (the user's decision, 2026-11-01) |
| NFR-02 | Install with one command; end users need Python and Docker only | MUST | ✅ `install.cmd` / `install.sh`; passed on a clean Windows 11 machine 2026-10-29 (steps 0.9, 0.10); the wheel is tested to carry the interface (F45, bug 38) |
| NFR-03 | End users never need Node | MUST | ✅ for a released wheel, which carries the built interface (F45). No release is published yet, so today every install is from source and needs Node once |
| NFR-04 | Python 3.12–3.14 | MUST | ✅ |
| NFR-05 | Generated files must be valid, ordinary Kathará labs | MUST | ✅ verified against `LabParser` |
| NFR-06 | Generated files use LF endings on every host | MUST | ✅ |
| NFR-07 | Device names must be portable across host filesystems | MUST | ✅ |
| NFR-08 | Bind loopback only; token on every request; reject cross-origin | MUST | ✅ |
| NFR-09 | Blocking Docker work must not freeze the interface | MUST | ✅ sync endpoints, threadpool |
| NFR-10 | Reconcile against Docker rather than trusting the last action | MUST | ✅ |
| NFR-11 | Background work must not burden the host running the simulation | SHOULD | ✅ idle with a lab running: 0.22% of one core, no requests (2026-10-29) |
| NFR-12 | Domain logic testable without Docker, filesystem or network | MUST | ✅ |
| NFR-13 | Seam allowing collaboration to be added without a rewrite | SHOULD | ✅ operation log |
| NFR-14 | Seam allowing an AI provider to be added without a rewrite | WON'T | ✖ D11 |

*NFR-10 was carried as "on request, not polled" while a status check cost ten seconds. Once
it cost fifty milliseconds, the editor re-checked the running lab whenever the topology
changed. D9 (2026-09-26) then made the design read-only while deployed, so edits can no
longer cause drift, and the check is back to being on request ("Check for changes"), plus
on every lab action and on page load. Every answer is still a fresh query to Docker, never
a memory of the last action. There is no timer: an editor nobody is touching makes no
requests at all, which is also what NFR-11 asks for.*

*NFR-11 comes from the original specification, which asked that the application not noticeably burden the host.
Measured: a status check fell from 10.1 s to 0.05 s (F16), and step 10.1 of the Windows
procedure passed by eye. On 2026-10-29 it was measured by script on the Windows machine: a
four-device lab deployed, the page open and nobody touching it, the server used 0.67 s of
CPU in 301 s, 0.22% of one core, and received no request at all.*

---

## 3. Accessibility — Capability 6

Graded against **EN 301 549**, the instrument Polish law binds public bodies to, which maps
to WCAG 2.1 AA. **Screen readers are out of scope** (D10 in `PLAN.md`, 2026-10-25), so the
grading is partial: what is graded is vision, colour, contrast, zoom and keyboard use.
Hearing needs nothing, because the application makes no sound.

| ID | Requirement | Pri | Status |
|---|---|---|---|
| ACC-01 | Every function operable by keyboard alone | MUST | ✅ |
| ACC-03 | No status or diagnostic conveyed by colour alone | MUST | ✅ glyph + word + shape |
| ACC-04 | Contrast meets WCAG 1.4.3 and 1.4.11 | MUST | ✅ palette asserted in tests |
| ACC-05 | Usable at 200% zoom without loss of function | MUST | ✅ confirmed in a browser 2026-09-19 |
| ACC-06 | Honour reduced-motion and increased-contrast preferences | SHOULD | ✅ |
| ACC-07 | Automated audit in CI | MUST | ✅ eighteen axe audits (counted 2026-10-30) |
| ACC-09 | Conformance table as a thesis deliverable, stating partial conformance (D10) | MUST | ✅ `docs/CONFORMANCE.md`, 2026-10-27: of 50 criteria, 33 supported (1.4.12 measured 2026-10-29; 1.3.5 applying with the exam lock, D13), none failing, 11 not applicable, 6 not evaluated (D10) |

*ACC-04 note: axe cannot evaluate contrast under jsdom, so `tests/test_contrast.py` asserts
the palette instead. That proves the tokens, not the rendering — ACC-05 must be done in a
real browser.*
*ACC-02 (the graph conveyed non-visually) and ACC-08 (a manual VoiceOver and NVDA pass) were
removed on 2026-10-25 and are listed in §5. The numbers are not reused.*

---

## 4. Interaction and presentation

| ID | Requirement | Pri | Status |
|---|---|---|---|
| UX-01 | A selected device is visibly marked on the canvas | MUST | ✅ |
| UX-02 | Selecting in the list highlights on the graph, and vice versa | MUST | ✅ |
| UX-03 | Move several selected devices together | COULD | ✅ F47, one undo for the whole drag |
| UX-04 | Deleting a device cleans up the links and domains it leaves behind | SHOULD | ✅ |
| UX-05 | Undo and redo | MUST | ✅ |
| UX-06 | One user intent costs one undo | MUST | ✅ |
| UX-07 | A destructive action states what it will do before doing it | MUST | ✅ |
| UX-08 | Devices drawn as recognisable network icons, not plain shapes | SHOULD | ✅ F46 |
| UX-09 | Align and distribute a selection | COULD | ✅ |
| UX-10 | Select every device with the platform shortcut | SHOULD | ✅ |
| UX-11 | Rename the scenario in place, and refuse it while the lab is deployed | MUST | ✅ |
| UX-12 | The two working areas distinguishable without relying on colour | SHOULD | ✅ |
| UX-13 | The selected device's controls gathered in a block of their own | SHOULD | ✅ |
| UX-14 | Side panels resizable, by pointer and by keyboard alike | SHOULD | ✅ |
| UX-15 | The minimap must not cover the diagram it overviews | SHOULD | ✅ |
| UX-16 | The design is read-only while its lab is deployed; stopping asks whether to keep changes made inside the containers | SHOULD | ✅ |
| UX-17 | Stop every running lab in one action, after stating what will stop | SHOULD | ✅ |
| UX-18 | Side-panel sections collapse with one press and can be rearranged, by dragging or by keyboard; the arrangement is remembered between launches | SHOULD | ✅ |
| UX-19 | What each control does, explained on request (ⓘ in the top bar) and hidden by default; statuses and reasons always shown | SHOULD | ✅ |
| UX-20 | A side panel can be hidden completely, giving the canvas its room, and shown again with one press; remembered between launches | SHOULD | ✅ |
| UX-21 | While the lab runs, a zone does not stand in the way: a drag that starts on it pans the canvas | SHOULD | ✅ |

*UX-01/UX-02 were fixed by giving devices a custom node with real selection styling;
`.react-flow__node.selected` previously had none, so selection was invisible on the canvas.*
*UX-16 is the user's decision of 2026-09-26 (D9 in `PLAN.md`), replacing a two-way drift
warning that was re-checked after every edit. Since 2026-10-25 (test 4B.2, F37) Verify
links asks the same question when the containers' addresses differ from the design it
pings: capture first, or verify the design as it is.*
*UX-17 was requested on 2026-09-27 during the first Windows test run: labs outlive the
application (D9 addendum), and a machine without the Kathará CLI had no way to clear them.
Since 2026-10-25 (test 3E.3, F36) the button is available even when no lab is detected:
after a Docker restart Kathará can be left inconsistent with no container to show for it,
and its own advice is then `kathara wipe`.*
*UX-18 is the tester's note 3 (`bugs/new-requirements-test-procedure.txt`), built on 2026-10-29 (F43). The arrangement is kept in
`.kgui-preferences.json` in the workspace, because browser storage does not survive the new
port each launch takes. Collapsing and moving stay available while the design is locked.*
*UX-19 is the tester's note 4 (`bugs/new-requirements-test-procedure.txt`), built on 2026-10-29 (F44). Off on every launch, by the
user's choice. Export and Import keep their first-press explanation (F41), which is how they
work rather than an explanation alongside them.*
*UX-20 is the tester's note 6 and UX-21 is note 7 (`bugs/new-requirements-test-procedure.txt`), both built on 2026-10-30 (F57,
F58).*
*NFR-02 was marked done long before its install path was ever run. On 2026-10-29 the user
ran `uv tool install .` and got a 404 at every page: the build backend leaves out what git
ignores, and the built interface is gitignored. CI's install job passed throughout,
because `--check` did not look for the interface. F45 has the cause and the fix.*
*UX-08: built on 2026-10-29 (F46) from the four Cisco-style pictures in `icons/`, chosen by
the user. They are CMYK JPEGs on white, so `scripts/icons_to_png.py` converts them to
transparent PNGs. Cisco's usage terms still have to be checked before the thesis is
published (`PLAN.md` §8).*

---

## 5. Explicitly out of scope

Recorded so the boundary is defensible rather than accidental.

| Excluded | Reason |
|---|---|
| Real-time collaboration (Capability 7) | Supervisor judged the original scope too large; deferred to a master's thesis. Architectural seam retained (NFR-13). |
| AI assistant, intent-based generation | Same. Judged an addition, and an outline for a master's thesis. |
| Training or fine-tuning a language model | Never in scope. |
| Cloud/SaaS execution | The runtime is the user's local Docker daemon by design. |
| Mobile interface | Topology editing is a desktop task. |
| **Remote/multi-user server access** | Not implemented before December: the server executes commands inside containers, so exposing it needs authentication and TLS. But the architecture *enables* it, which is a real property worth documenting — see the note below. |
| Teaching or automating routing configuration | The tool removes Kathará's friction; it does not do the student's routing thinking. Stated principle in `DESIGN.md` §2. |
| Screen-reader support (ACC-02, ACC-08) | The user's decision of 2026-10-25, D10 in `PLAN.md`. The ARIA tree, live region and accessible names stay in the code, enforced by axe-core and serving keyboard users, but they are not claimed or tested with a screen reader. Nothing is needed for hearing: the application makes no sound. |
| Standalone signed binaries | Superseded — Docker is already a prerequisite, so Python is not an additional barrier. See `DESIGN.md` §4. |
| Variants of a scenario (FR-15) and duplicating a group of devices (test 2B.2) | The user's decision of 2026-10-29, D11 in `PLAN.md`. Save as makes a variant already. |
| A terminal inside the application (FR-32) | D11. **Copy command**, in the Laboratory panel, copies the `docker exec` command, which opens a real terminal. |
| Example scenarios shipped with the application (FR-33) | D11. |
| A PDF viewer beside the topology (FR-34) | D11. The manual opens in the system's own viewer. |
| An AI provider seam (NFR-14) | D11, with the AI assistant itself already out of scope above. Autosave stays out too. |

### Deliberately enabled, deliberately not built

The client–server split means the backend can run somewhere other than the machine holding
the browser — on a university server, say, with students connecting over the network. A
desktop monolith cannot do this at all: the application and its interface are the same
process on the same machine.

That is a genuine advantage of the chosen architecture and belongs in the thesis as one of
the reasons for choosing it, and as a concrete avenue for future development. It should be
written as an *affordance* rather than a delivered feature: the design permits it, and this
implementation binds loopback because a server that executes commands inside containers
needs authentication and transport security before it is exposed. Stating both is stronger
than stating either alone — it shows the consequence of the architectural choice was
understood, including its security implications.

---

## 6. Where things stand

| Group | ✅ | 🔨 | ⬜ | ✖ |
|---|---|---|---|---|
| Functional (51) | 47 | 0 | 0 | 4 |
| Non-functional (14) | 13 | 0 | 0 | 1 |
| Accessibility (7) | 7 | 0 | 0 | 0 |
| Interaction (21) | 21 | 0 | 0 | 0 |
| **Total (93)** | **88** | **0** | **0** | **5** |

*Recounted from the tables on 2026-10-29, after FR-10, FR-19, FR-28, UX-03 and NFR-11 were
closed, FR-46 and FR-47 added, and five items dropped by D11; recounted on 2026-10-30
after FR-48 was added and built (F52), and again after FR-49 (F53), FR-50 (F55), FR-51 (F56), UX-20 (F57) and UX-21 (F58). Nothing is left
unstarted.*

### Outstanding MUST items: none

None. The last two closed on 2026-10-27:

- **NFR-01 — a real Windows run.** The stack passes on the machine (2026-09-26), and the
  run by hand in a browser, `docs/TEST-PROCEDURE-WINDOWS.md`, passed 117 of its 121 steps,
  the four keyboard steps 6K among them; the other four are *not built*. The tester
  accepted it as the Windows run. It raised 23 defects, all fixed and retested; they are
  listed in `PLAN.md` §8, item 0b. (The procedure had 128 steps until D10 removed the seven
  NVDA ones.) Steps added for later features brought it to 142; the last of them were run
  by 2026-11-05, so 140 have passed and 2 describe features that were dropped (D11).
- **ACC-09 — the conformance table**, `docs/CONFORMANCE.md`. Written last, by decision, so
  that it describes a settled interface. It states partial conformance with EN 301 549
  clause 9: of the 50 WCAG 2.1 A and AA criteria, 33 are supported, 11 do not apply and 6
  are not evaluated, all by D10 (1.4.12 was a seventh until it was measured on 2026-10-29;
  1.3.5 applies since the exam lock, D13). None fails: the one failure the table found,
  2.1.4 (the C shortcut could not be turned off), was fixed the same day (F42).

Every other item is built or dropped too (§6). The five items of the original plan that
were never done (the browser matrix, a GitHub Release, a first-run wizard, the evaluation,
privileged mode run elevated) are closed as not done by D14 in `PLAN.md`.
ACC-08, the screen-reader pass, was on this list until 2026-10-25, when D10 put screen
readers out of scope.

**Nothing is outstanding.**

*An earlier version of this list claimed everything outstanding needed the Windows VM. That
was wrong: only ACC-08 (since dropped by D10) and NFR-01 did. ACC-05 was a layout defect — two panels fixed in
pixels with `flex-shrink: 0`, so at 200% on a 1280-pixel display they filled the viewport and
pushed the canvas off-screen — and ACC-09 is a document.*

*FR-36 and FR-37 were added after the reported complaint that importing a lab "loses the
configuration": a Kathará lab keeps its addressing in `<device>.startup` and its daemons in
`<device>/etc/frr/daemons`, so reading only `lab.conf` produced a topology the validator
called unaddressed while the addresses were on disk the whole time. FR-37 is the same
problem from the other end — a PC has no routing daemon for `vtysh` to report on, so a
capture has to read its live interfaces into the model.*

*Capability 5 (FR-24/25/26), saving and opening a project (FR-14) and lab.conf
interoperability (FR-11/12) closed together once the scenario file reached the interface.
The end-to-end case in §9 of PLAN.md now passes against real containers: configure a router
by hand, capture, save, reopen, redeploy, and the configuration and the canvas layout are
both still there. ~~What remains is dominated by the Windows machine.~~ The Windows run
closed on 2026-10-27.*
