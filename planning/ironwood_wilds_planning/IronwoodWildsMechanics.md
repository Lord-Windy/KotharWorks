# Ironwood Wilds — Gameplay Mechanics

*Implementation status: see [Current Status](README.md#current-status) and the [engine noun mapping](README.md#engine-primitives-vs-gameplay-nouns). References to `libs/procgen` describe the planned module (returns in Phase 1 Ticket 14).*

*Companion to [IronwoodWildsFlavour.md](IronwoodWildsFlavour.md). This document holds **rules, states and numbers**. The setting, tone and the reasons things are the way they are live in the flavour bible. Nouns marked † are working names (see the [Names Register](IronwoodWildsFlavour.md#11-names-register)). Sections tagged **[NEW]** or **[CHANGED]** came out of the 2026-11 setting rework and are proposals; untagged sections carry over from the original brief.*

**Version:** V1 (tagged 2026-11-24). Review notes for V1: [workingQuestions.md](workingQuestions.md).

---

## 1. Game Shape

A persistent, online, text-based colonisation simulation played over `POST /api/v1/commands` + SSE by humans, scripted bots, and (Phase 2) evolved genetic agents. A player runs one **Household**: a roster of mortal characters working a Hold on a procedurally generated continent, exporting goods and ships to an off-map Homeland in return for **Supply Favor**, and earning **Renown†**, the House's standing with the Council. Renown is spent during a Chronicle and between them, on the people the House keeps, the kit it brings and the rights it holds ([§4.3](#43-renown-changed)). Skills live in people, so the settlers a House keeps on its **Retinue** carry their skills from one Chronicle to the next ([§5.8](#58-the-retinue-new)). It is an incremental game on a small scale: each year leaves a House a little stronger, with diminishing returns (P11). A season (**Chronicle**) is one **Day** of the Wilds, a habitable year from Thaw to the Dusk, and it ends on a fixed date when **the Night** falls ([§4](#4-season-structure-chronicles-changed)).

## 2. Design Pillars

| # | Pillar | Rule |
| :---: | :--- | :--- |
| **P1** | **Patient Hands, Living People** | **Zero behavioural autonomy.** When a queue empties the character is `IDLE_PATIENT` forever: no wandering, no consuming stock. Personality affects **prose only**, never durations, yields or obedience. *Standing orders the player sets (repeat orders, the ration order) are orders, not autonomy* **[NEW]**. |
| **P2** | **Multi-Character Clipboard Rhythm** | A Household starts with 3–4 characters and grows to 12–20. Each holds `1 active + 5 pending` timed actions. |
| **P3** | **Real Offline Progress & Walk-Away Safety** | Actions resolve in logical time whether or not the player is connected. Needs are speed/yield **modifiers only**; nothing dies from neglect: not characters, and not penned beasts **[NEW]**. |
| **P4** | **Skills Live in People, Tech Lives in the Year** **[CHANGED]** | Skill XP lives on characters and carries across Chronicles with the people a House keeps on its **Retinue**, rusting a little each Night ([§5.8](#58-the-retinue-new)). Tech unlocks and Buildings live on the Household for one Chronicle. A death loses the character and most of their skill (a **legacy** share passes to an apprentice), never the Household's tech. |
| **P5** | **Asymmetric Violence, Zero PvP** | Players never attack, steal from or trade with each other. Hold and **outpost** raids are NPC, foreshadowed and **non-lethal**: they drive people off and ruin things, nothing more. Expeditions are opt-in and **lethal for the season**. |
| **P6** | **Watchable Rumours & Shared Chronicle** | No chat. The world speaks through the public **Chronicle Wire**: milestones, launches, and fogged rumours. |
| **P7** | **The API Is the Game** | Humans, bots and GAs drive the identical command + SSE contract. |
| **P8** | **Deeper Is Richer, Riskier** **[NEW]** | Resource quality, beast size, salvage value and threat all scale with depth: **band** in the Wilds, **district depth** in the City. |
| **P9** | **Shared Ships, Separate Holds** **[NEW]** | The only cooperation between players is contributing to shared **Yard** builds. Contributions are one-way and never transfer goods between Households. |
| **P10** | **Set It and Watch It** **[NEW]** | Expeditions are **zero-control** once they leave: you choose the party, the objectives and the doctrine, then read what happened. |
| **P11** | **Incremental, with a Ceiling** **[NEW]** | Every Chronicle leaves a House a little stronger: Renown buys people, papers and rights that carry forward. Every route has **diminishing returns** ([§4.3.5](#435-price-rules-diminishing-returns-new)), and the charter hold caps what one House can bring, so a veteran House is better equipped and better staffed, **never out of reach**. Bots are benchmarked from a zero-Renown start. |

### 2.1 The fog rule [NEW]
Everything in a world derives from `WorldSeed` streams, and a lot is decided ahead of time (expedition outcomes at departure, channel states per week, raid rolls per heartbeat). P7 means a bot sees exactly what a human sees, so the rule is:

**No seed, stream output, hidden field or precomputed outcome is ever readable through the API before the game reveals it.** In particular:
- **Never serialised:** `WorldSeed`, stream state, `trueArchetype` ([§11.3](#113-the-city-new)), future channel states, future raid rolls, Myth Flag internals beyond what is published at Chronicle start.
- **Revealed on the clock:** an expedition's outcome is computed at departure, but its Chronicle is released **beat by beat as logical time reaches each beat**. The API shows the *planned* return, never the computed one. A party that will retreat on beat 2 looks exactly like one that won't, until beat 2.
- **No existence oracles:** a target the House hasn't scouted and a target that doesn't exist return the **same** error. IDs carry no seed-derived information, and no error, timing or ordering difference leaks hidden state.
- **Rules are public, rolls are not:** pure functions of public inputs (season from the clock, plumage and den occupancy from `(clock, band, species)`) are published in the rules catalog for bots to plan against. Anything that draws on a stream stays hidden until revealed in play.

The engineering home of this rule is the projection layer ([Web §3](04-WebInterfaceAndProtocols.md#3-fog-of-war--rumor-projections)).

## 3. Gameplay Loops

![Interlocking Gameplay Loops & Asymmetric Risk](diagrams/04-gameplay-loops-and-risk.svg)

> *Graphviz artifacts:* [`04-gameplay-loops-and-risk.dot`](diagrams/04-gameplay-loops-and-risk.dot) · [`SVG`](diagrams/04-gameplay-loops-and-risk.svg) · [`PNG`](diagrams/04-gameplay-loops-and-risk.png) — *updated for the 2026-11 rework (Yard and solo ships, beasts, City, Day/Night, Outfit).*

```text
   MICRO (1–10 min)     Cycle character tabs → queue gather/refine/craft/hunt → Skill XP + journal lines
          │
   MESO (30 min–hours)  Refine tiers → unlock Tech → tents → timber hall → Workshops, Pens, Boat Sheds, Palisade
          │
          ├── EXPEDITION     Assign party + objectives (+ beasts) → river travel → hunt / capture / delve the City
          │                  → hides, down, live beasts, salvage, map labels, outpost ground
          │                                                                     (risk: season permadeath)
          │
          ├── OUTPOSTS [NEW] Claim scouted ground → raise a camp → work it on repeat orders → haul home
          │                  → Notice climbs → hold it, or pull out before it is burned    (risk: goods, never lives)
          │
          ├── CONVOY         Stage consignments at the Beacon → Convoy heartbeat → Favor
          │
          └── SHIPS [NEW]    Contribute to a shared Yard hull, or attempt a solo hull → launch → Favor + Renown
                              │
                     Favor → recruits → train → (work | garrison | expedition | sail as crew)
                     Food  → the Table → work-speed bonus; provisions for hulls [NEW]
                     Renown → banked → spent mid-Chronicle on Council requests (papers, kept hands, kit)
                              and in the Night on the Retinue, the Outfit and charter rights

   SEASON (~4 weeks)    Thaw → Spring → Summer → Autumn → Dusk (last Convoy) → the Night (reset)
```

### 3.1 The check-in rhythm [NEW]
The game is played in **check-ins**, not sessions. Every system should hand the player a **decision** at a check-in, never a chore.

| Timescale | Unit | What happens |
| :--- | :--- | :--- |
| Minutes–hours | **Action** | A batch completes → yield, XP, journal line. |
| Hours (≤ 36 h) | **Repeat order** | Runs while the player is away and stops on its condition ([§5.6](#56-queues--repeat-orders-new)). Stopping raises an idle alert. |
| 5–15 min, 2–4× a day | **Check-in** | **Read:** journals, raid reports, expedition chronicles, idle alerts. **Fix:** restock, swap tools, set the Table. **Decide:** hold or pull each outpost? Supply run? Expedition? Stage the Convoy? Contribute to the Yard? Spend Renown on a Council request? **Set** repeat orders and walk away. |
| Days | **Outpost lifecycle** | Found → work → Notice climbs → pull out or lose it ([§12.5](#125-outposts-new)). |
| ~7 days | **Season** | Plumage, channel states, crop timing, keel cutoffs. |
| ~4 weeks | **Chronicle** | The Dusk → last Convoy → the Night → Retinue, Outfit, charter rights. |
| Chronicles | **Career** **[NEW]** | Kept hands level up across years; lifetime Renown and charter rights build up ([§5.8](#58-the-retinue-new), [§6.1](#61-the-career-curve-new)). |

Repeat orders should be tuned (mostly by tool durability and input stock) to run for **roughly a night's sleep**, so an evening check-in carries the House to the morning one.

---

## 4. Season Structure (Chronicles) **[CHANGED]**

- **A Chronicle is one Day of the Wilds**: the habitable year from Thaw to the end of the Dusk ([flavour §4.1](IronwoodWildsFlavour.md#41-the-day-and-the-night)). It ends when **the Night** falls, on a **fixed date published at Chronicle start**. Nothing ends a Chronicle early, and bots can plan against the deadline from tick zero. Target length is **~4 real weeks** (range 3–6, set per Chronicle).
- **Maintenance restarts** pause the logical clock (`PAUSE_WHILE_DOWN`) and resume from `command_wal` + snapshots with no lost progress.
- **Chronicle resets happen during the Night.** The finished world is archived, and the next Chronicle boots at Thaw with a fresh continent (a fresh stretch of coast) and a fresh **City quarter** from `libs/procgen`, plus **3–5 Myth Flags**.
- **Myth Flags**: seeded season parameters describing the war's state:
  - *Rival posture* (`DESPERATE` / `BRAZEN` / `FAILING`): scales NPC raid pressure and the Rival's public launch count (bragging rights only).
  - *Homeland shortage*: which export categories carry standing requisition bonuses this season.
  - *Interior signature*: a beast migration, a bitter Dusk, a City quarter that is unusually active, and so on.
  - *Calendar* **[NEW]**: *Late Thaw*, *Long Summer*, *Early Night* and so on. Shifts season boundaries and the Night date. Drawn at Chronicle start, so the published end date already includes it.
  - *Dusk event* **[CHANGED]** (was *Season climax*): the final push during the Dusk ([§4.2](#42-the-dusk--the-night-new)), e.g. a Rival fleet in the strait, an early freeze closing the upper rivers, a Council demand for one more hull. It no longer ends the Chronicle; the Night does.

### 4.1 The Wilds year [NEW]
Five playable seasons, then the Night. **There is no Winter** **[CHANGED]**: the cold season is the Dusk, and the Night follows it ([flavour §4.1](IronwoodWildsFlavour.md#41-the-day-and-the-night)). Season boundaries are a pure function of `(clock, Chronicle calendar)`: deterministic, replay-safe, and readable by bots.

| Season | Share | At 4 weeks | Plumage ([§8.2](#82-plumage-seasons-replaces-torpor)) | Rivers ([§7.2](#72-rivers-shifting-channels)) | Pressure |
| :--- | :---: | :---: | :--- | :--- | :--- |
| **Thaw** | 20% | ~5.5 days | Winter plumage, starting to turn | High water after the Breaking; `SNAGGED` / `BRAIDED` common | Arrival. Tents up, first scouting runs, fields sown. Raids rare. |
| **Spring** **[NEW]** | 20% | ~5.5 days | Turning; moult begins late | Falling; snags clearing, `BRAIDED` at depth | First galley keels. Heart-ironwood runs. **Carrack keel cutoff at the end of Spring.** |
| **Summer** | 20% | ~5.5 days | **Moult**: pens can be plucked, wild hides low grade | Glacier melt; mostly `OPEN`, braiding at depth | Long days. Expeditions push deep. **Cog keel cutoff.** |
| **Autumn** | 20% | ~5.5 days | Plumage coming in thick | Falling and clearing; best travel of the year | Rival grows brazen; raids rising. **Galley keel cutoff.** |
| **the Dusk** **[CHANGED]** | 20% | ~5.5 days | **Full winter plumage**: prime hides and down, but **the dens empty** as it wears on ([§8.2](#82-plumage-seasons-replaces-torpor)) | `ICED` common; `CLOSED` in bands 3–4 late in the season | **Raids peak** (the Rival's last push, deserters after food). No keels laid. Walls come down ([§12.1](#121-rings)). Outposts strike, expeditions recalled. Ends with the **last Convoy**. |
| **the Night** | — | 2–4 days downtime | — | — | Not played. Rollover, Hall of Chronicles, Outfit spending. |

- **Calendar granularity (proposal):** 1 real day ≈ 1 Wilds week, so a 4-week Chronicle is ~28 Wilds weeks (~5–6 per season). Channel states re-roll each Wilds week (once a real day), and the Convoy heartbeat (every 3 game-days) comes round roughly every 10 real hours. In the fiction the Night lasts months. In play it is a few real days with the clock stopped.

### 4.2 The Dusk & the Night [NEW]
- **The Dusk** **[CHANGED]** is the fifth and last season of the Day (was the last stretch of Winter). The Dusk-event Myth Flag fires here. It is the endgame: raids peak, the dens empty, walls are stripped for timber ([§12.1](#121-rings)), and everyone makes for the Landing.
- **The last Convoy** sails on Night-eve, at the end of the Dusk. It sweeps staged goods as usual, then **embarks the roster**. Characters at the Hold go home: this isn't a roster exit, and the Hall of Chronicles records them as having served the year.
- **Everyone comes home by default** **[CHANGED]**. Missing the last Convoy is flavour, not a trap: nobody is lost to the Night because the player was asleep.
  - **Outposts strike.** Each outpost's posted characters drop their orders at the last moment that still lets them walk home before the last Convoy (worked out from the river-graph distance; everyone knows the date). They carry what their packs hold; the rest of the outpost stock is left. Haul trips and anyone else away from the Hold do the same.
  - **Expeditions are recalled.** Every expedition carries an automatic **Convoy recall**: at the last beat that still lets the march home make the last Convoy, the party abandons its remaining objectives and turns for home. This is part of the deterministic resolution at departure, like the Retreat Gambit.
- **Left to the Night:** only by choice. An expedition mustered so late that even the march out and back can't make the last Convoy shows a plain warning at muster (*"they will not be back before the last Convoy"*) and needs confirming. Those characters leave the roster as `LEFT_TO_THE_NIGHT` ([§5.5](#55-leaving-the-roster-changed)).
- **Homecoming:** a House whose whole roster is aboard the last Convoy earns a small, **flat** Renown bonus ([§4.3](#43-renown-changed)). With automatic strikes and recalls nearly every House earns it, **on purpose**: it is a kindness, so a House that had a bad year still banks something toward its next Outfit. It doesn't scale with performance, so it matters most to the Houses that earned least. Only a confirmed late muster ([Left to the Night](#42-the-dusk--the-night-new)) forfeits it.
- **Hulls:** a hull of any kind launches only if its keel was laid in time ([§10.1](#101-bill-of-materials)). An unlaunched solo hull fails at the Night ([§10.3](#103-solo-builds-challenge)); an unlaunched Yard hull is broken up ([§10.2](#102-the-yard-shared)).
- **P3 still holds.** An offline player loses nothing at the Night that the reset wasn't going to take anyway. `LEFT_TO_THE_NIGHT` changes only the record (Memorial Roll instead of homecoming) and forfeits the homecoming bonus.
- **During the Night:** the world is archived, the Hall of Chronicles is published, and Houses settle their **Retinue**, buy **charter rights** and pack their next **Outfit** ([§4.3](#43-renown-changed)). The new Chronicle boots at Thaw.

### 4.3 Renown **[CHANGED]**
> **Decided (2026-12-04):** Renown is a currency a House spends **both during a Chronicle and between them** ([workingQuestions A3](workingQuestions.md)). The game is balanced around it: Renown buys the people, papers, kit and rights that carry a House from one year to the next, with diminishing returns on every route (P11). Costs, sizes and the full catalogue are still placeholders.

Doing well should matter beyond one season, and it should compound, slowly.

#### 4.3.1 Earning & the three ledgers
- **Renown†** is a per-House **currency earned during a Chronicle**. Proposed sources: ship launches (solo launches especially), Convoy Favor totals, deep City objectives completed, heart ironwood felled, mossbacks taken, the flat **homecoming** bonus (a floor for Houses that had a poor year, [§4.2](#42-the-dusk--the-night-new)), and a small, **capped** **well-kept House** bonus for days spent at *Good table* or better ([§5.7](#57-food--the-table-new)). Food never converts to Renown in any other way.
- Every House keeps three numbers:

| Ledger | Changes by | Used for |
| :--- | :--- | :--- |
| **Banked** | + earned, − spent | Spending, at any time ([§4.3.2](#432-two-spending-windows-new)). Carries across Chronicles. |
| **Lifetime** | + earned; never reduced | **Standing** with the Council. It grows the **charter hold** and the **Retinue roll** by small, capped steps ([§5.8](#58-the-retinue-new)), and the dearer items need standing as well as Renown (a Great Slipway kit, Tier IV papers). |
| **This Chronicle** | + earned; spending never reduces it | The scoreboard ([§4.5](#45-the-hall-of-chronicles-scoreboard-new)). |

- **Renown and Favor do different jobs.** *Favor* is this year's credit with the Yard factor: it buys recruits and dies with the Chronicle. *Renown* is the House's standing with the Council: it buys what only standing can get (named veterans, Council papers, warrants, rights), and it lasts. Neither buys the other ([§4.3.5](#435-price-rules-diminishing-returns-new)).

#### 4.3.2 Two spending windows [NEW]
1. **The Night** (between Chronicles) is the main market, at **list price**:
   - the **Retinue**: which settlers to keep, and which to bring ([§5.8](#58-the-retinue-new));
   - the **Outfit**: what the charter ship carries out at Thaw ([§4.3.3](#433-the-outfit));
   - **charter rights**: small permanent perks ([§4.3.4](#434-charter-rights-new));
   - **House ship fittings** ([§10.7](#107-the-house-ship-stretch-new)).
2. **During the Chronicle: Council requests [NEW].** A House can spend banked Renown at any time with a `requestFromCouncil` command. The request is paid when it is placed and **arrives on the next Convoy** ([§10.4](#104-consignments-the-convoy)), so it fits the check-in rhythm and needs no live attention (P3). A House can request:
   - **Council papers** for any Tech node ([§9](#9-household-tech-tree-changed));
   - a **kept hand sent for**: a Retinue settler who stayed home at Thaw ([§5.8](#58-the-retinue-new));
   - most **Outfit items** (tools, a teg clutch, a boat in frame, even a slipway kit). Forerunners only make sense at Thaw and can't be requested.
   - Requests cost a **premium** over list price (placeholder ×1.5) and draw on the **same hold allowance** as the Outfit. The charter hold is the House's **tonnage for the year**, and what wasn't loaded at Thaw can be called out later. Planning at the Night is cheaper; a request buys flexibility.
   - One request can be in transit at a time (more with *Factor's ledger*, [§4.3.4](#434-charter-rights-new)). No request can be placed after the last Convoy's staging cutoff, and keel cutoffs still apply to anything a request delivers.

#### 4.3.3 The Outfit
- Each House sails out at Thaw on a charter ship whose **hold has fixed capacity** (*hold space*), set by standing. Every Outfit item costs **Renown + hold space**. The hold is the fairness cap: a veteran House starts *better equipped*, not *out of reach*. Bots are benchmarked from a zero-Renown, base-hold start with an empty Retinue.
- **Outfit items are consumed by the Chronicle** and lost to the Night like everything else, unless they are fitted to a House ship ([§10.7](#107-the-house-ship-stretch-new)).

| Outfit item (examples) | Effect | Hold space |
| :--- | :--- | :---: |
| **Kept hand** **[NEW]** | A Retinue settler sails with the House, with their skills. Costs the **retainer's fee** ([§5.8](#58-the-retinue-new)). | Medium (a berth) |
| **Returning hand** | A settler from an earlier Chronicle who isn't on the Retinue roll, with skills reset to the origin baseline. Takes one of the charter's starting places rather than adding one. | — |
| Pre-cut hall frame | Start with a Timber Hall instead of charter-issue tents. | Large |
| Arsenal tools | Starting tools one tier up. | Small |
| Teg clutch | 2–3 eggs ready to imprint. | Small |
| River pilot | One starting settler gets a Rivercraft head start (an otherwise normal character). | Medium |
| Extra settler | +1 starting character (needs a bed). | Medium |
| **Council papers** **[CHANGED]** | One Tech node pre-researched, at **any tier**. Price and the standing needed rise steeply with tier ([§9](#9-household-tech-tree-changed)). | Small |
| Boat in frame | A punt or keelboat ready to assemble at Thaw. | Medium / Large |
| **Slipway kit** | Master shipwright's chest, launching ways and the Arsenal's warrant. Lets the House build a **Slipway** and declare solo galleys and cogs ([§10.3](#103-solo-builds-challenge)). | **Very large** |
| **Great Slipway kit** | As above, for carracks. Needs standing as well as Renown. | **Most of the hold** |
| **Forerunners** **[NEW]** | Work done ahead, delivered as a **finished state at Thaw** (below). | Small–Medium |

- **Forerunners [NEW]** *(decided 2026-12-04).* In the fiction, a few of the House's people go ahead on the pilot boats that sound the Breaking ([flavour §9](IronwoodWildsFlavour.md#9-chronicles-seasons-in-the-fiction)). In play, every House still lands at the same Thaw tick, and a Forerunner item gives a **fixed, pre-done result** instead of extra time. Examples (placeholders):
  - *Camp pitched:* tents up and the Hearth lit at tick zero.
  - *Ground cleared:* a Sawpit or Charcoal Pit-Kiln already standing.
  - *Pilot's soundings:* the first week's channel states on the band 0–1 edges out of the Landing.
  - *Survey of the near woods:* one band-0 Site already scouted.
  - **Guardrails:** forerunners never earn **discovery credit** (a Site they reveal counts as scouted, not discovered) and never reveal anything beyond band 1, so nobody can buy first place on the Discovery board. Every result is a deterministic state, so the calendar is the same for everyone and bots can price it.
- **Solo building is a multi-Chronicle goal.** A slipway kit costs more Renown than a single good season earns, and it crowds the rest of the hold. A House saves up, then spends a lean year building alone.

#### 4.3.4 Charter rights [NEW]
**Permanent perks**, bought at the Night and kept across Chronicles: the incremental layer. Each right has a few **tiers**, each steeply dearer than the last, and the top tier is a hard cap. Examples (all placeholders):

| Right | Per tier | Tiers |
| :--- | :--- | :---: |
| **Records office** | Tech nodes the House researched in an earlier Chronicle research faster (placeholder −15% per tier). *The House remembers how.* | 3 |
| **House trade** | The House names one skill as its trade. Recruits arrive with a head start in it (+2 levels per tier, on top of their origin). | 3 |
| **Apprenticeship** | A larger **legacy** share passes on when a settler dies ([§5.8](#58-the-retinue-new)). | 2 |
| **Long roll** | +1 place on the Retinue roll beyond what standing gives ([§5.8](#58-the-retinue-new)). | 3 |
| **Factor's ledger** | One more Council request in transit at a time ([§4.3.2](#432-two-spending-windows-new)). | 2 |

- **Guardrails** (as for House ship fittings, [§10.7](#107-the-house-ship-stretch-new)): rights **save time and add convenience**. They never multiply yields, Favor rates or Renown rates, and none turns Renown into Favor.

#### 4.3.5 Price rules: diminishing returns [NEW]
Renown compounds, so every way of spending it has a brake:
1. **The hold caps the year.** Kept hands, Outfit items and Council requests all draw on one hold allowance per Chronicle, which standing grows in small, capped steps.
2. **Repeats get dearer.** Each further copy of the same item in one Chronicle costs more (placeholder ×1.5, compounding): the second set of papers is dearer than the first.
3. **Skill costs more than it gives.** The retainer's fee rises faster with skill than skill's benefit does ([§5.8](#58-the-retinue-new), [§6.1](#61-the-career-curve-new)), so a Retinue of masters is a luxury.
4. **Rights are few and capped** ([§4.3.4](#434-charter-rights-new)).
5. **Late costs more.** Council requests carry a premium over Night prices ([§4.3.2](#432-two-spending-windows-new)).
6. **Arbitrage guard.** Nothing bought with Renown turns into Favor faster than playing, and **no purchase pays back its price within the Chronicle it is bought**. Payback should take a Chronicle or more, and lengthen as a House buys more (placeholder targets; check with the Sample Chronicle, [workingQuestions E2](workingQuestions.md); [§13](#13-open-mechanical-questions) Q18).

#### 4.3.6 What carries over
- **Carried over:** House name, arms and **honours** ([flavour §2.3](IronwoodWildsFlavour.md#23-houses-names--heraldry)), saved Doctrine blueprints, Hall of Chronicles records and epitaphs, **banked and lifetime Renown**, the **Retinue** with its skills (rusted, [§5.8](#58-the-retinue-new)), **charter rights**, the record of **Tech researched** (for *Records office*), the **Fleet List** ([§10.3](#103-solo-builds-challenge)), the **House ship** with its fittings ([§10.7](#107-the-house-ship-stretch-new)), and the **personas of settlers eligible to return**.
- **Never carried over:** goods, buildings, beasts, Tech unlocks, unused Outfit items. Characters carry over only on the Retinue (with skills) or as returning hands (without).

### 4.4 Worlds, Houses & what is shared [NEW]
> **Decided (2026-11-30).**

- **One world per Chronicle, for now.** A world is **one stretch of coast**: one continent stretch, one river graph, one City quarter, one Yard. **Every player's House is in it**: a world has as many Houses as it has players.
- **Later: several worlds per Chronicle.** When one world gets too big, a Chronicle runs several, each its own stretch of coast with its own seed. *Stretch:* a House chooses its stretch at Thaw, and can spend Renown to sail for a **harder stretch** (higher band multipliers, a more brazen Rival) where rewards are better.
- **Every Hold is at the main Landing [NEW].** Each House's Hold sits at the same Landing node, in its own instance, like a claimed Site. No House is closer to the interior than another, travel distances are the same for everyone, and bots compare fairly. *Stretch:* several Landings along the coast, with a House choosing where to raise its Hold.
- **One shared map, private knowledge.** Every House looks at the same map, but each House's copy only shows what **it** has scouted. When it scouts something another House found first, it appears tagged *discovered by House X* ([§11.5](#115-first-discovery-credit-changed)).
- **Shared things are found, not used up.** Where Houses meet (a grove, a den, a Site), each House works it in **its own instance**. A thousand Houses can stake the same heart-ironwood stand and none of them affects the others. Scarcity is in **finding** things and **reaching** them, never in competing for them (P5, P9).

| Noun | Shared or per House | Finite? |
| :--- | :--- | :--- |
| Coast stretch, continent, river graph, Landing | **Shared** (one per world) | Fixed by the seed |
| Channel states | **Shared** (world heartbeat) | — |
| Map **knowledge** (what has been scouted) | **Per House** | — |
| Discovery credit | **Shared**, public: the first House to reveal it | One per Site or building |
| Wilds Sites (groves, dens, outpost ground): **existence and location** | **Shared** | Fixed by the seed; heart-ironwood stands ≤2 |
| Wilds Sites: **claiming and working** | **Per House instance** | **Unlimited**: any number of Houses can claim the same Site |
| Expedition delves (Wilds and City) | **Per delve instance** | Unlimited |
| Wild beasts (den occupancy) | Shared *rule* `(clock, band, species)`; each hunt is instanced | Unlimited per House |
| City quarter: street plan, buildings, `trueArchetype`, salvage tables | **Shared** | Fixed by the seed |
| City alert residue, scout labels | **Per House** | — |
| Hold | **Per House instance**, all at the main Landing | Unlimited |
| Outposts, outpost Notice, pens, stock, roster | **Per House** | — |
| Yard hulls | **Shared** (one open hull per class) | Unlimited sequence |
| Yard contributions | Recorded **per House**, irrevocable | — |
| Convoy heartbeat, rate table, Urgent Requisitions | **Shared** | — |
| Favor, Renown | **Per House** | — |
| Myth Flags, Rival posture | **Shared** (per world) | — |
| Raids | **Per House** (scaled by the House's own profile) | — |
| Chronicle Wire, Hall of Chronicles | **Shared**, public | — |
| Fleet List, House ship, banked Renown | **Per House**, persistent across Chronicles | — |

**Joining late and leaving.** *(Parked in detail: if a new Chronicle later starts every week, late joining mostly goes away. See [§13](#13-open-mechanical-questions).)*
- **A House that joins late starts at Thaw-state**, whenever it arrives: charter tents, its Outfit, a fresh roster. It plays the calendar that is left, so keel cutoffs it has already missed stay missed, and its goal is simply as much Renown as it can earn in the time remaining.
- **A House that stops playing just stops.** Its Yard contributions stay in the hulls (they were irrevocable anyway) and its claimed Sites were instances only it could see, so nothing has to be released or cleaned up. It stays on the Chronicle's scoreboard with whatever it earned.

### 4.5 The Hall of Chronicles (scoreboard) [NEW]
> **Decided (2026-11-30).** Placement categories beyond the main ranking are placeholders.

- **The main ranking is Renown earned this Chronicle** (not banked Renown, not lifetime Renown), so a veteran House's savings don't count toward this year's place. The flat homecoming bonus is in every House's total, so it never changes the order. Spending never reduces it.
- **Veteran Houses [NEW]** *(proposal, 2026-12-04).* With a Retinue carrying skill across years (P11), a veteran House will out-earn a new one. The main ranking is therefore also shown **by standing**, in a few bands of lifetime Renown (working names: *New Charter*, *Chartered House*, *Old House*), so a first-year House is ranked against first-year Houses. The overall ranking stays. See [§13](#13-open-mechanical-questions) Q17.
- **Category boards**, each with its own leader:
  - **Ships:** hulls launched alone, and Yard shares by weight.
  - **Timber:** ironwood felled, by grade (heart ironwood separately).
  - **Favor:** total Supply Favor delivered.
  - **Beasts:** the **finest beast** (highest-grade beast shipped home live) and the **most formidable** (largest or strongest beast taken, live or killed, mossbacks above all).
  - **Delving:** deepest City objective completed.
  - **Discovery:** Sites and buildings first discovered.
- **Honours [NEW]:** leading a category board at the Night, or a first deed (first hull built alone, first heart ironwood felled, first mossback taken), adds an **honour** to the House's arms ([flavour §2.3](IronwoodWildsFlavour.md#23-houses-names--heraldry)). Honours are cosmetic and permanent. Which board or deed earns which honour is a placeholder.
- **Live and archived.** The scoreboard is public and updates during the Chronicle (from the same events the Chronicle Wire publishes, so it reveals nothing the wire doesn't). At the Night it is frozen into the Hall of Chronicles, per Chronicle and per world.
- **Phase 2 fitness function:** a GA's fitness is the same number as the main ranking, **Renown earned in one Chronicle** from a zero-Renown, base-hold start with an empty Retinue ([§4.3](#43-renown-changed)). A **career fitness** (Renown over several Chronicles, Retinue and rights included) is a later variant.

---

## 5. Characters

### 5.1 Control
Characters execute only queued actions. No refusals, no mood rolls, no autonomous consumption. Repeat orders ([§5.6](#56-queues--repeat-orders-new)) and the ration order ([§5.7](#57-food--the-table-new)) are player orders and don't break this.

### 5.2 Persona (`CharacterPersona`)
Seeded from `(WorldSeed, entitySeq)` when the character is first created, then **stored with the House** **[CHANGED]**: a kept hand or returning hand has the same persona in every later world, never re-derived from the new seed. Mechanical effects are limited to:

| Field | Mechanical effect |
| :--- | :--- |
| Name & byname | None (prose). |
| Origin | +Lv. 2–4 head start in **one** signature skill; origin nouns in journal. |
| Voice archetype (`STOIC`, `WRY`, `GRIM`, `SUPERSTITIOUS`, `EARNEST`, `METICULOUS`) | None on outcomes. Drives prose, rumour belief, and **City map labels** ([§11.4](#114-scouting--map-labels)). |
| Habit facet | None (prose). |
| Life marks | Written by events: **skill callus** (highest skill tier, shown on `examine`); **named scar** when a character survives an expedition at `HP < 15%`; **bond memory** when a party-mate dies; **muster mark** **[NEW]** when a character returns after sailing as crew; **service mark** **[NEW]** for each Chronicle served from the Retinue; **bond memory** naming the master when a character receives a legacy ([§5.8](#58-the-retinue-new)). |

Names follow the grammar in [flavour §10.1](IronwoodWildsFlavour.md#101-personal-names). A persona outlives its Chronicle on the **Retinue** (skills kept, rusted) or as a **returning hand** (skills reset) ([§5.8](#58-the-retinue-new)). Name, origin, voice, habit, journal and life marks carry over either way.

### 5.3 Journal
Deterministic first-person journal composed from the character's `WorldEvent` history + persona. Zero LLM calls. The same event produces different lines per voice archetype. Entries are dated in Wilds days and weeks derived from the logical clock, in the per-voice formats of [flavour §4.5](IronwoodWildsFlavour.md#45-counting-the-day).

### 5.4 Vitals, Needs & Equipment
- **Health (0–100):** lost in expeditions (and bruised in raids). Restored by rest at the Hearth/Infirmary and poultices. **Health 0 on an expedition = dead for the Chronicle.** Needs decay never reduces Health.
- **Stamina:** a `LazyGauge`, `0–100_000` milli-units. Low stamina applies an integer duration multiplier (`×135%` when exhausted). Never lethal.
- **Satiety [CHANGED]:** removed as a per-character gauge. Food is a House-level, **bonus-only** system: [the Table](#57-food--the-table-new).
- **Loadout slots:** `Tool` (with durability), `Weapon`, `Armor`, `Pack/Cloak` (carry capacity, or a **Beast Guise** for City delves).
- **Queue:** `1 active + 5 pending`, each slot with a batch count `1..10` **or a repeat order** ([§5.6](#56-queues--repeat-orders-new)).

### 5.5 Leaving the Roster **[CHANGED]**
| Exit | Cause | Record |
| :--- | :--- | :--- |
| `DIED` | Health 0 on an expedition. | **Cairn / Memorial Roll** with persona, final journal and generated epitaph. |
| `SAILED` **[NEW]** | Berthed as crew on a launched hull ([§10](#10-ships-new)). | **Muster Roll**: hull name, berth (e.g. *crossbowman, starboard castle*), final journal line. |
| `LEFT_TO_THE_NIGHT` **[NEW]** | On an expedition knowingly mustered too late to make the last Convoy ([§4.2](#42-the-dusk--the-night-new)). Outposts and ordinary expeditions come home automatically. | **Memorial Roll**, like `DIED`, with a Night epitaph (*"Last seen poling upriver, three days before the ice"*). |

Any exit frees a bed. `DIED` and `LEFT_TO_THE_NIGHT` lose the character for good, and their skills with them, except for the **legacy** share that passes to an apprentice ([§5.8](#58-the-retinue-new)). A `SAILED` settler keeps their skills and can be kept on the Retinue at the Night like anyone who went home. Going home on the last Convoy is not an exit.

### 5.6 Queues & Repeat Orders [NEW]
A queue slot holds either a **batch count** (`1..10`) or a **repeat order**: the same action, run again and again.

- **Every repeat order ends.** It carries one or more **stop conditions**, and stops at the first one met:
  - `UNTIL_INPUTS_OUT`: an input stock runs dry (charcoal, ore, rations).
  - `UNTIL_TOOL_BREAKS`: the equipped tool reaches 0 durability.
  - `UNTIL_STOCK ≥ N`: a named stock reaches a target (e.g. *young ironwood ≥ 200*).
  - `UNTIL_SEASON_CHANGES`: the Wilds season turns ([§4.1](#41-the-wilds-year-new)).
  - `UNTIL_OUTPOST_FULL`: the outpost's stock cap is reached ([§12.5](#125-outposts-new)).
- **Hard cap: 36 hours.** A repeat order with no condition (`OPEN`), or whose conditions haven't fired, stops **36 hours** after it starts. The 36 h is measured on the logical clock, so it pauses during maintenance (`PAUSE_WHILE_DOWN`) and is replay-safe. Re-arming a repeat order restarts the 36 h.
- **The Night stops everything.** No repeat order runs past the last Convoy.
- **Stopping is an event.** When a repeat order stops, the character goes `IDLE_PATIENT` and the House gets an SSE idle alert naming the reason (*"Pell is idle: out of charcoal"*). That alert is the main reason to come back.
- A repeat order sits in a queue slot like any other; pending slots behind it run only after it stops.
- XP is still awarded per completed batch.
- *Why a cap at all:* the game is played in check-ins ([§3.1](#31-the-check-in-rhythm-new)). A loop that runs forever removes the reason to look, and the interesting decisions (outposts, Notice, the Table) never get made.

### 5.7 Food & the Table [NEW]
**Nobody ever starves.** Food is a **bonus, never a penalty**.

- **Ship's biscuit** (charter-issue stores) is unlimited **at the Hold**. It is the floor: `×100%` work speed, no penalty, ever. An offline or careless House eats biscuit and loses nothing but the bonus (P3).
- **The Table** is a **House-level** tier, set by the player's standing **ration order** (e.g. *"serve Good table while stocks last, then fall back to biscuit"*). The ration order draws food from the Hold's stores at a fixed rate per character per day. When the stock for that tier runs out, the House drops a tier silently.

| Tier | Needs (placeholder) | Work speed (placeholder) | Journal tone |
| :--- | :--- | :--- | :--- |
| **Biscuit** | Nothing | `×100%` | Complaints about the biscuit |
| **Fresh fare** | Any one fresh food (meat, fish, eels, eggs, grain) | `−5%` duration | Neutral |
| **Good table** | Three food groups (grain + meat/fish + greens/roots/eggs) and a Cooking-made dish | `−10%` duration | Content |
| **Feast** | Good table plus fat, honey-equivalent or a prized beast; costly per day | `−15%` duration | Warm |

- **One House, one Table.** There is no per-character morale. Personality only changes how each character *writes about* the Table (P1).
- The Table **never** affects obedience, health or survival. It only shortens durations.
- **Away from the Hold, biscuit has to be carried.** Outposts and expeditions run on **rations** they take with them (biscuit or better). **When rations run out, the people come home**: an outpost's workers walk back to the Hold, and an expedition turns for home at its next beat. Nobody starves. *Biscuit is free; carrying it isn't.*
- **Food as an export:** every hull's BoM has a **Provisions** line ([§10.1](#101-bill-of-materials)), so food also builds ships. That, plus the capped well-kept House bonus ([§4.3](#43-renown-changed)), is the only way food reaches Renown.

### 5.8 The Retinue [NEW]
> **Decided (2026-12-04):** skills persist in the people a House keeps. Keeping someone takes a **place** on the roll; bringing them out costs a **berth** in the hold and a **retainer's fee** in Renown that rises with skill. Kept skills **rust** a little each Night and come back at a catch-up rate. A death passes a **legacy** share on. All numbers are placeholders.

The **Retinue†** is the House's long-term asset: the named settlers it keeps on retainer from one Chronicle to the next.

**The roll.**
- At the Night, every settler who **went home** on the last Convoy or **`SAILED`** as crew during the Chronicle can be put on the House's **Retinue roll**. `DIED` and `LEFT_TO_THE_NIGHT` settlers never can.
- The roll has a fixed number of **places**, set by standing (lifetime Renown, in small capped steps) plus the *Long roll* charter right ([§4.3.4](#434-charter-rights-new)). Placeholder: 2 places at zero standing, rising to ~8. **A place costs nothing to hold**: places are the slots.
- A settler on the roll keeps their **persona, journal, life marks and skills** (rusted, below), Chronicle after Chronicle, until the House drops them or they die.
- **Nobody is dropped by absence (P3).** An unconfirmed roll carries over unchanged, and free places fill automatically with the eligible settlers who have the most skill. Dropping someone is always the player's choice.

**Bringing a kept hand.**
- A kept hand sails in the **Outfit** at Thaw, or is **sent for** mid-Chronicle by Council request ([§4.3.2](#432-two-spending-windows-new)). Either way they take a **berth** (hold space) and cost a **retainer's fee** in banked Renown.
- **The fee rises with skill**, faster than skill pays: placeholder `fee = base + Σ over skills of g(level above origin baseline)`, with `g` convex. A master costs more than they give back, so a Retinue of masters is a luxury and a House chooses its specialists ([§4.3.5](#435-price-rules-diminishing-returns-new)).
- A kept hand left at home stays on the roll and costs nothing that year.

**Rust & catch-up.**
- Each Night, every skill of every settler on the roll **rusts 2 levels** (placeholder), never below the origin baseline, keeping their progress into the level. *They come back out of practice* ([flavour §9](IronwoodWildsFlavour.md#9-chronicles-seasons-in-the-fiction)).
- Each skill remembers its **peak** (the most XP it has ever had). Below peak, that skill earns XP at **×2** (catch-up, placeholder), so a working kept hand is back to form within the first real day or two of Thaw.
- Rust comes every Night, whether or not the settler sailed, so a kept hand left at home for a year still slips.
- *Why levels, not a share of XP:* a rust that takes a share of XP grows with the skill until a year's work only just covers it, a hard ceiling well short of Lv 99. A flat 2 levels keeps 99 reachable, slowly ([§6.1](#61-the-career-curve-new)).

**Legacy.**
- A settler who `DIED` or was `LEFT_TO_THE_NIGHT` leaves a **legacy**: a share (placeholder 30%, more with *Apprenticeship*, [§4.3.4](#434-charter-rights-new)) of their XP above the origin baseline in each skill.
- The player grants the legacy to **one apprentice**: any settler on the current roster, or the next recruit. The apprentice gains that XP in each skill, never past the dead settler's own level.
- A legacy not granted by the Night goes automatically to the roster settler with the most skill in the dead settler's best skill (P3).
- The apprentice gains a **bond memory** life mark naming their master, and the journal says where the skill came from (*"I have her notes on the fen-skinks, and her knife"*).
- So a veteran's death still hurts, because most of years of work is gone, but it never sends the House back to zero.

**Returning hands.** A settler who went home or sailed but isn't on the roll can still be written for in a later Chronicle as a **returning hand** ([§4.3.3](#433-the-outfit)): the same persona, journal and life marks, with **skills reset to the origin baseline**, taking one of the charter's starting places. Continuity in the prose is free; skill costs a place and a fee.

**Fairness.** Bots and the GA fitness function start with an empty roll ([§4.5](#45-the-hall-of-chronicles-scoreboard-new)). Places on the roll, berths in the hold and the skill-scaled fee are the brakes on compounding (P11).

---

## 6. Skills **[CHANGED]**

Levels 1–99 on an exponential curve (pluggable `SkillFormulaStrategy`). XP is awarded **on batch completion only**. Higher levels unlock harder sources, shorten batches, and raise the bonus-yield permille. **Skills carry across Chronicles** for settlers on the Retinue ([§5.8](#58-the-retinue-new)), so the curve is designed for a **career**, not one season ([§6.1](#61-the-career-curve-new)).

| Category | Skills | Notes |
| :--- | :--- | :--- |
| **Gathering** | Woodcutting, Mining, Quarrying, **Foraging & Tillage** **[CHANGED]** | Woodcutting gates ironwood grades ([§7.3](#73-ironwood-grades)). Tillage runs farmsteads ([§12.5](#125-outposts-new)). |
| **Wildcraft** **[NEW]** | **Hunting & Trapping** (split out of Foraging), **Husbandry** | Hunting gates quarry size and capture attempts; Husbandry runs pens, plucking, breeding, hatchling imprinting and taming. |
| **Artisanry** | Carpentry (incl. **shipwrighting** at high levels), Masonry, Smithing, **Hide & Featherwork** (was Craft & Leather), Cooking & Herbalism | Featherwork makes feathered-hide armour, down garments and **Beast Guises**; Smithing refashions old steel. |
| **Seamanship** **[NEW]** | **Rivercraft** | Piloting and boat handling: lowers river-edge hazard and travel time, raises boat capacity utilisation. |
| **Scholarship** | **Lore & Engineering** **[CHANGED]** | Researches Tech nodes (including the **Steward Habits** chain), appraises salvage, builds Hold traps. Lore **identifies uses and value, never true function**. |
| **Martial** | Vanguard (melee/shield), Ranging & Scouting, Command | Scouting drives City stealth and scouting objectives; Command expands party size and objective slots. Vanguard/Ranging also set a character's **crew value**. |

**Slice 0 is unaffected:** its five skills (Woodcutting, Mining, Carpentry, Smithing, Vanguard) all survive.

### 6.1 The career curve [NEW]
> **Decided (2026-12-04), numbers placeholder:** the curve is designed backwards from the career of a kept hand ([workingQuestions A3](workingQuestions.md)) and is to be checked against the Sample Chronicle (E2).

- **Shape:** each level costs ~6.5% more XP than the last (XP per level doubles about every 11 levels). XP per batch rises with source tier, so deeper work levels faster, but each level adds the same small benefit (e.g. `skillSpeedPermille`, −0.8% duration per level, [Commands §4](02-CommandsAndLazySimulation.md#4-two-phase-validation--fail-soft-queues)). **Returns diminish**: the XP for a level grows exponentially, and what it buys doesn't.
- **Targets** for one settler working one skill steadily (repeat orders kept running through every check-in), with 2-level rust each Night and ×2 catch-up ([§5.8](#58-the-retinue-new)). They come from a toy model and are placeholders:

| Milestone | Level | Reached |
| :--- | :---: | :--- |
| Young ironwood | 10 | First real day |
| Old-growth ironwood | 35 | **~40% into the first Chronicle** (end of Spring), so a fresh House can still lay a keel of any class |
| A first year's work | ~50 | End of the first Chronicle |
| Heart ironwood | 60 | **Second Chronicle**: veteran content ([§7.3](#73-ironwood-grades)) |
| Master | 75 | ~4th Chronicle |
| — | 90 | ~10th Chronicle |
| Top level | 99 | ~20th Chronicle (~1½ real years at 4-week Chronicles): a long tail |

- **Heart ironwood is veteran content.** A fresh House can't fell it in its first year. It can still *find* a stand, and heart mainmasts reach the Yard from veteran Houses, so fresh Houses still share in Yard carracks (P9). See [§13](#13-open-mechanical-questions) Q19.
- **The origin head start** (+2–4 levels, [§5.2](#52-persona-characterpersona)) matters most in a settler's first days. *House trade* ([§4.3.4](#434-charter-rights-new)) adds to it for recruits.
- **Depth over breadth.** A settler can work any skill, but rust hits every skill each Night and catch-up only pays on the skill being worked, so a kept hand is usually good at one or two trades. Choosing which specialists to keep is the decision.


---

## 7. Geography, Rivers & Depth **[NEW]**

### 7.1 Depth bands
Every Wilds Site carries a **depth band** `0–4` from the river-graph distance to the nearest Landing:

| Band | Region | Typical content |
| :---: | :--- | :--- |
| 0 | Landing coast | Young ironwood, bog-iron, slatebacks; safe. |
| 1 | Lower rivers | Hematite, fen-skinks, teg dens. |
| 2 | Middle reaches | Old-growth ironwood, striders, shellbacks, Rival activity, **City outskirts**. |
| 3 | Upper reaches | Black-ore, saltpetre caves, mossback range, City inner districts. |
| 4 | Deep interior / ice margin | Heart ironwood stands, mossback dens, **City core**. |

Yields, beast tier and encounter threat are looked up by band (P8). The City spans bands 2–4: its outskirts start in the middle reaches and its core lies by the ice, so City district depth tracks band.

### 7.2 Rivers (shifting channels)
- Site-to-Site travel runs over the precomputed `WaypointGraph`. Most interior edges are **river edges** that need a boat; land edges are slower and lower-capacity (faster with striders).
- Each river edge has a **channel state** (`OPEN` / `BRAIDED` / `SNAGGED` / `ICED` / `CLOSED`) that sets travel time, hazard and boat-size limits.
- **Channel states re-roll weekly** on a world heartbeat, drawn from `stream("river", edgeIndex, weekIndex)`. They are deterministic, visitation-order independent, and replay-safe.
- **The roll table is weighted by season and band** ([§4.1](#41-the-wilds-year-new)): snags after the Breaking in Thaw and clearing through Spring, open water in Summer and Autumn, `ICED` in the Dusk, and `CLOSED` in bands 3–4 late in the Dusk. The season is a pure function of the clock, so this adds no ordering dependence.
- **Trips lock the channel state at departure.** An in-progress trip finishes under the state it started with, so there is no mid-trip rerouting and no dependence on heartbeat ordering.
- Scouting publishes the current week's channel states to the Household (fogged). Stale knowledge is a real cost.
- **Rivercraft** lowers hazard rolls and travel time. **Boats** (punt → keelboat → barge, built at a Boat Shed) set party/cargo capacity on river edges.

### 7.3 Ironwood grades
Ironwood is common across the forest; size and quality rise with depth.

| Grade | Bands | Woodcutting | Scarcity | Main use |
| :--- | :---: | :---: | :--- | :--- |
| **Young ironwood** | 0–1 | Lv. 10 | Plentiful | Tier II–III construction, boats, repairs. |
| **Old-growth ironwood** | 2–3 | Lv. 35 | Common at depth | Tier IV builds; **galleys and cogs**. |
| **Heart ironwood** | 4 | Lv. 60 | **≤2 stands per continent**: hard to *find*, but once a House has scouted a stand it can fell there without limit (claims are per House, [§4.4](#44-worlds-houses--what-is-shared-new)) | **Carrack** mainmasts (keels are old-growth, [§10.1](#101-bill-of-materials)); top Convoy multiplier; sighting one posts a public rumour. |

Heart ironwood's Lv. 60 makes it **veteran content**: a kept hand's second year or later ([§6.1](#61-the-career-curve-new)).

Ordinary softwoods (ash, hemlock, grey-pine) remain for early fuel and timber. Ironwood dulls tools: each batch costs extra tool durability, reduced by tool tier.

---

## 8. Beasts, Hunting & Husbandry **[NEW]**

### 8.1 Beast roles
| Role | Examples | What you do with them |
| :--- | :--- | :--- |
| **Quarry** | slateback†, mossback | Kill for feathered hide, down, meat, fat, bone-plate. |
| **Capture target** | any quarry, plus tegs, striders†, shellbacks† | Take alive → pen → breed, pluck, tame, or ship home live (worth more than the carcass). |
| **Companion** | teg | Joins a party without using a character slot. Grants tracking/Scouting bonuses, raid-guard value, and ore detection in streams (reveals a hidden deposit at a Site). **Ignored by Stewards**, which makes tegs useful City scouts. |
| **Mount / pack** | strider†, shellback† | Land-edge travel speed (strider) or carry capacity (shellback). |
| **Livestock** | slateback, fen-skink†, river-turtle | Eggs, meat, and **moulted feathers/down** per production cycle. |

### 8.2 Plumage seasons (replaces torpor)
The beasts are warm-blooded, so there are no cold/warm activity windows. Instead, plumage follows the Wilds year ([§4.1](#41-the-wilds-year-new)):
- **Winter plumage** (the Dusk, lingering into early Thaw; settlers keep the Homeland word): hides and down taken now are a higher grade. Hunting yields more value, and beasts are at full strength.
- **Moult** (Summer, starting late Spring): wild hides are lower grade, but **penned beasts can be plucked** (Husbandry action), a renewable down/feather yield with no kill.
- **Turning** (late Thaw, Spring, Autumn): grades between the two.
- The plumage phase is fully deterministic from `(clock, band, species)`, so bots and GAs can plan around it. Deeper bands run colder and come into winter plumage earlier.

**The dens empty in the Dusk [NEW].** Each wild species has a **den occupancy** that falls through the Dusk toward zero at the last Convoy, starting earliest in the deepest bands. Occupancy scales how much quarry a `HUNT`, `CAPTURE` or `TAKE_CLUTCH` objective can find; an empty den costs beats and yields nothing. So prime hides are a **window**, not a season: late Autumn into early Dusk, shallow bands last. Occupancy is deterministic from `(clock, band, species)` like plumage. **Penned beasts are unaffected** (P3). Where the wild beasts go is never Stated ([flavour §4.1](IronwoodWildsFlavour.md#41-the-day-and-the-night)).

### 8.3 Capture loop
`TRACK → TRAP or SUBDUE → TRANSPORT → PEN → (BREED | PLUCK | IMPRINT | TAME) → USE or SHIP`
- *Subdue* uses a non-lethal hunt objective. A capture that fails can turn into a lethal fight.
- *Transport* needs cage capacity (boat or shellback).
- *Pens* are Hold buildings with a size class. A mossback needs a Tier IV pen.
- *Imprinting* only works on hatchlings (eggs from wild clutches or from breeding). Growth, breeding and training times: [§8.4](#84-beast-timelines-new).
- **P3 applies:** a neglected pen **stops producing** and growth pauses. Animals never starve or die from neglect.

### 8.4 Beast timelines [NEW]
> **Principle decided (2026-11-30):** beasts can't go home, so every Chronicle breeds from scratch. Beasts grow fast: **a clutch hatched at Thaw is a working beast by the Chronicle's halfway point.** Beasts can die, and they need training. All numbers below are **placeholders**.

**Timings are shares of the Day**, like seasons ([§4.1](#41-the-wilds-year-new)), so they scale with Chronicle length. The "at 4 weeks" column is a guide.

**Life stages:** `EGG → HATCHLING → JUVENILE → ADULT`. Growth runs on the logical clock and pauses while the pen is neglected (P3). Imprinting happens at hatching; the hatchling imprints on the character who tends the hatch.

| Species | Incubation | Hatch → adult | Training to be useful | Clutch at Thaw is useful from |
| :--- | :--- | :--- | :--- | :--- |
| **Teg** | 3% (~1 day), by the hearth | 20% (~5.5 days) | **Companion** training, ~5% of a handler's work | **~30%** (mid-Spring) |
| **Fen-skink, slateback** | 5% (~1.5 days), by the hearth | 25% (~7 days) | None: livestock | ~30% (laying, and plucking once the moult starts) |
| **Strider, shellback** | 8% (~2 days), **Hatchery** | 30% (~8.5 days) | **Mount / pack** training, ~8% | **~50%** (mid-Summer) |
| **Mossback** | 10% (~3 days), **Hatchery** | Never adult within a Chronicle | Can't be trained | Never a mount. A **live export** and a trophy. |

**Eggs or adults.** The two ways to get a beast trade time for risk:
- **Eggs** (a `TAKE_CLUTCH` objective, breeding, or the Outfit's teg clutch) are cheap and safe to move but slow. **Companions only come from eggs**: a teg has to imprint.
- **Adults** (a `CAPTURE` objective) are fast but need a riskier expedition and cage capacity to bring home. A captured adult needs a `TAME` action (Husbandry; longer for bigger species) and can then be trained as a mount, pack beast or livestock, never as a companion.

**Training.** A Husbandry action, usually run as a repeat order by a handler. Progress builds per batch, and the beast is *trained* for its role (companion, mount, pack) once progress reaches a threshold. An untrained beast can be penned, plucked and shipped, but it won't join a party or carry a load. *(Further tiers, e.g. "seasoned" from surviving expeditions, are TBD.)*

**Death.** Beasts that go on expeditions have Health like characters: **Health 0 = dead for the Chronicle**, and a fallen companion gets a line on the House's Memorial Roll. At the Hold and at outposts beasts **never die**: raids make them **escape** (counted as stock lost, [§12.4](#124-hard-rule-goods-and-walls-never-lives)), and neglect only pauses them (P3).

**Breeding.**
- Two **adults** of the same species in a pen of the right size class produce **one clutch per ~10% of the Day** (~3 days), during the **breeding window, Thaw to the end of Summer**. Nothing breeds in Autumn or the Dusk.
- Clutch size is seeded per species (e.g. teg 3–5, skink 6–10, strider 1–2).
- **Grade (proposal):** every beast has a **grade** (size and plumage quality, 1–5). Wild beasts draw it by band, so deeper is better (P8). A bred beast's grade lands around its parents' average, with a seeded chance of one better. So capturing one fine specimen and breeding from it is how a House gets the **finest beast** on the scoreboard ([§4.5](#45-the-hall-of-chronicles-scoreboard-new)). In practice that's one generation per Chronicle (two for tegs, if bred early).
- **Hatchery timing is open:** if the Tier III Hatchery can't be built by ~20% of the Day, strider and shellback eggs miss the halfway target. See [§13](#13-open-mechanical-questions) Q15.
- Late clutches (Summer) won't be useful to the House before the Dusk. They are for **live export** and the scoreboard.

**Plucking.** Not once per Chronicle: during the **moult** (late Spring to the end of Summer, ~30% of the Day) each penned adult can be plucked **once every ~5% of the Day** (~1.4 days), so roughly 5–6 plucks per beast per Chronicle. The yield scales with grade. Outside the moult, there is no plucking.

**At the Night.** Beasts never carry over. A House can stage live beasts on any Convoy, the last one included ([§10.4](#104-consignments-the-convoy)), which turns the year's breeding into Favor and scoreboard standing. Beasts still penned at Night-eve are **turned loose**, not lost to the Night.

---

## 9. Household Tech Tree **[CHANGED]**

Tech unlocks belong to the Household for one Chronicle and are lost at the Night. Renown can unlock them early **[CHANGED]**:
- **Council papers:** any node, at **any tier**, bought in the Outfit ([§4.3.3](#433-the-outfit)) or by Council request mid-Chronicle ([§4.3.2](#432-two-spending-windows-new)). A paper counts as the node researched. Its prerequisites must already be held (researched or papered), and its buildings still have to be built. Price and the standing needed rise steeply with tier (placeholders: Tier I cheap, Tier IV about a good year's Renown), and repeats get dearer ([§4.3.5](#435-price-rules-diminishing-returns-new)).
- **Records office** (a charter right, [§4.3.4](#434-charter-rights-new)): nodes the House researched in an earlier Chronicle research faster.

**Build for the year.** Every Hold is gone after the Night, so there are **no masonry fortifications**: no curtain walls, no gatehouses, no keeps. Stone is used only for hearths, kilns, forges, footings and cellars. Walls top out at an ironwood stockade. Shelter goes **tents → timber hall → ironwood longhall**.

1. **Tier I — Camp & Timber:** **Charter Tents** (issued; the starting beds) **[CHANGED]** (was Lean-To Bunks), Stone Tools, Charcoal Pit-Kiln, Ditch & Stakes, Camp Rations, **Signal Beacon** (enables Convoy staging), **Drying Racks**, **Field Camps** **[NEW]** (felling camps, diggings and weirs; [§12.5](#125-outposts-new)).
2. **Tier II — Hearth & Bloomery:** **Timber Hall** (beds, replaces tents), Timber Palisade, Ridge Watchtower, Bloomery, Wrought-Iron Tools & Spears, Vaulted Cellar (stone-lined, sunk below the hall), Militia Drill, **Tannery & Down-House**, **Small Pens**, **Boat Shed (punt, keelboat)**, **Silt Tillage** **[NEW]** (farmsteads and grazing runs).
3. **Tier III — Iron & Crucible:** **Stone Footings** (building `Condition` resists raid damage and fire), **Timber Gate & Fighting Platform**, Blast Furnace & Steel, Crossbows, Apothecary Poultices, Deep-Shaft Shoring, **Ropewalk**, **Feathered-Hide Armour**, **Large Pens & Hatchery**, **Boat Shed (barge)**, **Saltpetre Works**.
4. **Tier IV — Ironwood & Salvage:** Seasoned Ironwood Beams (rot- and fire-proof), **Ironwood Stockade** (replaces the palisade; won't burn and shrugs off shot, but costs young ironwood that could have gone home, unless it is stripped in the Dusk, [§12.1](#121-rings)), **Ironwood Longhall**, **Old-Steel Plate** (refashioned City cookware), **Mossback-Plate**, **Great Pens**.

**Removed [CHANGED]:** Dressed-Stone Curtain Wall, stone Gatehouse and Stone Keep (build-for-the-year rule). **Slipway** and **Great Slipway** are no longer Tech nodes. Each is built from a Renown-bought **Outfit kit** ([§4.3](#43-renown-changed)), or from a House ship's shipwright's loft ([§10.7](#107-the-house-ship-stretch-new)).

**Steward Habits [NEW]**, a research chain unlocked by **observations**. Each City delve report that records a Steward ignoring a beast, following a fixed route, and so on adds observation points; Lore research converts them into nodes:
- **I — "They Keep to Paths":** Stewards patrol fixed routes, giving a stealth bonus on mapped streets.
- **II — "Blind to Beasts":** unlocks **Beast Guise** crafting (Featherwork; needs feathers of the **district's local species**).
- **III — "Like Beasts Move":** guise training. Disguised characters move at beast pace, for a larger stealth bonus and a slower objective rate.
- *(More nodes TBD; each should feel like discovering that the Stewards are dumber than they look.)*

---

## 10. Ships **[NEW]**

**No player-to-player trading.** Goods never move between Households. Ships are the headline export, with consignments ([§10.4](#104-consignments-the-convoy)) alongside.

### 10.1 Bill of Materials
Every hull class has a **Bill of Materials** (BoM) made of **lines**:

| Line | Galley | Cog | Carrack |
| :--- | :--- | :--- | :--- |
| **Keel** **[NEW]** | old-growth | old-growth | old-growth |
| Hull timber | old-growth | old-growth | old-growth + **heart** mainmast |
| Fittings | iron | iron | iron + anchors |
| Propulsion | oars, benches | cordage, sailcloth | cordage, sailcloth (more) |
| Sealing | pitch, tallow | pitch, tallow | pitch, tallow |
| Provisions | crew × days rations | ″ (+ live shellbacks) | ″ |
| Arms | per marine | per marine | per marine + guns? |
| **Crew** | many characters, low skill floor | fewer, Vanguard/Ranging floor | fewer, higher floor + Rivercraft/Command officers |
| **Minimum slip time** **[NEW]** (fitting-out included) | 1 season | 2 seasons | 3 seasons |
| **Keel cutoff** **[NEW]** | end of Autumn | end of Summer | end of Spring |

Crew value scales with relevant skills, so trained marines are worth more than fresh recruits. A kept veteran who sails as crew can be kept again at the Night (`SAILED`, [§5.5](#55-leaving-the-roster-changed)), so berthing them costs the rest of that Chronicle, not their career. **Arbitrage guard:** the value of an untrained recruit berthed as crew must stay below the recruit's Favor cost.

**Crew is free by the Dusk, on purpose [NEW].** Everyone goes home on the last Convoy anyway, so crewing a hull that launches in the Dusk costs a House nothing it wasn't going to lose. That's intended: *the last galley out, crewed by everyone who could hold an oar.* Characters who sail as crew leave the roster as `SAILED`, so they don't count against the homecoming bonus ([§4.2](#42-the-dusk--the-night-new)).

**Slip time [NEW].** A hull launches at `max(every line filled + fitting-out, keel laid + minimum slip time)`.
- **The keel is laid when the Keel line is filled** **[CHANGED]**, not when a hull is opened or declared. Opening a Yard hull or declaring a solo build is free and starts no clock, so "keel down in time" is a **gathering race** for old-growth, not a button pressed at tick zero.
- **Keel cutoff:** a Keel line can only be completed while `keel laid + minimum slip time ≤ last Convoy`. After its class's cutoff, a hull's Keel line takes no more contributions, and that hull can't launch this Chronicle. In the Dusk no keel of any class can be laid.
- With five equal seasons ([§4.1](#41-the-wilds-year-new)): a galley keel laid by the end of Autumn, a cog by the end of Summer, and a carrack by the **end of Spring**. A carrack laid on the last day of Spring launches on Night-eve, with the last Convoy waiting.
- Gathering materials is still the real limit; slip time makes **when to commit** a decision. Historical anchor: large round ships took about a year on the slip and galleys a few months, though the Arsenal's pre-cut parts could go together very fast.
- **The keel is old-growth for every class.** Only the carrack's **mainmast** needs heart ironwood, and that line can be filled any time before launch. This keeps a carrack keel reachable by the end of Spring without a band-4 expedition in the first week.
- *Seasoning (proposal):* heart ironwood counts toward a carrack's mainmast line only after it has seasoned for a set time from felling. That pushes heart-ironwood expeditions into the first half of the year (Spring to early Summer) without gating the keel.

### 10.2 The Yard (shared)
- A **world-level shared build** at the main Landing. Any Household may contribute to any open line with a `contributeToYard` command.
- Contributions are **irrevocable** and recorded per Household. Overfill **rolls to the next hull** of the same class (no waste, and no griefing by hoarding a line).
- Berthed crew leave the roster as `SAILED` at launch.
- **No slipway limit at the Yard [CHANGED].** The Yard is where everyone builds ships, so it has no slipway to occupy: it keeps one open hull per class at a time, and opening one costs nothing. Slip time starts only when that hull's Keel line is filled ([§10.1](#101-bill-of-materials)).
- **Keel cutoff [NEW]:** past a class's cutoff the Yard's open hull of that class stops taking Keel contributions. Late in the year only galley keels can go down, and in the Dusk none can. A Yard hull still unlaunched at the Night is broken up. *(Open: partial credit to contributors? See [§13](#13-open-mechanical-questions).)*
- **Launch:** when every line is filled and the slip time has passed, the hull launches after a short fitting-out delay. Each contributing House gets Favor and Renown in proportion to its share, plus a completion bonus to whichever House filled the final line. A public Chronicle `LAUNCH` entry names the hull and lists the muster roll and contributing Houses.

### 10.3 Solo builds (challenge)
- **The slipway comes from Renown [CHANGED].** A House needs a **Slipway kit** (galley, cog) or a **Great Slipway kit** (carrack), brought in its Outfit or sent for by Council request ([§4.3](#43-renown-changed)), or must own a House ship with a shipwright's loft ([§10.7](#107-the-house-ship-stretch-new)). It then builds the Slipway in its Bailey and may **declare a solo build** of a hull class. Shipwrighting still needs high Carpentry. The build uses the same BoM, crew included, and only that House can contribute.
- **All or nothing:** a launch pays a **premium** over an equivalent Yard share (Favor + substantially more Renown) and posts a `LAUNCH — built alone` Chronicle entry and a Hall of Chronicles record. **Failure pays nothing**, and committed materials are lost.
- **One hull on the ways [NEW].** A Slipway (galleys, cogs) or Great Slipway (any class) holds **one solo hull at a time**. The expert line is two hulls in one Day: a galley laid early in Thaw and launched by the end of Spring, then a carrack keel laid on the freed ways before the Spring cutoff.
  - *Proposal:* until its keel is laid, a declared solo hull can be struck from the ways to free them; goods already committed to it are lost.
- **Deadline:** the hull must launch before **the Night**, so its keel must be laid by its class's cutoff ([§10.1](#101-bill-of-materials)). An unlaunched solo hull at the Night is a failure.
- **Crew on failure (proposal):** characters berthed on a failed solo hull return to the roster. Only materials are forfeit.
- **The Fleet List [NEW]:** every hull a House launches alone goes on its permanent **Fleet List**: hull name (generated, [below](#hull-names)), class, Chronicle and muster roll. It carries across Chronicles and shows on the House's public page.
- <a id="hull-names"></a>**Hull names [NEW]** are **generated**, for Yard and solo hulls alike: drawn at launch from `stream("hull-name", …)` using the naming register ([flavour §1](IronwoodWildsFlavour.md#1-tone--era)), with no player choice and no free text. In the fiction, the House's own people named her, and the Chronicle says so (*"her crew call her the Grey Heron"*).
  - *Stretch:* later Chronicles' war dispatches mention Fleet List ships by name (*"the Grey Heron, built alone by House Ashford, took a Rival cog off the Narrows"*). This is deterministic prose from `stream("dispatch", …)`, with no mechanical effect.

### 10.4 Consignments (the Convoy)
- Characters `stageShipment` into the **Beacon stockpile** (raid-exposed unless vaulted; see [§12](#12-the-3-ring-hold--raids)).
- On a scheduled world heartbeat (e.g. every **3 game-days**; accelerated in the Slice 0 demo), the Convoy sweeps the staged goods, awards Favor from the season's **rate table** plus rotating **Urgent Requisitions** (`1.5×–2×`), and posts a public Chronicle dispatch.
- **The last Convoy** sails on Night-eve: a final sweep, then it embarks the roster ([§4.2](#42-the-dusk--the-night-new)).
- Consignment categories: **materials** (timber by grade, iron, saltpetre), **arms & armour** (incl. feathered-hide, mossback and old-steel plate), **down & hides**, **medicine** (poultices), **live beasts** (need a staged cage), **salvage** (glass-stones, curios, glyph sheets, Night pages).

### 10.5 Rival race
The Rival's launch count (paced by its Myth Flag) is shown publicly next to the Households' combined count. **Bragging rights only**, with no mechanical effect.

### 10.6 Roster growth
- **Recruits:** spend Favor to receive a fresh character on the next Convoy. Replacements up to charter size (`3–4`) are cheap, so an expedition wipe is never a death spiral. Expansion slots scale up in cost and need Beds. Cap: Beds + Favor tier, up to 12–20.
- **Kept hands [NEW]:** Retinue settlers left at home at Thaw can be sent for mid-Chronicle with Renown (a Council request, [§4.3.2](#432-two-spending-windows-new)). They arrive on the next Convoy and need a bed. Favor never buys a kept hand, and Renown never buys a fresh recruit.
- **Lineage / births:** post-slice expansion.

### 10.7 The House ship (stretch) [NEW]
The one **built** thing that survives the Night (the Retinue and charter rights are the others that carry over, [§4.3.6](#436-what-carries-over)): it sails home before the Night falls and comes back at Thaw. The Wilds still reset completely.
- **What it is:** a large merchant round-ship (working name **great cog†**, or *holk*, the period word, though modern readers hear "hulk" as a wreck). It is a **merchantman class**, not a warship, with its own BoM and a slip time of ~2 seasons.
- **How you get one:** a House's **first solo merchantman launch** gives it a House ship instead of a Yard credit. That launch pays Renown but no Favor, because the hull stays with the House. It goes on the Fleet List like any solo hull.
- **What it does at Thaw:** it anchors off the House's coast in band 0. It **can't go upriver**.
  - Its hold counts as the Hall and the **Vaulted Cellar** from day one (beds plus a raid-immune stockpile up to a fixed cap), so the House skips the tent phase.
  - It **adds hold space** to the Outfit: the House ship carries the Outfit, so a bigger ship means more starting kit.
- **Fittings:** a few permanent slots, bought with Renown during the Night and kept across Chronicles. Examples:
  - **Shipwright's loft**: a permanent Slipway kit (no need to rebuy it in the Outfit).
  - **Forge deck**: a working smithy before any Bloomery is built.
  - **Pen deck**: carries live beasts home without a staged cage.
  - **Deep hold**: extra Convoy capacity for staged consignments.
- **Guardrails:**
  - Fittings **save time and add convenience** but never multiply yields or Favor rates.
  - The crew are **Homeland sailors (NPCs)**, not characters, so the Retinue rules ([§5.8](#58-the-retinue-new)) are untouched.
  - The arbitrage guard applies: no fitting turns Renown into Favor faster than playing.
  - Bots are benchmarked without a House ship.
- **Never at risk:** raids can't touch it and it is never lost. It is a long-term trophy, not a stake.

---

## 11. Expeditions **[CHANGED]**

All expedition sites are **instanced per delve**: no kill-stealing, no griefing. All expeditions, in the Wilds and in the City, are **zero-control** (P10) and use the same objective model.

**Scouting comes first.** Wilds Sites (dens, groves, camps, felling sites) and City buildings are **unknown until a `SCOUT` objective reveals them**. A House's first expeditions are scouting runs, and everything else is built on what they find.

### 11.1 Common flow
1. **Muster:** a party of `2–5` characters (+ companion beasts), `Frontline`/`Backline` rows, a loadout (rations, poultices, guises), a boat if the route has river edges, and:
2. **Objectives:** an ordered list of `1..N` objectives (N capped by the leader's Command). The party attempts them **in order** and moves on only after each succeeds or is abandoned.
3. **Doctrine** (standing orders, data not twitch):
   - *Retreat Gambit:* e.g. `retreat if ANY member < 35% HP OR Frontline collapses OR Alert ≥ EVICT`. Retreating costs one parting-blow round.
   - *Target Focus:* `Pin Alpha` / `Cull Weakest` / `Guard Backline`.
   - *Poultice Threshold:* e.g. `apply at HP < 50%`.
   - *Hunt Intent:* `KILL` / `CAPTURE` / `CAPTURE_ELSE_KILL`.
4. **Resolution:** `MARCH_OUT (river legs) → BEATS → SALVAGE → MARCH_HOME` resolves deterministically from `(Party, Loadout, Objectives, Doctrine, SeededSite, channel states at departure)` and emits a turn-by-turn **Expedition Chronicle**. The outcome is fixed at departure but **released beat by beat** as logical time reaches each beat ([fog rule](#21-the-fog-rule-new)).
5. **Diminishing returns by design:** each objective consumes beats, and risk accumulates per beat. **The first objective is likely; each further one is progressively less likely.**

### 11.2 Wilds site types
| Type | Opponent | Objectives | Reward |
| :--- | :--- | :--- | :--- |
| **Unscouted ground** | Terrain, chance encounters | `SCOUT(area)` | Reveals Sites and current channel states; [first-discovery credit](#115-first-discovery-credit-changed). |
| **Hunting grounds / dens** | Beasts | `HUNT`, `CAPTURE`, `TAKE_CLUTCH` | Hides, down, meat, live captures, eggs. |
| **Rival outposts / deserter camps** | Human NPCs | `RAID_STORES`, `SPY` | Arms, stores, intelligence (Rival raid plans). |
| **Deep groves** | Beasts + terrain | `CLAIM_SITE` **[CHANGED]** (was `CLAIM_FELLING_SITE`) | A claimed old-growth or heart-ironwood grove, ready for a felling camp ([§12.5](#125-outposts-new)). |
| **Outpost ground** **[NEW]** | Terrain, beasts | `CLAIM_SITE` | Silt flats, gravel bars, fen diggings, weir reaches, saltpetre caves: claimed ground for an outpost. |

### 11.3 The City [NEW]
**One per world**, generated at Chronicle start from `stream("city", 0, 0)`. In the fiction the City is vast, and each Chronicle's charters face a **different quarter** of it. The generated City is that quarter.

**Structure:** districts → blocks → buildings, each with a **depth** (distance in from the City edge). Outskirts sit in band 2 and the core in band 4 ([§7.1](#71-depth-bands)). Each building has:
- a **hidden `trueArchetype`** (office, flats, school, car park, laundromat…), **designer/engine-only: never serialised to any client, API field, ID, or log a client can read** (fog rule; P7 means bots must not be able to cheat it);
- an **observable feature pool** in period terms (what scouts can describe), which may include a **sign** (a glyph string, often damaged) and pictograms ([flavour §7.6](IronwoodWildsFlavour.md#76-the-first-folk-themselves));
- a **salvage table** keyed by `trueArchetype × depth`;
- a **Steward presence** multiplier keyed by `trueArchetype` **[NEW]** (never serialised, like `trueArchetype`; players only see its effect on Alert);
- the **district's local fauna** (which Beast Guise works there).

**Decoding is a skill [NEW].** Players are expected to work out what buildings really are ([flavour §7.7](IronwoodWildsFlavour.md#77-in-on-the-joke)), so it has to pay:
- **Each archetype has a distinct profile**, so reading the features well means better salvage and fewer losses. Profiles (all placeholders):

| `trueArchetype` (Hidden) | Old steel | Glass-stones | Curios | Steward presence | Notes |
| :--- | :---: | :---: | :---: | :---: | :--- |
| Flats | **High** (kitchens) | Low | Medium | Normal | The steady earner. |
| Shopping centre | Medium | **High** | **High** | **High** | Rich and crowded. |
| Office block | Low | Low | **High** | Normal | Curios and little else. |
| School | Low | Low | Medium (low value) | Low | Easy and cheap. |
| Laundromat | Medium | — | Low | Low | Small, quick. |
| Gym | **High** (bars, plates) | — | Low | Low | Heavy: carry capacity limits the haul. |
| Hospital | Medium (trays, basins) | Low | **High** | **High** | Rich and dangerous. |
| Car park | — | — | — | Low | Nothing to take, but a quiet way through: lower Alert gain on `MAP_ROUTE`. |
| Transit station | Low | Low | Medium | Normal | Joins districts; good for routes. |

- **Scouts see part of the picture.** A `SCOUT` reveals a seeded **subset** of the building's feature pool; better Ranging & Scouting, and a `REACH` inside, reveal more. So a building is decoded by inference from partial evidence, never read off a table.
- Labels stay as wrong as ever ([§11.4](#114-scouting--map-labels)); profiles only reward players who read the features.

**The map:** every Household receives the City's **street plan** at Chronicle start. Buildings start **unlabelled**.

**Stewards (indestructible, escalating):**
- An **Alert** level per delve: `UNAWARE → NOTICED → SHOO → EVICT → EXTERMINATE`. Alert rises per beat by `base × depth multiplier × party noise × (1 − stealth)`.
- Stealth inputs: Ranging & Scouting, **party size** (smaller is quieter), loadout noise (plate is loud), **Beast Guise** matching the district's fauna, Steward Habits nodes, teg companions.
- When Stewards engage, the party may **repel** them (a fight; costs HP and beats, **raises Alert**) or **flee**. **Stewards cannot be destroyed**: a repelled wave **returns larger** after a delay, growing each time.
- `EXTERMINATE` adds area hazards (fumigation fog, the sound "felt in the teeth").
- **Depth is the danger:** a deep party must cross more blocks to get out, under pursuit.
- **Edge rule:** Stewards never pursue beyond the City edge. Reaching it always ends pursuit (after the parting-blow round).
- **Tidy-up rule:** characters who die in the City leave **no body and no dropped gear**.
- **Lingering alert:** each Household keeps its **own** per-district alert residue. It persists across that House's delves and **decays over days**, so hammering the same district makes each delve start hotter. Other Houses' delves never affect it.
- Stewards **never leave the City** and **never raid Holds**.

**City objectives:** `SCOUT(block)`, `REACH(building)`, `SALVAGE(building)`, `MAP_ROUTE(a→b)`, `OBSERVE` (Steward Habits research points).

**Salvage:** old steel (→ Old-Steel Plate), glass-stones (high Convoy value, no other use), curios (Convoy value only), glyph sheets ([§11.4](#114-scouting--map-labels)). **No salvage item ever has a weapon or tool function.**

**The Night page [NEW].** Very rarely, a City `SCOUT` or `SALVAGE` brings out a **Night page** ([flavour §4.1](IronwoodWildsFlavour.md#41-the-day-and-the-night)): a curio-class find whose text is drawn from `stream("night-page", …)`. Per House, rare enough that most Houses never find one; no world-wide limit (nothing is contended, [§4.4](#44-worlds-houses--what-is-shared-new)). Finding one posts a public Chronicle rumour. It has curio Convoy value and no other effect.

### 11.4 Scouting & map labels
- A completed `SCOUT` reveals each building's **observable features** to the Household and writes a **label** onto the Household's map.
- `label = LabelGrammar(features, scout.voiceArchetype, scout.origin, seed)`. It is deterministic, sincere, and frequently wrong ([flavour §7.4](IronwoodWildsFlavour.md#74-reading-the-city-the-map-labels)). **Labels have no mechanical effect**; players learn to read the *features*.
- Re-scouting by a different character may add a second label ("*The Prison* — or *A Counting-House*, says Mara").
- Labels may leak as public Chronicle rumours ("*House Ashford reports a torture house in the eastern quarter*").
- **No free-form player notes.** The map holds only scout labels and discovery names.
- **Glyph sheets [NEW].** When a revealed feature includes a sign, the scout brings back a **glyph sheet**: the sign as a sequence of named glyph shapes (`["hook","ring","ring","ladder","bar","comb"]`), damaged glyphs marked unknown. The API only ever presents glyphs as shape names; decoded words are never serialised. Glyph sheets ship as salvage: the first sheet of a given sign a House sends each Chronicle earns a **scholars' bounty**, and repeats pay little (placeholders). Master Vell's letters answer them ([flavour §5.1](IronwoodWildsFlavour.md#51-recurring-voices)). No other mechanical effect.
- **Rival traces [NEW].** The Rival delves the City too, but is never met there and leaves **no bodies** (tidy-up rule). A scout report may list Rival traces among a building's observable features: a half-scrubbed chalk mark in a Rival hand, a scrap of Rival-cut feathered cloak somewhere the Stewards haven't reached yet. Rival **labels** for City buildings reach the Chronicle as rumours, like other Houses' labels. Traces are drawn from `stream("rival-trace", …)` and have **no mechanical effect**.

### 11.5 First-discovery credit **[CHANGED]**
*(Was first-discovery naming. Naming rights are now a stretch goal, below.)*
- The **first House to discover** a City building or a Wilds Site (grove, den, river reach, crag, City landmark) gets the **discovery credit**.
- **First** is decided by commit order of the revealing event in `command_wal`: deterministic, with no ties.
- The place keeps its **procgen default name** for everyone. The credit is announced on the Chronicle (`DISCOVERY · House Ashford finds the Drowned Reach`), counts toward the Discovery board ([§4.5](#45-the-hall-of-chronicles-scoreboard-new)), and is shown on every House's map as ***discovered by House Ashford*** once that House has scouted it too ([§4.4](#44-worlds-houses--what-is-shared-new)).
- Each House's own scout labels still show beneath the name, so a building can be publicly *the Ramp Fortress* while another House's scout has it down as *a granary*.
- **Naming rights (stretch):** the discoverer names the place with a `nameDiscovery` command within a window, and the name becomes public. It only ships with a **constrained name builder** (procgen-offered roots, descriptive and topographic suffixes, optionally the discovering character's or House's name: *Pell's Ramp Fortress*, *Ashford Reach*) and **no free text**, so P6 stays zero-moderation and nobody can put a slur on the map.

---

## 12. The 3-Ring Hold & Raids

### 12.1 Rings
*Build for the year **[CHANGED]**: no masonry fortifications ([§9](#9-household-tech-tree-changed)).*
1. **Outer Works:** Ditch & Stakes → Timber Palisade → Ironwood Stockade, plus Timber Gate & Fighting Platform and Watchtower. Sets **Fortification Integrity** and the number of ranged volley rounds before a breach. Stockade trunks are young ironwood that wasn't exported: a real trade-off.
   - **Stripping the walls [NEW].** Any ironwood structure (the Ironwood Stockade, Ironwood Longhall, Seasoned Ironwood Beams) can be taken down with a `DISMANTLE` action that returns a share of its ironwood (placeholder ~75%, less for damaged `Condition`) as stock ready to stage. Each section stripped lowers Fortification Integrity at once. Softwood palisades return nothing worth shipping.
   - It is allowed any time, but it is a **Dusk decision**: raids peak in the Dusk ([§4.1](#41-the-wilds-year-new)), so a House strips its wall while the torches are coming. Strip early and the Hold is open; strip late and the trunks miss the last Convoy. The lost share stops a wall being used as a raid-proof timber store.
2. **Bailey & Workshops:** Pit-Kiln, Sawpit, Bloomery, Forge, Tannery, Pens, Boat Shed, Slipway, Study, Beacon. Exposed to condition damage and pillage on a breach (less with Stone Footings).
3. **Hall & Cellar [CHANGED]** (was Keep & Vault): Charter Tents → Timber Hall → Ironwood Longhall, plus the Vaulted Cellar. A **100% raid-immune stockpile floor** (`vaultProtectedCap`) and sanctuary for non-combatants. A House ship's hold counts as this ring from day one ([§10.7](#107-the-house-ship-stretch-new)).

### 12.2 Awareness & foreshadowing
- Raid frequency and severity scale mainly with **your own Household's profile** (forges lit, shipments, ironwood felled, ship contributions, Tech tier) so newcomers get probes, not warbands. *(A regional factor returns only if Holds ever spread along the coast, [§4.4](#44-worlds-houses--what-is-shared-new).)*
- Watchtowers and rumours warn ahead of impact (e.g. *2 hours*).
- **Hold Defense Doctrine** assigns each character a raid role in advance, plus wall fallback thresholds.

### 12.3 Raiders **[CHANGED]**
| Source | Wants | Notes |
| :--- | :--- | :--- |
| **Rival raiding parties** | Ironwood stock, staged consignments, slipway timber | Scaled by the Rival-posture Myth Flag. |
| **Deserters / free companies** | Food, arms | Low-tier, frequent. |
| **Beasts** | Pens, smokehouses, drying racks | Drawn by stocked pens and meat; teg companions improve warning and defense. |
| **Stewards** | — | **Never raid.** |

### 12.4 Hard rule: goods and walls, never lives
Raids **never kill characters**, beast raids included, at the Hold and at outposts. Overwhelmed defenders retreat to the Keep with a temporary `Bruised` work-speed debuff. Raiders take up to `X%` of **unvaulted** Bailey stock (penned beasts may **escape**, counting as stock) and chip building `Condition` (repaired with `REPAIR` actions), then withdraw. Is a solo hull on the slipway raidable stock? See open questions.

### 12.5 Outposts [NEW]
*Phase: after rivers. Outposts need river edges, boats and hauling, so they don't enter until the river system does ([§13](#13-open-mechanical-questions) Q5).*

An **outpost** is a **claimed Site with a camp on it**: the Hold's reach into the Wilds. Expeditions find the ground; outposts work it.

**Founding:** a `SCOUT` objective reveals the Site, a `CLAIM_SITE` objective claims it ([§11.2](#112-wilds-site-types)), and a party carrying a **camp kit** (timber, tools, rations) raises the camp. Claiming a Site counts as a discovery for [first-discovery credit](#115-first-discovery-credit-changed). **Claims are per House** ([§4.4](#44-worlds-houses--what-is-shared-new)): any number of Houses can claim and work the same Site, each in its own instance.

| Outpost | Ground | Produces | Tech | Timing |
| :--- | :--- | :--- | :--- | :--- |
| **Felling camp** | Groves (any band) | Ironwood by grade, softwoods | Field Camps | Ironwood dulls tools: tool supply sets the pace. |
| **Diggings** | Fens, crags | Bog-iron, hematite, stone | Field Camps | — |
| **Weir** | River reaches | Eels, fish, fat | Field Camps | Channel state affects the catch. |
| **Farmstead** | **Silt flats** | Barley, oats, roots, greens | Silt Tillage | **Sow in Thaw or Spring, reap late Summer–Autumn, once a year.** Sowing after Spring gives nothing; this is a commitment decision like slip time. |
| **Grazing run** | Gravel bars | Slateback meat, down (plucked in moult) | Silt Tillage + Small Pens | Plumage seasons ([§8.2](#82-plumage-seasons-replaces-torpor)). |
| **Saltpetre works** | Den caves (band 3) | Saltpetre | Saltpetre Works | Beasts nearby. |

**Working an outpost:**
- Characters **posted** to an outpost run their queues there. Repeat orders are the normal way to work one.
- **Stock cap.** An outpost holds at most `outpostStockCap` goods. Work stops (`UNTIL_OUTPOST_FULL`) until goods are **hauled** home. Hauling is a river trip (boat capacity), usually a repeat order. The cap bounds how much a raid, or an absent player, can lose.
- **Rations.** Posted characters eat carried rations ([§5.7](#57-food--the-table-new)). When the rations run out they **walk home**, and the outpost stands empty until it is resupplied. Farmsteads and weirs can feed other outposts directly.
- **Defence.** Camp works (Ditch & Stakes → Timber Palisade; never better), a **garrison** of posted characters with a defence role, and tegs. Every guard is a pair of hands not working, and **the roster is the real limit** on how many outposts a House can hold.

**Notice (escalating pressure):** each outpost has a **Notice** level that works like the City's Alert ([§11.3](#113-the-city-new)):

`QUIET → WATCHED → PROBED → RAIDED → BURNED`

- Notice rises per day by `base × age factor × output factor × band multiplier × Rival-posture factor`. **The longer it stands and the more it yields, the worse it gets.**
- While the outpost is unmanned, Notice **decays slowly**, but anything left there can be taken unopposed.
- **Raid outcomes** (rolled from `stream("outpost", siteIndex, heartbeat)`, foreshadowed by watchtower or rumour like Hold raids):
  - **PROBED:** a small share of outpost stock lost.
  - **RAIDED:** stock lost and camp `Condition` damaged. If defence fails, the people are **driven off** and walk home `Bruised`.
  - **BURNED:** the camp is destroyed and all its stock lost. Everyone walks home `Bruised`.
- **No one is ever killed at an outpost** (P5). Raids only drive people off and ruin things.
- **Lingering Notice:** each House keeps a per-Site Notice residue. Abandoning an outpost and re-founding on the same ground starts it hotter. The same Site claimed by another House is unaffected.
- **The decision:** hold it another day at PROBED, or haul out and abandon it? Pulling out on time is good play. Like everything else, outposts are gone after the Night.
- **The Dusk strike:** if the player hasn't pulled out, every outpost strikes automatically in time for its people to walk home for the last Convoy ([§4.2](#42-the-dusk--the-night-new)).

---

## 13. Open Mechanical Questions

**Parked:**
- Renown: name, earning formula, Outfit catalogue costs, hold-space sizes, lifetime-Renown growth of the hold and the Retinue roll, the Council-request premium, charter-right tiers and prices, and the retainer's fee formula ([§4.3](#43-renown-changed), [§5.8](#58-the-retinue-new)).
- **Late joiners and rolling Chronicles:** whether a new Chronicle starts every week (which mostly removes the late-joiner problem), and whether a late House gets any catch-up ([§4.4](#44-worlds-houses--what-is-shared-new)).
- **Several worlds per Chronicle**, choosing a harder stretch of coast with Renown, and several Landings to choose a Hold site from (stretches, [§4.4](#44-worlds-houses--what-is-shared-new)).
- **Production chains** (fibre for cordage and sailcloth, pitch, tallow; the goods catalogue with refine edges): done last, once everything else is settled.

1. **Solo build failure:** do characters berthed on a failed solo hull return to the roster (current proposal), and can raiders damage a hull on the slipway?
2. *(Resolved 2026-11-30: discovery gives a public credit and the procgen name stands; naming rights are a stretch goal, constrained builder only, never free text. [§11.5](#115-first-discovery-credit-changed).)*
3. **What counts as a discovery?** Every building and Site, or only notable ones (landmarks, heart-ironwood stands, mossback dens, river reaches)?
4. **Cannon:** a Homeland-only good the Yard requests (saltpetre being the Wilds' contribution), or a late-tier Hold tech?
5. **Rivers vs. Slice 0:** Slice 0's `3×3` region ring has no boats. Do river edges and channel states enter in Phase 1, or later? **Outposts come after rivers either way** (decided 2026-11).
6. **Calendar granularity:** is 1 real day ≈ 1 Wilds week right? It sets the channel re-roll cadence, the Convoy period and slip times in real hours ([§4.1](#41-the-wilds-year-new)).
7. **Unfinished Yard hulls at the Night:** broken up with nothing paid (current proposal), or partial Renown to contributors? The keel-laying cutoff should make this rare.
8. *(Resolved 2026-11-30, extended 2026-12-04: returning hands keep their persona, journal and life marks with skills reset; settlers kept on the **Retinue** also keep their skills, rusted. [§5.8](#58-the-retinue-new).)*
9. *(Resolved 2026-11: outposts strike and expeditions are recalled automatically; Left to the Night only by a confirmed late muster, [§4.2](#42-the-dusk--the-night-new).)*
10. **House ship:** name (great cog / holk / nef), fitting catalogue, and whether a House can ever own more than one.
11. **Heart-ironwood seasoning:** adopt the seasoning delay on the carrack mainmast line ([§10.1](#101-bill-of-materials)) or keep slip time as the only clock?
12. **Outpost numbers:** Notice rates and thresholds, `outpostStockCap`, Notice decay while unmanned, and whether a House has a hard cap on outposts or only the roster limit.
13. **The Table numbers:** tier bonuses, ration cost per character per day, and the well-kept House Renown cap ([§5.7](#57-food--the-table-new)).
14. **Repeat-order cap:** is 36 h right against the real check-in cadence? Should a House get an idle-alert digest rather than one alert per character?
15. **Beast numbers:** incubation, growth, training, clutch and plucking timings ([§8.4](#84-beast-timelines-new)); whether beast **grade** and inheritance are worth the complexity; whether the Hatchery (Tier III) arrives early enough for strider and shellback eggs to be useful by the halfway point. Options: a lower-tier hatchery (e.g. a Tier II brooding shed for medium eggs, the Tier III Hatchery for mossbacks), a **hatchery fitting** on the House ship ([§10.7](#107-the-house-ship-stretch-new)), or a Renown-bought **Outfit** item or Council request ([§4.3.2](#432-two-spending-windows-new)). Decide with the Sample Chronicle (workingQuestions E2).
16. **Scoreboard categories:** which category boards ship first, and how Yard shares are weighed for the Ships board ([§4.5](#45-the-hall-of-chronicles-scoreboard-new)).
17. **Scoreboard by standing:** show the main ranking in bands of lifetime Renown (proposal), and if so how many bands and where the lines fall? Or one overall ranking only ([§4.5](#45-the-hall-of-chronicles-scoreboard-new))?
18. **Renown payback:** how long a purchase should take to earn back its price, and how fast that should lengthen as a House buys more ([§4.3.5](#435-price-rules-diminishing-returns-new)). Check with the Sample Chronicle (workingQuestions E2).
19. **Heart ironwood as veteran content:** keep Lv. 60 (a kept hand's second year), or open it to fresh Houses some other way, e.g. a legacy or an Outfit item ([§6.1](#61-the-career-curve-new))?
20. **Rust & catch-up numbers:** 2 levels a Night and ×2 XP back to peak come from a toy model. Should rust hit every skill, or only skills the settler didn't work that year ([§5.8](#58-the-retinue-new))?
21. **Legacy numbers:** the share (30% placeholder), whether it splits across skills or goes to the best skill only, and whether `LEFT_TO_THE_NIGHT` leaves one ([§5.8](#58-the-retinue-new)).

**Decided (2026-11):** ironwood grades; feathered warm-blooded beasts (no torpor); indestructible, escalating Stewards; one City, outskirts in band 2; zero-control objective expeditions everywhere, scouting first; per-House lingering alert; solo builds all-or-nothing with a deadline at the Night; Rival race is bragging rights only; no free-form map notes; **a Chronicle is one Day (Thaw–the Dusk) ending at a fixed, published Night**; **Holds are built for the year (no masonry fortifications)**; **Renown is banked and spent on the Outfit, capped by hold space**; **solo builds need a Renown-bought slipway kit**; **solo hulls go on a permanent Fleet List**; **the House ship is the one thing that survives the Night (stretch)**; **outposts are claimed Sites with escalating Notice, raided non-lethally, and arrive after rivers**; **food is a House-level, bonus-only Table with ship's biscuit as an unlimited floor at the Hold; running out of rations away from home sends people home**; **every repeat order has a stop condition or stops after 36 h**; **five seasons (Thaw, Spring, Summer, Autumn, the Dusk) and no Winter**; **the keel is laid when the Keel line is filled, with per-class keel cutoffs; keels are old-growth, only the carrack mainmast is heart ironwood**; **one solo hull on a slipway at a time; no slipway limit at the Yard**; **outposts strike and expeditions are recalled for the last Convoy automatically**; **ironwood structures can be stripped for export**; **wild dens empty through the Dusk**; **the Rival in the City is traces only**; **the homecoming bonus stays, flat and near-universal, as a kindness to Houses that had a poor year**.

**Decided (2026-12-04):** **Renown is spent during a Chronicle (Council requests: delivered on the next Convoy, at a premium, from the same hold allowance as the Outfit) and in the Night (the Retinue, the Outfit, charter rights, House ship fittings)**; **three Renown ledgers: banked, lifetime (standing), this Chronicle (scoreboard)**; **Favor buys recruits, Renown buys standing, and neither buys the other**; **skills persist in people: the Retinue roll keeps named settlers with their skills; places on the roll come from standing, and bringing a kept hand costs a berth plus a retainer's fee that rises with skill**; **kept skills rust 2 levels a Night and come back at ×2 XP up to their peak (placeholders)**; **a death passes a legacy share of XP to one apprentice**; **Forerunners give a pre-done state at Thaw and never discovery credit**; **Council papers can buy any Tech tier**; **charter rights are few, tiered, capped, and never multiply yields or rates**; **the skill curve is designed for a career: Lv. 60 in a kept hand's second year, 99 a long tail**; **P4 rewritten, P11 added**.

**Decided (2026-11-30):** **one world per Chronicle for now, one stretch of coast, every player's House in it; several worlds later**; **one shared map with per-House knowledge; Sites are shared to find but claimed and worked per House, so nothing is contended (heart ironwood is scarce to find, unlimited once found)**; **the first discoverer gets a public credit, not naming rights (naming rights are a stretch, constrained builder only)**; **beasts breed from scratch each Chronicle and grow fast: a Thaw clutch is useful by the halfway point; beasts can die on expeditions and need training**; **the scoreboard ranks Renown earned this Chronicle, with category boards; it is also the GA fitness function**; **late joiners start at Thaw-state; leavers just stop**; **the fog rule: no seed, stream output or precomputed outcome is readable before the game reveals it**; **crew is free in the Dusk, on purpose**; **production chains are done last**; **every Hold is at the main Landing, in its own instance (several Landings are a stretch)**; **hull names are generated with no player choice; in the fiction the House's people name her**; **returning hands: a settler who went home or sailed can be re-hired with the same persona, journal and life marks, skills reset**; **the beasts winter in the City and those who stayed were tidied away (Hidden); the rare Night page is the one Stated trace**; **players are expected to decode the City: each true building type has its own salvage and Steward-presence profile, and scouts see only part of a building's features**; **First Folk signs are glyph sheets, a cipher players may crack, shown only as shape names**; **House names come from a constrained builder; honours on a House's arms are cosmetic rewards for Hall of Chronicles deeds**; **faith, oaths, law, name grammar, dates and the recurring NPC cast are in the flavour bible (§2.1–2.3, §4.5, §5.1, §7.6–7.7, §10.1–10.2)**.
