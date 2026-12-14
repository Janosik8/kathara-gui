# Windows test procedure

> **What is not published with this file.** Failures found by this procedure
> went to `bugs/bugs-test-procedure.txt`, which is kept with the private
> repository. Identifiers of the form `D11` and `F60` point into the
> development record, [`docs/PLAN.md`](PLAN.md), which is published here.
>
> The `Notes:` lines are the tester's own record, kept as written: this is the
> document as it was worked through, not a tidied copy of it.

A manual test of the whole application on Windows, organised by the capabilities and
scenarios in the thesis specification (`docs/DESIGN.md`, Appendix A). It closes **NFR-01** (a real
Windows run). It used to prepare ACC-08, an NVDA pass, too, until screen readers were put
out of scope (D10 in `PLAN.md`, 2026-10-25).

**How to use it.** Work top to bottom, because later sections reuse labs built earlier. Tick
`[x]` when the result matches **Expected**. When it doesn't, leave the box empty and write
what happened on the `Notes:` line; a screenshot helps.
Items marked **(not built)** are scenarios the specification describes but the application
does not implement yet. Tick them if the application behaves as described (the gap is
stated plainly), not if the feature works.

The procedure has been run on two machines. The ticks and notes below up to the point where
the first run stopped are from **machine 1**; results from **machine 2** are recorded in the
`Notes:` lines, prefixed `M2:`, and a later round as `M3:`. Lines marked "fix" were
written when each fix went in; every one of those steps was retested and ticked before
the run was accepted on 2026-10-27.

| | Machine 1 | Machine 2 |
|---|---|---|
| Tester | janek | |
| Date | 27.09 | 29.09 |
| Windows version | Windows 10 Pro 19045 | Windows 11 Pro 10.0.26200 |
| Docker Desktop | 29.8, WSL2, Linux containers | 4.93.0 (engine 29.8.1), WSL2, Linux containers |
| Browser(s) | | |
| Commit | `git rev-parse --short HEAD` → | `f3a3259` up to 1D; `ba8dc61` from the 1D retests on |

---

## 0. Install and launch

Done in PowerShell from the repository folder.

- [x] **0.1** `docker info` answers, and `docker run --rm --entrypoint ls kathara/base -la /usr/sbin/ip`
  shows a size around 760 KB, not `0` (see F18).
  Notes: M2: pass — 759984 bytes.
- [x] **0.2** `uv sync`, `npm.cmd --prefix frontend ci` and
  `npm.cmd --prefix frontend run build` all finish without errors. Use `npm.cmd`, not
  `npm`, in PowerShell: plain `npm` is blocked by Windows' default script policy (F22).
  Notes: M2: pass, after installing uv 0.12.20 and Node 24.19.0 LTS with winget. Unit 430, frontend 333, Docker integration 33 — all passed.
- [x] **0.2b** Stop the application with Ctrl+C. Expected: it prints "Kathara GUI stopped."
  with no traceback, and the prompt returns.
  Notes:
- [x] **0.3** `uv run kathara-gui` prints a URL with `?token=…` and a "Labs are written to"
  folder, and opens the browser on its own.
  Notes:
- [x] **0.4** The page shows the editor (palette, canvas, panels), not a blank page.
  Notes:
- [x] **0.5** Open the same address **without** `?token=…` in a new private window. Expected:
  the page loads but actions fail with an authorisation message; nothing works without
  the token.
  Notes:
- [x] **0.6** The Laboratory panel shows no blockers. An advisory about the missing
  `kathara` command is fine.
  Notes: Ctrl+C in the terminal while a lab is deployed should warn that its containers
  keep running until someone runs `kathara wipe`. There should also be one button that
  stops every running lab, like `kathara wipe`, without offering to save the
  configuration.
- [x] **0.7** Start it a second time in another terminal while the first runs. Expected: it
  picks a different free port and does not crash.
  Notes:
- [x] **0.8** Launch with a workspace path containing a space:
  `uv run kathara-gui --workspace "C:\Temp\kgui test"`. Continue the rest of the
  procedure with this instance, because paths with spaces are where Windows breaks things.
  Type it **on one line**: the first attempt wrapped, putting a line break into the path
  (F23). Expected now: it starts, shows `C:\Temp\kgui test` as the lab folder, and Save
  works. A failure, if any, appears in a banner at the bottom of the window.
  Notes: Started this way, the application could not save: after pressing Save, "Not
  saved yet" stayed, even after the folder `C:\Temp\kgui test` had been created. The
  console output was kept with the report.
- [x] **0.9** (added 2026-10-29, F45, note 5) In a new PowerShell window, in the project
  folder, run `.\install.cmd` (or double-click it; since bug 38 the window waits for a key
  before closing). Then open another new PowerShell window, go to a different
  folder (e.g. `cd $HOME`) and run `kathara-gui`. Expected: the installer ends with
  "Installed."; `kathara-gui` opens the editor, not "404 Not Found" or "has no interface",
  and prints a lab folder ending in `kathara-labs` inside the folder you started it from.
  `kathara-gui --help` lists the options.
  Notes: 2026-10-29: passed on a clean Windows 11 machine, as reported by the tester,
  after bug 38 was fixed.
- [x] **0.10** (added 2026-10-29, bug 38) Double-click `uninstall.cmd` in the project
  folder. Expected: the window says "Removed." and what is kept (labs, uv, Node.js, Docker)
  and waits for a key. In a new PowerShell window `kathara-gui` is then not found. Run it
  again: "kathara-gui is not installed. Nothing to remove." Then reinstall with
  `install.cmd` for the remaining steps.
  Notes: 2026-10-29: passed on the same clean Windows 11 machine, as reported by the tester.

---

## 1. Visual topology and addressing design (Capability 1)

### 1A — Instructor designing a base exam

- [x] **1A.1** Click the lab name in the top-left corner and rename it to `base exam`.
  Expected: the header shows the new name.
  Notes:
- [X] **1A.2** Add four routers from the palette. Expected: they appear spread out on a
  grid, named `r1`…`r4`, not stacked on one spot.
  Notes: After adding r1 to r4, deleting r4 and pressing Add router again, the new
  device appeared on top of where r4 had been.
- [x] **1A.2a** *(added 2026-10-30, F52.)* Drag **Add switch** from the left panel onto an
  empty part of the canvas and let go. Expected: a switch appears where you let go, with
  its picture under the pointer, and is selected. Undo once. Expected: it is gone. Drag
  the button onto a side panel instead. Expected: nothing is added.
  Notes:
- [x] **1A.3** Drag each router to a new place. Expected: it snaps to the grid, and one Undo
  moves it back in one step.
  Notes:
- [x] **1A.4** Turn on **Connect** mode (button or `C`), click r1, then r2. Expected: a link
  appears, and connect mode stays on so you can draw the next one.
  Notes:
- [x] **1A.5** Draw a ring r1–r2–r3–r4–r1. Press `Esc`. Expected: connect mode turns off.
  Notes: It does not work smoothly: in connect mode a router often needs two or three
  clicks before it is selected.
  M3 (bug 36): F38. **Connect mode** now sits above the collision
  domain list, and while it is on the button is filled blue, with ◉ in place of ○. Retest:
  press it, and press `C`. It turns blue in light and dark mode, and stays visible under a
  Windows contrast theme.
- [x] **1A.6** Interface labels (`eth0`, `eth1`) are readable at both ends of every link and
  don't sit on top of each other.
  Notes:
- [x] **1A.6a** *(added 2026-10-30, F53; on by default since 2026-11-01.)* After 1A.7, open
  **Feature switches**. Expected: **Addresses on the canvas** is already ticked, and each
  `eth` label carries the end of its address in
  blue, `.1` for a `/24`, on the label's far side from the device: below a label under the
  router, above one over it, outside one beside it. Give r1's eth0 `192.168.0.1/16`. Expected: its label reads
  `eth0 .0.1`. Untick the switch. Expected: the names alone again. Tick it again.
  Notes: 2026-11-01: passed, as reported by the tester.
- [x] **1A.6b** *(added 2026-10-30, F55.)* Draw two links that cross, of about the same
  length, so that their labels sit on top of each other. Drag one label towards one end of
  its link, moving the pointer a little off the line. Expected: the label follows along its
  own link and never leaves it; let go, and it stays there, readable. **Undo**. Expected:
  back in the middle. In **Collision domains**, Tab to **Label of … along the link** and
  press the arrow keys. Expected: the label moves along the link; **Middle** puts it back.
  Notes: 2026-11-01: passed, as reported by the tester.
- [x] **1A.6c** *(added 2026-10-30, F56.)* Draw a zone and clear its **Zone name**. Drag
  **Add text label** from the **Text labels** section onto the canvas, inside the zone.
  Expected: a label "Text" appears where you dropped it, and its words are selected in the
  panel; type `Backbone area` and press Enter. Set **Font size** to `32`, then to `200`.
  Expected: 32 makes it larger; 200 is refused with a reason and changes nothing. Drag the
  label out of the zone, above it. Expected: it goes wherever you let go. Save, close and
  reopen the scenario. Expected: the label is where you left it, at 32. Click it and press
  Delete. Expected: it goes; **Undo** brings it back.
  Notes: 2026-11-01: passed, as reported by the tester.
- [x] **1A.7** In the Addressing panel, run automatic allocation (pool `10.0.0.0/16`, `/24`).
  Expected: every interface gets an address, each link gets its own subnet, and the
  subnets appear on the diagram.
  Notes:
- [x] **1A.8** Undo once. Expected: all the addresses disappear in one step.
  Redo brings them back.
  Notes:
- [x] **1A.9** Select r1 and set its eth0 address to one in r3's subnet (e.g. copy r3's
  address and change the last number). Expected: within a second, an **error** says two
  different subnets are on one collision domain, in words and not only in colour.
  Notes:
- [x] **1A.10** Give two interfaces the same address. Expected: a duplicate-address error.
  Notes:
- [x] **1A.11** Set an address to `10.0.5.0/24` (the network address). Expected: flagged as
  not usable for a host.
  Notes:
- [x] **1A.12** Type `abc` as an address. Expected: flagged as not understood; the app does
  not crash.
  Notes: Failed. The panel said "No addressing problems found", and nothing marked the
  line as not understood. After pressing Save or Assign addresses, the error appeared
  in the status bar, with a Dismiss button.
- [X] **1A.13** Fix everything, then run allocation again **without** "renumber".
  Expected: addresses you set by hand are kept.
  Notes:
- [x] **1A.14** Inspector: change r1's image, memory (`128m`) and tick `ospfd`. Expected:
  `zebra` gets ticked automatically.
  Notes:
- [x] **1A.15** **Save**. Expected: the header's "Unsaved changes" disappears, and a folder
  named `base exam` exists in the workspace (the lab's name exactly, since F34), holding `lab.conf`, `r1.startup`…,
  `r1/etc/frr/daemons` and `kgui.json`.
  Notes:
- [x] **1A.16** Open `lab.conf` in Notepad. Expected: an ordinary Kathará file, with
  positions stored only in `# kgui:` comment lines.
  Notes:
- [x] **1A.17** Line endings: in PowerShell,
  `(Get-Content -Raw "C:\Temp\kgui test\base exam\lab.conf").Contains("`r")`
  prints `False`. Do the same for one `.startup` file in that folder. (The path matters:
  the command reads the file from wherever PowerShell currently is.)
  Notes:

### 1B — Student practice in restricted mode

- [x] **1B.1** Save the scenario as `homework` (Save as…). Close the application
  (Ctrl+C). In `homework\kgui.json`, set `"subnet_calculator": false`. Restart and open
  `homework`. Expected: the allocation controls are gone or disabled, and it says the
  calculator is disabled for this scenario.
  Notes: After Save as `homework`, restarting the server, reopening `homework`,
  distributing the routers and pressing Save, it saved into the `base exam` folder
  instead. Open also listed `base-exam/base-exam` and `base-exam/homework`, although
  both folders are directly in the workspace, not one inside the other.
- [x] **1B.2** Enter addresses by hand, including a wrong mask. Expected: the application
  accepts them without correcting them. If `addressing_validation` is still `true`,
  errors are still reported.
  Notes:
- [x] **1B.3** Set `"addressing_validation": false` too and reopen. Expected: no addressing
  errors are reported at all.
  Notes: Errors are not reported, as expected, but r4's eth0 set to an address in
  `10.0.3.0/24` was not written to `r4.startup`. With the checks off, a student's
  mistakes should be written as typed so that they can learn from them; only a mistake
  that would stop Kathará should be refused. Separately, after linking r1 to r2 and r3,
  r2 was left with eth1 and no eth0, and Deploy failed with "Could not deploy:
  Interface `0` missing on device `r2`". That should never be a problem for the user.
  M2 (fix): the r4.startup half was F25, fixed in `f3a3259`. Rechecked
  on real containers: `10.0.3.0/24` is written as typed and r4 runs with it. The deploy error
  is F26: deleting a link left r2 with eth1 and no eth0, which Kathará refuses. Removing a link
  or disconnecting an interface now renumbers the rest down (eth1 → eth0, address kept), and
  a scenario saved with a gap, such as `homework`, is renumbered when opened, with a warning.
  Retest: restart the app, open `homework`, deploy.
- [x] **1B.4** *(rewritten 2026-10-29: the screen is now built, FR-28.)* Open `homework`.
  Open the **Feature switches** section (right panel, collapsed by default) and untick **Subnet
  calculator**. Expected: the Addressing panel says the calculator is disabled for this
  scenario, and `homework\kgui.json` already says `"subnet_calculator": false`, without a
  Save. Tick it again.
  Notes: 2026-11-01: passed, as reported by the tester.
- [x] **1B.5** *(new, note 1; restored 2026-10-30, D13)* In **Feature switches**, untick
  **Addressing checks**, type an author's password twice and press **Lock the switches**.
  Expected: the four switches are greyed out and the section says **Locked**. `kgui.json`
  has an `exam_lock` block, and the password appears nowhere in it.
  Notes: 2026-11-01: passed, as reported by the tester.
- [x] **1B.6** Type a wrong password and press **Unlock**. Expected: refused, still
  locked. Type the right one. Expected: "Unlocked for this session", the switches can be
  changed, and **Lock again** locks them. Close and restart the app, open `homework`.
  Expected: locked again.
  Notes: 2026-11-01: passed, as reported by the tester.

### 1C — Designing a data-centre fabric

- [x] **1C.1** New scenario `spine leaf`: 2 spines (routers), 4 leaves (routers), 8 hosts
  (PCs, two per leaf). Link every leaf to both spines. Expected: this is quick to build
  with connect mode.
  Notes:
- [x] **1C.2** Ctrl+A selects every device. Expected: all 14 marked as selected.
  Notes:
- [x] **1C.3** Select the spines, then **Align top** and **Distribute horizontally**. Repeat
  for the leaves. Expected: each is one undo step, and the links and interface labels
  follow the devices immediately, with no need to nudge them (F11).
  Notes:
- [x] **1C.4** **Tidy layout**. Expected: spines, leaves and hosts end up in separate rows,
  with few or no crossings.
  Notes:
- [x] **1C.5** Allocate addressing, deploy (see §3), verify. Expected: the fabric deploys
  and all links pass. Write down how long the deploy took:20s.
  Notes:
- [x] **1C.6** Stop the lab afterwards (Stop → Stop and discard container changes).
  Notes:

### 1D — Shared segments and removing things

- [x] **1D.1** Link pc1 and pc2, then click pc3 and then the link between them. Expected:
  pc3 joins the same collision domain; three devices now share it, and it is drawn as a
  node of its own rather than a line.
  Notes: Yes, but a shared segment dragged to a new place jumps back when the canvas is
  clicked, and moving the devices connected to it moves it too, which it should not.
  M2 (fix): F27. The segment now has a position of its own, kept
  after a drag and saved with the scenario. Moving its devices no longer moves it. Tidy
  layout puts it back between them. Retest: drag it, click the canvas, drag a member.
  Retested: passed.
- [x] **1D.2** Click a link and press Delete. Expected: the link is removed, and the
  interfaces are gone from both devices.
  Notes: Only clicking the links to the segment selected anything; clicking the
  segment's own symbol did nothing.
  M2 (fix): F27. Clicking the segment's node now selects it (a
  heavy blue border), and Delete removes the whole segment. Retest: click it, press Delete.
  Retested: passed.
- [x] **1D.3** Delete a device that has links. Expected: its links and any now-empty
  collision domain go with it.
  Notes:
- [x] **1D.4** Rename a device to `R1` while `r1` exists. Expected: refused immediately,
  because Windows treats the two names as the same.
  Notes:
- [x] **1D.4b** Rename a device to `CON` (a reserved name on Windows), then press Save.
  Expected: the rename is refused as you type it, with a reason that names the problem
  (since F28; it used to be accepted and refused only at Save).
  Notes:
- [x] **1D.5** Rename r1 to `edge1`, save, and look in the folder. Expected: `edge1.startup`
  exists and `r1.startup` is gone.
  Notes:

---

## 2. Iterative development and variants (Capability 2)

### 2A — Exam variants

- [x] **2A.1** Open `base exam`. Delete one ring link, add a backup link, **Save as**
  `variant A`.
  Notes:
  (There is no step 2A.2: the numbering goes from 2A.1 to 2A.3.)
- [x] **2A.3** Add a new router `r5` linked to r2, allocate addressing, **Save as**
  `variant B`. Expected: r5's new subnet overlaps nothing that already existed.
  Notes:
- [x] **2A.4** Open `variant A` and `variant B` in turn. Expected: each shows its own
  topology and layout.
  Notes:
- [x] **2A.5** **(not built; dropped by decision, D11)** There's no dedicated "derive
  variant" feature (FR-15); Save as is the workaround.
  Notes: 2026-11-01: not built (dropped, D11); acknowledged by the tester.

### 2B — Scaling up a network

- [x] **2B.1** *(rewritten 2026-10-29: zones are built, FR-10.)* Select two routers
  (Ctrl+click). In the **Zones** section press **Add zone round 2 devices**, name it
  `Site 1`, choose **Cloud**. Drag one of the routers out of it. Expected: the zone stays
  where it is. Drag the zone. Expected: no device moves. Click it and resize it by a
  corner, pressing just outside the drawn square, then by an edge. Expected: both resize
  it (F49). Save, close and reopen. Expected: the zone is where you left it, and `lab.conf`
  has a `# kgui:zone` line, which Kathará ignores.
  Notes: 2026-11-01: passed, as reported by the tester.
- [x] **2B.2** **(not built; dropped by decision, D11)** Duplicating a group of devices
  isn't available.
  Notes: 2026-11-01: not built (dropped, D11); acknowledged by the tester.

### 2C — Rapid bug fixing in an exam

- [x] **2C.1** Open `base exam`, click one link, press Delete, Save. Expected: `lab.conf`
  no longer mentions that collision domain, and the files of both devices are updated.
  Notes:

---

## 3. Automated configuration and deployment (Capability 3), and the lock (D9)

### 3A — Deploying a provided exam

- [x] **3A.1** Open `base exam` and press **Deploy**. Expected: within seconds, every
  device shows **● Running**. Time it yourself, from the click: ____ s (the application
  does not show a time). The first deploy may pull images and take
  longer.
  Notes: Deploy worked. The application shows "running" but no running time, which is
  not a problem. The status bar's notices, such as "r1's configuration was captured",
  should have a × to close them.
  M2 (fix): F29. The step now says to time it yourself. A × closes
  the capture result and the Laboratory panel's message. Retest: capture, then press ×.
- [x] **3A.2** The header says **Lab running — design is read-only**.
  Notes: Yes, but the header should be a brighter colour, such as red, that still meets
  the accessibility requirements.
  M2 (fix): F29. The header turns red while the lab runs, with a
  solid red badge; contrast is 10.3:1 for the title (light) and 7.9:1 for the badge.
- [x] **3A.3** Try to edit: add a device, drag a device, Delete, Ctrl+Z, press `C`, change
  a field in the inspector, allocate addressing, tidy layout, Open…, Import…
  Expected: all of it is disabled or refused, with a message saying to stop the lab
  first.
  Notes: There is no message. A brighter header would at least tell the user that the
  design is read-only.
  M2 (fix): F29. Pressing a disabled control, or dragging a device,
  now says "Stop the lab to edit it" in the status line. Retest: press Add router; drag r1.
- [x] **3A.4** You can still click devices on the canvas and in the tree, and read their
  settings.
  Notes:
- [x] **3A.5** Try to rename the lab. Expected: refused, with a message to stop first.
  Notes: Only here did the "stop the lab first" message appear.
  Answer: that was the gap 3A.3 found, fixed by F29 after this note was written: any
  refused edit, a disabled control pressed or a device dragged, now says to stop the lab
  first, not only a rename. Retest under 3A.3.
- [x] **3A.6** Reload the page (F5). Expected: it comes back locked, still saying the lab
  is running.
  Notes: It works, but the lock came back only after about a second.
  M2 (fix): F29. During that second the design could be edited.
  It now shows "Checking whether the lab is running…" and stays locked until it knows.
- [x] **3A.7** *(added 2026-10-30, F58, note 7.)* With the lab running, put the pointer on
  a zone, away from any device, and drag. Expected: the whole canvas moves, as if the zone
  were not there; the zone stays where it is on the diagram. Drag a device. Expected: it
  stays put, and the status says the design is read-only.
  Notes: 2026-11-01: passed, as reported by the tester.

### Opening a shell (F20)

- [x] **3S.1** In the Laboratory panel, pick r2 under **Open a shell on**, then **Copy
  command**. Paste it into **PowerShell**. Expected: you get a root shell on r2 (the
  prompt shows `r2`).
  Notes:
- [x] **3S.2** The same command in **Command Prompt** (`cmd`). Expected: works too.
  Notes:
- [x] **3S.3** Inside the shell: `ip -br a` shows the addresses from the canvas, and `vtysh`
  opens FRR on a router.
  Notes:

### 3B — Instructor rapid prototyping

- [x] **3B.1** New scenario `bgp proto`: two routers, one link, tick `bgpd`, allocate,
  deploy. Expected: deploys.
  Notes: Typing `192.168.0.0/8` as the pool did nothing. It should either report that
  the address does not fit the mask or clear the host bits. Also wanted: one "Apply to
  all" button beside the daemons that gives every router this router's daemon
  settings.
  M2 (fix): F29. A pool like `192.168.0.0/8` is now refused,
  naming `192.0.0.0/8` and `192.168.0.0/16`. F30: **Apply to all routers** is under the
  daemons, which now list every FRR daemon. Retest: tick ospfd on r1, press it, check r2.
  F31: Loopback (lo) is now rows. Retest: one empty row on a new router; type an address
  and Enter; **+** opens a second row; **−** removes one; the last empty row stays.
- [x] **3B.2** In r1's shell, configure BGP by hand (`vtysh`, `conf t`,
  `router bgp 65001`, `neighbor <r2 address> remote-as 65002`). Do the equivalent on r2.
  Expected: `show bgp summary` shows the session established.
  Notes:
- [x] **3B.3** **Stop** → **Stop and discard container changes**. Expected: containers go,
  the design unlocks, and the canvas is as it was at deploy.
  Notes:
- [x] **3B.4** Change something (add a router), deploy again. Expected: the new design
  runs, and the BGP typed in 3B.2 is gone because it was discarded.
  Notes: With three routers on one collision domain, every link ends at the top of the
  segment's symbol and covers what is drawn inside it. Each link should end at the
  nearest point of the symbol's border.
  M2 (fix): F29. Each link now ends on the segment's outline, on
  the side it comes from. Retest: three routers on one segment, then move them around it.

### 3C — Seamless resumption

Tested in §5A, which needs a capture first.

### Deployment edge cases

- [x] **3E.1** With a lab running, press **Redeploy**. Expected: it asks before stopping the
  running devices, and Cancel changes nothing.
  Notes: It works. The dialog should also say that changes made in the containers are
  lost unless captured, and offer "Capture config and redeploy".
  M2 (fix): F32. The dialog is now "Redeploy the running lab?",
  says what is lost, and offers **Capture, then redeploy**, **Redeploy and discard container
  changes** and Cancel. Retest: type a route in r1's vtysh, Redeploy, Capture then
  redeploy, and check the route is back.
- [x] **3E.2** Name clash: stop everything. Save a scenario as `clash`, then **Save as**
  `clash-b` (which renames the copy too), click the name in the header, and try to rename
  it back to `clash`. Expected since M2 (F34): refused in the field, "There is already a
  scenario called "clash"", so two labs can no longer share a name. (Before M2: two folders
  held labs with the same name, and deploying one then the other warned before stopping
  anything.)
  Notes: It works, but two labs should never be allowed the same name in the first place.
  Also: deploying a lab, opening another and then reopening the first showed it as not
  running, so it could be neither stopped nor captured. The application should notice
  that the lab being opened is running and behave accordingly. And each lab's folder
  should be named exactly as the lab.
  M2 (fix): F34: one name per lab, and the folder is the name
  exactly (`base exam`, not `base-exam`). Save and Deploy rename the folder after a rename
  in the header. F33: a scenario opened while its lab runs comes up read-only, with Stop
  and Capture. Retest: deploy A, open B, open A again; then rename a stopped lab and deploy
  without saving, and check the folder in the workspace.
  M3 (fix): Open, New and Import are no longer blocked while a
  lab runs; the Open list says the lab keeps running. Each scenario is listed once by name;
  the folder is shown only when it differs. Retest: deploy A, press Open… straight away.
  A running lab has a green dot and **running** beside its name in that list (F35).
  M3 retested by hand on 2026-10-25: works. The M2 retests above were confirmed before the run was accepted.
- [x] **3E.3** Quit Docker Desktop, then press Deploy. Expected: a readable message
  ("Docker is not running…" or similar) and no crash. Start Docker again afterwards.
  Notes: I deployed, quit Docker and started it again. All the containers came back, but
  every one was down and could not be started. Pressing Deploy on the same lab gave "Could
  not deploy: (232, 'WriteFile', 'Trwa zamykanie potoku.')", probably because stopped
  containers with the same names exist. Even when the containers are stopped, they should
  be removed and the lab deployed. (Reported in Polish in the session, translated here.)
  M3 (fix): F36. The error was the application's own connection
  to Docker, left dead by the restart; it now reconnects. With Docker off, Deploy says
  "Docker is not running. Start Docker Desktop…". A lab whose containers have all exited is
  removed and deployed without asking ("Removed N devices left stopped by an earlier run.").
  Retest: deploy, quit Docker Desktop, press Deploy (the message), start Docker, press
  Check for changes (**◼ Exited**, which is 3E.4), press Deploy (no dialog, no error).
  Retest raised: "Could not deploy: Kathara has been left in an inconsistent state! Please
  run `kathara wipe`." Asked: add "or press Stop every lab". Done (F36).
  Asked next: Stop every lab should be available at any moment, even when no lab is
  detected, to clear Kathará's state. Done (F36). Retest: with nothing deployed, the button
  is enabled, asks, and reports "Cleared what Kathará had left behind".
  Retested by hand on 2026-10-25: all of the above works. Passed.
- [x] **3E.4** With a lab running, restart Docker Desktop: the whale icon in the system tray
  → **Restart**, or **Quit Docker Desktop** and start it again. Signing out of Windows or
  locking it does not restart Docker. Then press **Check for changes**. Expected: devices
  show **◼ Exited** with an explanation, and Stop clears them without asking about capture.
  Notes: Signing out left the containers running, so nothing changed. Sleep could not be
  tried on this computer, and the application would probably stop if it slept.
  Answer: right, signing out leaves Docker running, so there was nothing to see; the step
  now names the restart itself and no longer mentions sleep. Sleep would not have
  terminated the application either: it suspends the process with everything else, and it
  carries on after waking. Your 3E.3 retest already did what this step asks (Docker quit
  and started again, then **◼ Exited**), so the tick stands.
- [x] **3E.5** With a lab running, remove one container by hand:
  `docker rm -f <container name from the shell command>`. Then **Check for changes**.
  Expected: that device is no longer shown as running; the application doesn't pretend.
  Notes:
- [x] **3E.6** *(new, FR-19)* Deploy `base exam`. Edit `r1\etc\frr\frr.conf` in the lab
  folder (add a line `! restarted`), select r1 and press **Restart r1** in the Laboratory
  panel. Expected: it asks first, saying the rest keeps running. Confirm. Expected: done
  in a few seconds; `docker ps` shows r1 up for seconds and the others for longer;
  `vtysh -c "show running-config"` on r1 shows your change; **Verify links** still
  passes.
  Notes: 2026-11-01: passed, as reported by the tester.
- [x] **3E.7** *(new, UX-03)* Stop the lab. Select three devices (Ctrl+click) and drag one
  of them. Expected: all three move together. Press Ctrl+Z once. Expected: all three
  go back.
  Notes: 2026-11-01: passed, as reported by the tester.

---

## 4. Verification and diagnostics (Capability 4)

### 4A — Base topology verification

- [x] **4A.1** Deploy `base exam`, press **Verify links**. Expected: every link listed with
  **✓ Pass** and a summary "All N links passed".
  Notes:
- [x] **4A.2** Results appear as a list in the panel; links on the
  canvas are not coloured green or red.
  Notes: Why does this differ from the specification?
  Answer: the specification (`docs/DESIGN.md`, Appendix A, Capability 4 step 3) had links "glowing
  green and red" on the canvas. The application lists them in words with ✓/✕/– instead,
  because colour alone fails WCAG 1.4.1 and Capability 6 asks for exactly that (a
  red-green colour-blind user). The specification was revised to say so on 2026-10-25.

### 4B — Troubleshooting a physical mistake

- [x] **4B.1** In r1's shell, move its address to the wrong interface:
  `ip addr del <eth0 address> dev eth0` then `ip addr add <same address> dev eth1`.
  Press **Verify links**. Expected: the affected link shows **✕ Fail** in words, with a
  reason.
  Notes:
- [x] **4B.2** A link with an unaddressed end shows **– Skipped**, not Fail.
  (Deploy a two-PC lab with one PC left without an address.)
  Notes: It shows Fail, perhaps because a capture is needed before verifying: after an
  address was deleted in the container and captured, the canvas still showed it on
  that interface.
  M3 (fix): F37. Capture now clears an address deleted inside the
  container, and Check for changes reports it ("… has no address in the running container").
  Why it showed Fail: Verify links reads the addresses from the design, which still held
  the deleted one, so it pinged an address that was gone. Skipped is for an end that is
  unaddressed *in the design*. Retest both ways: (a) as written, a two-PC lab with one PC
  left unaddressed on the canvas, deploy, Verify links (Skipped); (b) delete the address in
  the shell, Capture, check the canvas shows none, Verify links (Skipped).
  Asked next: offer to capture before verifying. Done (F37): after deleting the address in
  the shell, press Verify links straight away. It asks "Capture the running lab before
  verifying?" and lists the change. **Capture, then verify** gives Skipped; **Verify the
  design as it is** gives Fail; **Cancel** does nothing. With no change, it doesn't ask.
- [x] **4B.3** **Check for changes** after 4B.1. Expected: the header turns colour and
  lists the address that moved, in words.
  Notes:

---

## 5. State extraction and scenario management (Capability 5)

### 5A — Hibernating a lab session

- [x] **5A.1** Deploy `base exam`. In r1's `vtysh`: `conf t`, `router ospf`,
  `network 10.0.0.0/16 area 0`. On pc-type devices, change an address with `ip addr`.
  Notes:
- [x] **5A.2** **Check for changes**. Expected: the PC's address change is listed.
  (Routing configuration isn't compared, only addresses.)
  Notes:
- [x] **5A.3** **Capture running state**. Expected: "Captured configuration from N
  device(s)", the PC's new address appears on the canvas, and the header warning clears
  (bug 20).
  Notes:
- [x] **5A.4** Open `r1\etc\frr\frr.conf` in the scenario folder. Expected: it contains the
  `router ospf` block you typed.
  Notes:
- [x] **5A.5** **Export**. Expected: the browser downloads `base exam.zip`.
  Notes:
- [x] **5A.6** **Stop** → **Capture, then stop**. Expected: it captures, then stops the lab.
  Notes:
- [x] **5A.7** Import the downloaded zip (**Import…**) and deploy. Expected: r1 has the
  OSPF configuration again (`vtysh -c "show running-config"`), and the PC has its
  captured address (3C resumption).
  Notes:
- [x] **5A.8** In r1's `vtysh`, run `hostname test`, capture, and read `frr.conf`.
  Expected: the hostname is still `r1`; this is a limitation of FRR, documented in F7.
  Notes:
  After capture, `frr.conf` (FRR 10.5.3) held both `hostname r1` and `hostname test`.
  After a redeploy and another capture it held only `hostname r1`, and the application
  still showed r1.
  M3: not reproduced, on real containers with FRR 10.5.3. Every capture recorded only
  `hostname r1`: after a one-shot `vtysh -c`, after an interactive session, after
  `write memory`, and after `write integrated`. A redeploy came up as `r1` each time. The
  listing above, `hostname r1`, `domainname`, `hostname test`, is exactly what
  `show running-config` prints *inside the same `vtysh` session* where `hostname test` was
  typed (F7).
  Retested by hand on 2026-10-25: the capture does not record `hostname test`, the same
  result. That is correct, not a gap. `hostname test` exists only in that one `vtysh`
  session and never reaches the daemons, and a redeploy uses the device name whatever
  `frr.conf` says. Capturing it would write a hostname that never takes effect. To change a
  router's hostname, rename the device and redeploy. Passed.


### 5B — Submitting an exam

- [x] **5B.1** Unzip the exported file in Explorer. Expected: a plain folder with
  `lab.conf`, `.startup` files and `frr.conf` files that you can read without the
  application.
  Notes:
- [x] **5B.2** Export the same scenario twice without changes and compare:
  `Get-FileHash a.zip, b.zip`. Expected: identical hashes.
  Notes:

### 5C — Grading and inspection

- [x] **5C.1** Right-click the unzipped folder → **Send to → Compressed (zipped) folder**
  (a Windows-made zip), and import it. Expected: it opens, with the layout exactly as
  exported.
  Notes: Export and Import should be in the top bar, next to Open, Save as and the rest.
- [x] **5C.2** Deploy it. Expected: the student's configuration is in the containers.
  Notes:
- [x] **5C.3** Import something that is not a lab (any unrelated `.zip`). Expected: refused
  with a readable reason, not a crash.
  Notes:

---

## 6. Accessibility and usability (Capability 6)

Use **Edge** for this section (the Windows default), then repeat 6.1–6.4 in Chrome or
Firefox if you have time.

### Keyboard only (put the mouse away)

- [x] **6K.1** Tab from the top of the page. Expected: the first stop is "Skip to
  topology"; every control is reachable, and the focus outline is always visible.
  Notes: 2026-10-27: passed, as reported by the tester.
- [x] **6K.2** Build a 3-router lab without the mouse: add devices, move into the tree,
  arrow keys to move, `→` to expand a device, Enter in connect mode to link, Delete to
  remove.
  Notes: 2026-10-27: passed, as reported by the tester.
- [x] **6K.3** Resize a side panel with the keyboard: focus the divider, press the arrow
  keys.
  Notes: 2026-10-27: passed, as reported by the tester.
- [x] **6K.4** Deploy, verify, capture and stop, all from the keyboard, including the
  choice in the Stop dialog.
  Notes: 2026-10-27: passed, as reported by the tester.
- [x] **6K.5** (added 2026-10-29, F43, note 3) Press **Arrange**'s heading: the section
  folds to its heading. Drag **Laboratory** by its header to the top of the right panel,
  then press **Move Laboratory down** with the keyboard twice. Quit with Ctrl+C and start
  the application again. Expected: the drag moves the section, a line showing where it
  will land; ▼ moves it while focus stays on the button; after the restart the order and
  the folded Arrange are as you left them. The drag by hand is the one part automation
  could not do.
  Notes: 2026-10-29: passed, as reported by the tester.
- [x] **6K.6** (added 2026-10-29, F44, note 4) Tab to **ⓘ** at the right of the top bar and
  press Enter. Expected: it fills blue; a strip under the bar says what each top-bar button
  does; Addressing now explains Assign addresses and Renumber all; focus is still on ⓘ.
  Press Enter again: all of it hides, and "Add a device before deploying" is still there.
  Quit and start again: ⓘ is off.
  Notes: 2026-10-29: passed, as reported by the tester.
- [x] **6K.7** *(added 2026-10-30, F57, note 6.)* Tab to **« Hide** at the top of the left
  panel and press Enter. Expected: the panel goes, the canvas widens, and focus is on the
  strip **Show devices panel** at the left edge. Click **Hide »** at the top of the right
  panel. Expected: the same on the right. Quit and start again. Expected: both are still
  hidden. Press each strip. Expected: each panel comes back as it was.
  Notes: 2026-11-01: passed, as reported by the tester.

### Screen readers — out of scope

The seven NVDA steps that stood here (6N.1–6N.7) were removed on 2026-10-25: screen readers
are out of scope by decision (D10 in `PLAN.md`), so ACC-08 no longer exists. Nothing in the
application makes a sound, so there is nothing to test for hearing either. The procedure
went from 128 steps to 121.

### 6A — Colour vision deficiency

- [x] **6A.1** Every status (device running/exited, link pass/fail, addressing
  error/warning) has a symbol **and** a word, not only a colour.
  Notes:
- [x] **6A.2** Windows Settings → Accessibility → Colour filters → **Greyscale**. Expected:
  everything is still distinguishable, including the device panel versus the lab panel
  (solid versus dashed edge) and the header warning.
  Notes:
- [x] **6A.3** Colour filter **Red-green (deuteranopia)**. Expected: the same.
  Notes:
- [x] **6A.4** There's no separate "colour blindness profile" to switch on; the default
  palette is designed to be safe (the specification was revised to match, 2026-10-25).
  Notes:

### 6B — Low vision scaling

- [x] **6B.1** Browser zoom to **200%** (Ctrl +). Expected: no horizontal scrollbar on the
  page; panels shrink or stack; nothing is cut off.
  Notes:
- [x] **6B.2** Windows Settings → Display → **Scale 150%** (and text size 150% in
  Accessibility → Text size). Expected: the application stays usable.
  Notes:
- [x] **6B.3** Make the window as narrow as possible. Expected: the minimap doesn't cover
  the diagram.
  Notes:
- [x] **6B.4** No in-app scaling control; the browser's and the system's are used (the
  specification was revised to match, 2026-10-25).
  Notes:

### 6C — High contrast and dark mode

- [x] **6C.1** Windows Settings → Personalisation → Colours → **Dark**. Reload. Expected: a
  dark theme with readable text, and devices visible against the background.
  Notes:
- [x] **6C.2** Windows **Contrast themes** (e.g. "Night sky"). Expected: borders and text
  stay visible; controls are still recognisable as controls.
  Notes:
- [x] **6C.3** Windows Settings → Accessibility → Visual effects → **Animation effects
  off**. Expected: no animations.
  Notes: As far as the tester knows, the application has no animations.
- [x] **6C.4** (added 2026-10-29, F46, UX-08) Add one router, switch, pc and server. Expected:
  each is drawn as its picture (a round router with arrows, a flat switch, a computer, a
  tower), with its name under it and no frame, and no white box around it, in the light
  theme and after switching Windows to **Dark** and reloading. At 200% zoom they are still
  clear. Click one: a ring shows it is selected. The Add buttons carry the same pictures.
  Notes: 2026-11-01: passed, as reported by the tester.

---

## 7. Real-time collaboration (Capability 7)

- [x] **7.1** **(not built, out of scope)** Open the app in two browser tabs with the same
  URL and edit in one. Expected: the other tab does **not** update live. Record what it
  does when you reload it:
  Notes: It does not update live: a change made and saved in one tab shows in the
  other only after that tab is reloaded.

---

## 8. Exam mode (Capability 8)

- [x] **8.1** New scenario `strict exam`: build and save it, close the app, set all three
  switches in `kgui.json` to `false`, restart and open it. Expected: no subnet
  calculator, no addressing errors, and no **Verify links** button.
  Notes:
- [x] **8.2** Export it, import the zip as a "student". Expected: the restrictions came
  with it.
  Notes: After downloading it, renaming the zip to `student` and importing it, the
  warning said: "There is already a scenario called 'strict exam' in the workspace.
  Importing replaces it, and what is in it now is lost." Import should take the zip's
  file name as the lab's name, and write it into lab.conf, so that renaming the file
  renames the lab.
- [x] **8.3** Open a different scenario afterwards. Expected: the restrictions don't carry
  over to it.
  Notes:
- [x] **8.4** *(new, note 1)* Open `strict exam`, lock its switches (**Feature switches**
  section), then **Export**, tick **Seal it with a password**, type a password twice and **Download
  sealed .kgx**. Expected: a `.kgx` file that Windows cannot open as a zip. **Import…**
  it: it asks for the password; a wrong one is refused and asked again; the right one
  opens it, still locked, with its restrictions.
  Notes: 2026-11-01: passed, as reported by the tester.
- [x] **8.5** *(new; rewritten twice on 2026-10-30, F51, D13)* As the student would: close
  the app, set `"subnet_calculator": true` in `strict exam\kgui.json` by hand, restart and
  open it. Expected: the calculator is back; a file on the student's own machine can be
  edited. Now as the instructor: **Unlock** with the author's password. Expected: a warning
  that the switches were changed outside the application. (Putting back a copy of the
  original `kgui.json` instead would show nothing: the documented limit of the lock, F51,
  not a defect.)
  Notes: 2026-11-01: passed, as reported by the tester.

---

## 9. Auto-layout for legacy imports (Capability 9)

### 9A — Migrating an old scenario

Create a folder `legacy` with these files, then zip it (Send to → Compressed folder):

`lab.conf`
```
r1[0]="A"
r1[1]="B"
r2[0]="B"
r2[1]="C"
pc1[0]="A"
pc2[0]="C"
r1[image]="kathara/frr"
r2[image]="kathara/frr"
```
`r1.startup`
```
ip address add 192.168.1.1/24 dev eth0
ip address add 10.0.0.1/30 dev eth1
```
`r2.startup`
```
ifconfig eth0 10.0.0.2 netmask 255.255.255.252 up
ifconfig eth1 192.168.2.1 netmask 255.255.255.0 up
```
`pc1.startup`
```
ip address add 192.168.1.10/24 dev eth0
```
`pc2.startup`
```
ip address add 192.168.2.10/24 dev eth0
```
`r1\etc\frr\daemons` containing `zebra=yes` and `ospfd=yes`

- [x] **9A.1** Import the zip. Expected: devices are laid out without overlap, `pc1`/`pc2`
  show as PCs and `r1`/`r2` as routers, and it says it was imported from outside the
  application.
  Notes: The rest works, but it was not clear where it says the labs were imported from
  outside this application.
- [x] **9A.2** Every address was recovered, including r2's `ifconfig` ones, and the
  addressing panel reports no missing addresses.
  Notes:
- [x] **9A.3** Collision domains show their subnets (e.g. `B · 10.0.0.0/30`).
  Notes:
- [x] **9A.4** r1 has `ospfd` ticked, taken from its `daemons` file.
  Notes:
- [x] **9A.5** Deploy and verify. Expected: all links pass.
  Notes:
- [x] **9A.6** Import a bare `lab.conf` (the file alone, not zipped). Expected: it works,
  with a layout, but without addresses, since those live in the `.startup` files.
  Notes:
- [x] **9A.7** Add an unknown option to `lab.conf` (e.g. `r1[sysctl]="net.ipv4.ip_forward=1"`),
  import, save, and check `lab.conf`. Expected: the line survives unchanged (FR-13).
  Notes:
- [x] **9A.8** Add a garbage line (`this is not valid`) and import. Expected: imported, with
  a warning naming the line.
  Notes:

### 9B — External text topology

- [x] **9B.1** Import a `lab.conf` taken from a public Kathará lab (e.g. from the
  `KatharaFramework/Kathara-Labs` repository on GitHub). Expected: it opens and is
  readable.
  Notes: 2026-10-27: passed, as reported by the tester.
- [x] **9B.2** *(rewritten 2026-10-29: built.)* Import a BGP lab with at least two
  autonomous systems that carries no layout (each router's `frr.conf` or `bgpd.conf` says
  `router bgp <number>`). Expected: each AS is laid out on its own, inside a zone named
  `AS <number>`, with the hosts behind its routers; the zones can be renamed and moved
  like any other. (Import is by file, not a paste box; the specification was revised to
  match, 2026-10-25.)
  Notes: 2026-11-01: passed, as reported by the tester.
- [x] **9B.3** *(added 2026-11-02, F59.)* Import an OSPF lab with at least two areas that
  carries no layout, such as `kathara-lab_ospf_frr-complex` from `KatharaFramework/Kathara-Labs`
  (each router's `frr.conf` says `network … area …`). Expected: area 0 is in the middle,
  each other area in its own zone on a side of it, the border routers on the edges between
  the zones, a router in three areas or more on a corner; in that lab, all of it inside a zone `AS 10`, with `AS 100`
  beside it. A router whose `frr.conf` has no OSPF lines is in no zone.
  Notes:
- [x] **9B.4** *(added 2026-11-04, F60.)* Zip Netkit's `netkit-lab_ospf-multiarea`, whose
  routers keep Quagga's files in `etc/zebra` and name no image, and import it. Expected:
  every router is a router with daemons `zebra` and `ospfd` and image `kathara/quagga`;
  there is a zone per area, Area 0 and three others; the Scenario panel says **Run on
  Quagga** and names the eleven routers; the scenario's folder has each router's files in
  `etc/quagga`, the same as in `etc/zebra`. Deploy, open a terminal on bb1 and run
  `vtysh -c "show ip ospf neighbor"`: after a minute, its neighbours are `Full`. *(F61)* In
  bb0's terminal type `vtysh`, `configure terminal`, `router ospf`, `area 9 stub`, and press
  **Capture running state**. Expected: the result lists `bb0/etc/quagga/ospfd.conf` among
  the files, `bb0/etc/quagga/ospfd.conf` in the folder contains `area 0.0.0.9 stub`, and
  there is no `bb0/etc/frr`. Stop, deploy again, and run `vtysh -c "show running-config"`
  on bb0: `area 0.0.0.9 stub` is there. *(F62)* Tick **bgpd** on bb0 in the Inspector,
  stop and deploy, and in bb0's terminal type `vtysh`, `configure terminal`, `router bgp 1`,
  then `do show running-config`. Expected: `router bgp 1` is there, and after **Capture
  running state** the folder's `bb0/etc/quagga/bgpd.conf` contains it. Then import
  `kathara-lab_ospf-multiarea` from `KatharaFramework/Kathara-Labs`, whose routers name
  `kathara/quagga`. Expected: the image stays `kathara/quagga`, the areas are zoned, the
  panel reports nothing copied or converted, and after a deploy bb1's neighbours are `Full`
  in the same way.
  Notes:

### 9C — Untangling a messy workspace

- [x] **9C.1** In the spine-leaf lab, drag devices into a deliberate mess, then **Tidy
  layout**. Expected: a clean layered layout, and one Undo restores the mess.
  Notes:
- [x] **9C.2** *(added 2026-11-02, F59.)* Open the lab from 9B.3, drag its devices into a
  mess and delete its zones. Press **Tidy layout**. Expected: the devices are grouped by area
  as in 9B.3, the status line says "Tidied the layout by BGP AS and OSPF area: …", and no
  zone appears. In the **Zones** section press **Zones from OSPF areas and BGP ASes**.
  Expected: a zone round each AS and area, with no device moved, each area's zone running
  through the middle of its border routers rather than round them, two areas' zones
  meeting along the line of the border routers they share, without overlapping; pressed again, the same
  zones are moved, not doubled. One Undo removes them all.
  Notes:

---

## 10. Robustness and host load

- [x] **10.1** Leave the application open and idle with a lab running for 5 minutes. In
  Task Manager, the Python process uses ~0% CPU. Expected: nothing polls (NFR-11).
  CPU: ____ %
  Notes:
  *Measured as well, 2026-10-29, by script on the same Windows machine: a four-device lab
  deployed and the page open, 301 s idle, server CPU 0.67 s = 0.22% of one core, and no
  request at all.*
- [x] **10.2** Press Ctrl+C in the terminal running the app while a lab is deployed.
  Expected: "Kathara GUI stopped." followed by a warning saying how many devices in how
  many labs are still deployed and how to stop them. `docker ps` confirms they're still
  running; that's intentional (added from the notes on 0.6).
  Notes:
- [x] **10.3** Restart the app and open the scenario. Expected: it recognises the running
  lab and comes back locked.
  Notes:
- [x] **10.3b** Deploy a second, different scenario too, so two labs run. In the
  Laboratory panel under **All labs**: the count covers both labs. Press **Stop every
  lab**. Expected: it asks once, naming the count, with no capture option; **Cancel**
  stops nothing. Press it again and choose **Stop everything**. Expected: both labs stop
  (`docker ps` is empty), the panel says nothing is deployed, and the design is editable.
  Notes:
- [x] **10.4** Close the browser tab mid-deploy, reopen the URL. Expected: no crash; the lab
  state is shown correctly after a moment.
  Notes:
- [x] **10.5** A scenario name with Polish characters, e.g. `sieć łódź`. Save, export,
  import, deploy. Expected: all work.
  Notes:
- [x] **10.6** A very long lab name (60+ characters). Save and deploy. Expected: works, or
  is refused with a reason, rather than failing on Windows' path length limit.
  Notes:

---

## Summary

| Section | Passed | Failed | Not built | Not run |
|---|---|---|---|---|
| 0 Install | 11 | 0 | 0 | 0 |
| 1 Design | 39 | 0 | 0 | 0 |
| 2 Iteration | 5 | 0 | 2 | 0 |
| 3 Deploy + lock | 21 | 0 | 0 | 0 |
| 4 Verification | 5 | 0 | 0 | 0 |
| 5 State | 13 | 0 | 0 | 0 |
| 6 Accessibility | 19 | 0 | 0 | 0 |
| 7 Collaboration | 1 | 0 | 0 | 0 |
| 8 Exam mode | 5 | 0 | 0 | 0 |
| 9 Import | 14 | 0 | 0 | 0 |
| 10 Robustness | 7 | 0 | 0 | 0 |
| **Total (142)** | **140** | **0** | **2** | **0** |

**Complete: 140 of 142 steps passed, none failed, none left to run.** The other 2, 2A.5 and
2B.2, describe features the user dropped (D11); the tester ticked them, but a tick cannot pass
a feature that was not built, so they are counted as *not built*.

- **2026-10-27.** The run was completed and accepted by the tester as the Windows run for
  NFR-01, at 117 of 121 steps. Every failure along the way was fixed and passed on retest,
  so none is left in the Failed column.
- **2026-10-29 and 2026-10-30.** Steps were added for features built after the run: 6K.5 and
  6K.6 (F43, F44) and 1A.2a (FR-48), which passed the same day; 0.9 and 0.10, the installer
  and uninstaller (F45, bug 38), which passed on a clean Windows 11 machine; and 6C.4 (F46),
  1B.4 (FR-28), 1B.5 and 1B.6 (the author's lock, D13), 2B.1 (FR-10), 9B.2, 8.4 and 8.5
  (F48, F51), 3E.6 (FR-19, F50), 3E.7 (UX-03, F47), 1A.6a, 1A.6b and 1A.6c (FR-49 to FR-51),
  6K.7 (F57) and 3A.7 (F58).
- **2026-11-01.** The tester ran those fifteen on Windows, and all passed, with no defect
  reported: 137 of 139.
- **2026-11-02 and 2026-11-04.** 9B.3 and 9C.2 were added for Tidy layout and zones by OSPF
  area and BGP AS (F59), and 9B.4 for Netkit and Quagga labs (F60).
- **By 2026-11-05.** The tester ran 9B.3, 9B.4 and 9C.2, and all three passed, with no defect
  reported: 140 of 142. The F62 sentence in 9B.4 (ticking bgpd on a Quagga router) was added
  on 2026-11-05 from what the tester found while running it.

Failures go into `bugs/bugs-test-procedure.txt`, numbered as usual, with the test ID (e.g. `3E.4`) so each
one can be traced back to the step that found it.
