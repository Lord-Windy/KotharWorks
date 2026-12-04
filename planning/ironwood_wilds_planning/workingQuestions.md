# Ironwood Wilds — Working Questions (review of V1)

*Review of [IronwoodWildsFlavour.md](IronwoodWildsFlavour.md) and [IronwoodWildsMechanics.md](IronwoodWildsMechanics.md), 2026-11-24. Each item has an ID so it can be answered, deferred or struck. Line numbers refer to the docs as they stood at review time. Answered items are deleted once the docs are updated; the decisions are logged in [Mechanics §13](IronwoodWildsMechanics.md#13-open-mechanical-questions).*

---

## A. Bugs & inconsistencies

- [ ] 📌 **A3. Pacing: set the numbers.** *(Pinned: after the other questions.)* *Structure decided 2026-12-04 and logged in [Mechanics §13](IronwoodWildsMechanics.md#13-open-mechanical-questions):* Renown is spent mid-Chronicle (Council requests) and at the Night ([Mechanics §4.3](IronwoodWildsMechanics.md#43-renown-changed)). Skills persist on the **Retinue**: places on the roll, a berth and a skill-scaled fee to bring someone; 2-level rust each Night with ×2 catch-up; deaths leave a legacy ([§5.8](IronwoodWildsMechanics.md#58-the-retinue-new)). Career-curve targets are in [§6.1](IronwoodWildsMechanics.md#61-the-career-curve-new). What's left is **numbers**, set with the Sample Chronicle (E2):
  - XP curve and per-source XP rates against the §6.1 targets; rust and catch-up (§13 Q20); legacy share (Q21).
  - Retainer's fee, roll places and hold growth by standing, Council-request premium, charter-right prices, payback targets (Q18).
  - Whether heart ironwood stays veteran content (Q19), and the standing bands on the scoreboard (Q17).
- [ ] 📌 **A6. Leftover names from the old brief.** *(Pinned: sweep at the end of the review.)*
  - "retreat to the Keep" ([Mechanics:472](IronwoodWildsMechanics.md#124-hard-rule-goods-and-walls-never-lives)) should be the Hall.
  - **Stone Tools** in Tier I ([Mechanics:295](IronwoodWildsMechanics.md#9-household-tech-tree-changed)) doesn't fit a chartered House in 1300; "charter-issue iron"?
  - **Infirmary** ([Mechanics:156](IronwoodWildsMechanics.md#54-vitals-needs--equipment)) isn't in the tech tree.
  - `03-ProceduralGeneration.md` / `06-VerticalSliceAndRoadmap.md` still say True Ironwood Groves, Barrow, First-Age, Stone keeps.
  - `04-WebInterfaceAndProtocols.md` `/api/v1/public/leaderboard` says "Supply Favor standings", and `05-AccountsAndPersistenceSchemas.md` `chronicle_standings` ranks by `supply_favor_earned`. Both should follow the Renown-earned scoreboard ([Mechanics §4.5](IronwoodWildsMechanics.md#45-the-hall-of-chronicles-scoreboard-new)).
  - `02-CommandsAndLazySimulation.md` has a distinct `UNDISCOVERED_SITE` error, which breaks the fog rule's "no existence oracles" ([Mechanics §2.1](IronwoodWildsMechanics.md#21-the-fog-rule-new)): unscouted and nonexistent must look the same.
- [ ] **A11. Engineering docs vs. persistent characters.** *(Added 2026-12-04, from A3.)* The Retinue means characters, skills and Renown outlive a world ([Mechanics §5.8](IronwoodWildsMechanics.md#58-the-retinue-new)):
  - `05-AccountsAndPersistenceSchemas.md`: personas, skills (XP and peak), journals and life marks of Retinue settlers and returning-hand candidates live in `wilds_meta`, not the per-world schema. Add a Renown ledger (banked, lifetime, per Chronicle), charter rights, the Retinue roll and the House's Tech-researched history.
  - `03-ProceduralGeneration.md`: a persona is seeded once at first creation and then stored, never re-derived from a later world's seed ([Mechanics §5.2](IronwoodWildsMechanics.md#52-persona-characterpersona)).
  - `02-CommandsAndLazySimulation.md`: `requestFromCouncil`, Night-phase commands (confirm the roll, buy the Outfit and charter rights), and granting a legacy.
  - `06-VerticalSliceAndRoadmap.md`: the GA score `(Supply Favor + Hold Tier + Surviving Skill XP)` should follow the Renown fitness ([Mechanics §4.5](IronwoodWildsMechanics.md#45-the-hall-of-chronicles-scoreboard-new)).
- [ ] 📌 **A7. Ambiguous units.** *(Pinned: after the other questions.)* "Notice rises per day", "three days at a camp", "Days" in the check-in table: real days or Wilds days? At 1 real day ≈ 1 Wilds week that is a 7× difference. Add a units convention and tag every duration.

## B. Structural gaps (mechanics)

- [ ] 📌 **B2. Production chains.** *(Pinned: the very last thing we do, once everything else is settled; then that and nothing else.)* Several BoM lines have no source.
  - **Cordage / sailcloth:** the Ropewalk exists but there is no fibre crop. Homeland import via the Outfit (makes propulsion hold-limited, an interesting constraint) or a Wilds-native fibre (fen-reed, ironwood bast)?
  - **Pitch / tallow:** presumably ironwood resin and beast fat; state it.
  - Deliverable: a goods catalogue with refine edges.

## E. Process

- [x] **E1. Tag this as V1.** Done 2026-11-24.
- [ ] **E2. Write a Sample Chronicle per version:** one House's four weeks, check-in by check-in, with rough numbers. The fastest way to find problems like A1–A3, and to check that every check-in actually offers a decision.
- [ ] **E3. Variant versions, one big lever each:** some Tech persists *(partly covered 2026-12-04 by Council papers and the Records office right)*; 2-week vs. 6-week Chronicles. *(Shared vs. instanced groves was decided under B1: instanced.)*
