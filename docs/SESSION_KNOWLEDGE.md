# Session knowledge — Project Platypus patch antenna

Notes recovered from Claude Code sessions on Sep 15, Oct 10, Oct 15, Nov 2 and Dec 12, 2026,
captured so they aren't lost in chat history. Items marked **(unconfirmed)** need Matthew's check.

## 1. Work that exists only on Matthew's PC or on an unmerged branch

- **Local-only docs (highest risk).** As of Dec 12, 2026 the local clone on Matthew's PC held work
  that was never committed:
  - Untracked: `PRODUCT_ECONOMICS.md` (Sep 17, edited Oct 10), `MARKETING.md` (Oct 10) and
    `PRODUCT_ECONOMICS_915.md` (Dec 12). These are product and pricing notes, left out of this
    public file on purpose; Matthew decides whether they belong in this repo or a private one.
  - Uncommitted edits: `MILESTONES.md` (an "Oct 10 — Rev 9 validation panel ordered" entry),
    `README.md` and `DESIGN_NOTES_v72.md` (ENIG → HASL corrections), and
    `DESIGN_915_MESHTASTIC.md` (a "Correction 2026-12-12" section appended).
  - Claude flagged on Dec 12 that these had been uncommitted for two months and asked whether
    to commit them; there is no answer in the session. `MARKETING.md` appears only in fragments
    in the transcripts, so the PC copy is the only full copy.
  _Source: "LoRa patch antenna node development" session, Dec 12, 2026_
- **Unmerged branch `claude/rev9-nextpcb-finish`** (commit `5e53830`, Oct 10): records Rev 7.13.1
  as leaded HASL, adds the Rev 9 "Fab order" section to `REV9_CONNECTORS.md`, and corrects ENIG
  claims in README, DESIGN_NOTES_v72, REV8_PLAN, DESIGN_915 and PROJECT_STATUS. Not on `main`.
  The local uncommitted edits above change the same README/DESIGN_NOTES lines, so the two
  need reconciling before either lands. _Source: "Contest tag automation and issue review"
  session, Oct 10, 2026_

## 2. Rev 9 ("Rev 2") order and boards

- **Order placed Oct 10, 2026 at NextPCB:** 5 panels × 9 = 45 boards, 174 × 210 mm, FR4 1.6 mm,
  green mask / white silk, HASL, V-scored, about $25 after the September voucher
  (≈ $0.56/board). This is only in the local `MILESTONES.md`. _Source: "LoRa patch antenna node
  development" session (local MILESTONES.md read back), Dec 12, 2026_
- **Leaded vs lead-free HASL (unconfirmed).** The sessions disagree on which was ordered:
  - On Sep 15 Claude recommended lead-free HASL for RoHS. The quote went from $20.89 (leaded)
    to $49.77 list / $29.77 after a $20 coupon with lead-free selected.
  - On Oct 10 Matthew said these boards won't ship and RoHS doesn't matter, and Claude
    recommended leaded HASL. The branch records "HASL with lead".
  - The local `MILESTONES.md` says only "HASL", and the local `PRODUCT_ECONOMICS.md` calls the
    batch "lead-free HASL" in places.
  Check the NextPCB order before merging the branch.
  _Source: "Rename project directory to Wifi Patch Antenna" session, Sep 15, 2026; "Contest tag
  automation and issue review" session, Oct 10, 2026_
- **Rev 7.13.1 finish:** Matthew stated the 7.13.1 boards were ordered from JLCPCB with HASL, not
  ENIG. This is recorded on the branch only. _Source: "Contest tag automation and issue review"
  session, Oct 10, 2026_
- **Boards arrived Nov 2, 2026** (Matthew). _Source: "MMCX connector purchase" session,
  Nov 2, 2026_
- **NextPCB engineering questions, Oct 15** (Matthew asked; his actual reply isn't recorded):
  - EQ2-1 (left-column patches have no mask): Claude recommended "Recommendation 2: manufacture
    according to the files", because the bare column is the deliberate mask experiment.
    Recommendation 1 would have made all nine boards match and removed the experiment.
  - EQ2-2 (multiple designs on one panel): Claude recommended answering yes (3 design rows plus
    per-column mask and connector differences), asking NextPCB to quote any price difference
    before going ahead, and asking for one complete V-scored 3×3 panel so they don't split or
    re-panelize it.
  _Source: "Solder mask pricing" session, Oct 15, 2026_
- **Order-form advice not yet in the repo** (Claude, Sep 15; not confirmed by Matthew):
  - Add an order note asking for V-scoring along the drawn Edge.Cuts lines.
  - Accept cross-outs for validation runs, decline them for product batches.
  - If ENIG is ever used, choose 1 µin gold: thicker gold is for wear surfaces and raises the
    risk of gold embrittlement in solder joints.
  - The ENIG quote was $53.35 against $20.89 for HASL.
  _Source: "Rename project directory to Wifi Patch Antenna" session, Sep 15, 2026_
- **HQDFM findings and waivers** (they are in the commit message of `038053a`, not in any doc):
  - NPTH drill-to-copper at the mounting holes is 0.25 mm against the 0.3 mm HQDFM wants (36
    hits). Waived as-is. Claude suggested raising the clearance to 0.3 mm in the next spin
    (Rev 2.1).
  - Open/Shorts shows "not analyzed" because no IPC-D-356 netlist was uploaded. Export one from
    KiCad if a green check is wanted.
  - The PCBA analysis page is noise for a bare-board order.
  - The panel has **no fiducials**. Add them before any JLCPCB PCBA run.
  - Smallest spacing (9.232 mil) is the MMCX wing channel, and it passed.
  - The post-mascot quote dropped from $23 to $20 (Matthew).
  - Matthew deferred the stainless stencil for this run. The paste layer was verified: 36 wing
    regions + 36 pad flashes, matching the official footprints.
  _Source: "Rename project directory to Wifi Patch Antenna" session, Sep 15, 2026_
- **Silkscreen notes:** the back-silk mascot is 26 × 12.7 mm, 375 filled rects per board,
  mirrored, with a minimum stroke of about 0.39 mm. Only 3 of the 9 boards carry
  `PATCH: MASKED` / `PATCH: BARE Cu` labels (left as-is). Claude suggested trimming the
  engineering annotations for the product spin. _Source: "Rename project directory to Wifi
  Patch Antenna" session, Sep 15, 2026_

## 3. Assembly

- **The Würth 66012102111404 centre pin can't be reached with an iron.** The Ø0.7 mm pin sits
  under the body with about 0.65 mm standoff. Claude's recommended process:
  1. Flux and a dot of solder paste on the centre pad.
  2. Place the connector.
  3. Reflow with hot air or a hotplate (datasheet Pb-free peak about 250–260 °C).
  4. Iron the four ground feet afterwards.
  A $30–40 hot-air station or mini hotplate is justified, and a cold centre joint shows up
  immediately as a bad S11.
  _Source: "Rename project directory to Wifi Patch Antenna" session, Sep 15, 2026_
- **How many MMCX to buy:** MMCX goes on 6 of 9 boards per panel (JMA–JMC, JMG–JMI). Claude
  suggested 6 plus spares for the first panel. On Nov 2 Matthew was buying the Würth MMCX part.
  _Source: "MMCX connector purchase" session, Nov 2, 2026_

## 4. Product and Tindie (Claude recommendations, not confirmed)

- Sell connectors soldered and every unit S11-tested. Skip a bare-board SKU at launch, since
  the design is open hardware. Offer the u.FL→SMA pigtail as an add-on rather than in the base
  price, and buy cables in rather than making them. _Source: "Rename project
  directory to Wifi Patch Antenna" session, Sep 15, 2026_
- **Market question left open:** on Sep 15 Matthew asked whether anyone really buys this,
  because parts, patches and cables add up to over $100. The session ended while Claude was
  still collecting Tindie data, so there is no answer in that session. _Source: "Rename project
  directory to Wifi Patch Antenna" session, Sep 15, 2026_

## 5. Measurement plan updates

- **Validation on a work bench, no VNA purchase** (local `MILESTONES.md`, Oct 10). This
  supersedes the "buy a LiteVNA-64 / NanoVNA-V2" step still in `PROJECT_STATUS.md`. Log the
  surface finish in every `.s1p` filename so these boards stay comparable with any later ENIG
  run. _Source: "LoRa patch antenna node development" session (local MILESTONES.md), Dec 12, 2026_
- **Realistic gain prior for Rev 9:** Claude's loss budget (FR4 tan δ 0.02 plus copper) puts
  2.4 GHz FR4 1.6 mm patch efficiency at about 43 % (−3.6 dB), so expect about 2–3 dBi, not 6–8,
  when M5 measures gain. This is a first-order estimate, not measured. _Source: "LoRa patch
  antenna node development" session, Dec 12, 2026_

## 6. 915 MHz LoRa / Meshtastic direction (Dec 12, 2026; decisions pending)

All of this is Claude's analysis. Matthew hadn't answered the closing questions. The fuller
write-up, including pricing, is in the local-only `PRODUCT_ECONOMICS_915.md`.

- **The FR4 915 patch in `DESIGN_915_MESHTASTIC.md` is too lossy to sell.** The study's
  0.41 % / 3.7 MHz bandwidth is the lossless figure. With losses included:
  - Q_rad / Q_d / Q_c = 172 / 50 / 729, Q_total ≈ 37.
  - Radiation efficiency ≈ 21 % (−6.7 dB), so gain ≈ −1 to 0 dBi, below a 2 dBi stock whip.
  - Lossy VSWR<2 bandwidth ≈ 1.9 % ≈ 17 MHz, so the εr-bracket risk is about 4× smaller than
    the study says.
  - Bench check: a built FR4 915 board with about 10–17 MHz of −10 dB bandwidth confirms the
    model; about 3 MHz would refute it.
- **Proposed pivot: an air-dielectric (suspended) patch.**
  - Construction: a ground board of about 230 × 230 mm and a radiator of about 155 × 165 mm on
    0.8 mm FR4, copper facing down, on 8 mm nylon standoffs, with an SMA flange probe feed.
  - Expected: about 90 % efficiency, 8–9 dBi, 4–6 % bandwidth (covers 902–928 with no bracket),
    F/B 12–15 dB.
  - The FR4 board becomes the control and education board only.
- **Tab5 as a node** is demoted to a side quest (M1b). The Tab5 (ESP32-P4 + C6) has no LoRa
  radio, and official Meshtastic doesn't support the P4. Three community routes exist:
  - A: an E22-900M22S (about $6–9) on the stamp pads, running Meshtastic-Messenger-Tab5. This
    is limited to LongFast and broadcast chat.
  - B: a Unit C6L over USB, or a RAK3172 on Grove.
  - C: a BLE client to an existing node.
  Route A is suggested while boards are in fab, with a Heltec or C6L at the other end of the
  link.
- **Proposed milestones:**
  - M1: a "beat the whip" NextPCB order (2–3 air-patch variants plus one FR4 control).
  - M2: bench S11.
  - M3: link A/B test, whip vs air vs FR4, with logged RSSI/SNR.
  - M4: production panel and Tindie listing.
  - Kill: the air patch beats the whip by less than 3 dB, or G3 is missed.
- **Open items left hanging:**
  - Go ahead with the air patch?
  - Create a separate repo (Claude suggested `project-platypus-lora`, private until there are
    measurements) and commit the pending docs?
  - Get a NextPCB quote for the 230 × 230 and 160 × 165 boards.
  - Choose the feed: SMA flange vs u.FL (u.FL is rated about 30 mating cycles).
  _Source: "LoRa patch antenna node development" session, Dec 12, 2026_

## 7. Toolchain gotchas

- `kicad-cli pcb export gerbers --board-plot-params` reproduces the board's stored plot
  settings but **ignores the `-l` layer list**. Export the aux layers (Courtyard, Fab,
  User.Drawings, Margin) in a second run without that flag. _Source: "Rename project directory
  to Wifi Patch Antenna" session, Sep 15, 2026_
- PowerShell expands `$` inside commit messages (the `$20` in commit `33d240e` was lost, which
  is why it reads "quote )"). Use `git commit -F <file>` for messages with `$` or here-strings.
  _Source: "Rename project directory to Wifi Patch Antenna" session, Sep 15, 2026_
- The local clone directory was renamed from "Project Platypus" to "Wifi Patch Antenna"
  (fresh clone, Sep 15). The KiCad files contain no absolute paths to the old folder, so the
  name doesn't matter; open Claude Code in the new folder. _Source: "Rename project directory
  to Wifi Patch Antenna" session, Sep 15, 2026_
