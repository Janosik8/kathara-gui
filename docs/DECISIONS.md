# Phases and decisions

The plan this project was built to, and the decisions that shaped it. Extracted
from the development record kept with the work; the thesis cites it from the
chapter on development under ill-defined requirements.

> **What is not here.** The record also holds sixty-three findings — things that
> behaved differently from what was expected, with what was measured and what
> changed because of it — a list of reported defects, and the manual test
> procedure. Those stay with the private repository, so references below to
> `bugs/` files, to `docs/TEST-PROCEDURE-WINDOWS.md` and to
> `docs/CONFORMANCE.md` point at material that is not published here. The
> decisions stand on their own.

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
Three steps added since were run by 2026-11-05 and passed, so it stands at 140 of 142.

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
> on 2026-11-01 and the change shown to the supervisor.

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

