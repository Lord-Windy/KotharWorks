# Ironwood Wilds — Flavour & Setting Bible

*Companion to [IronwoodWildsMechanics.md](IronwoodWildsMechanics.md). This document holds **what the world is and how it sounds**: no numbers, no rules. Where a flavour fact drives a rule, it links to the mechanic. Names are tracked in the [Names Register](#11-names-register); entries marked † are still working names.*

**Version:** V1 (tagged 2026-11-24) · **Status:** early draft, actively being shaped. Review notes for V1: [workingQuestions.md](workingQuestions.md). See [§12 Open Questions](#12-open-questions).

---

## 0. Canon Levels

Every fact in this bible sits at one of three levels. Writers (and `libs/procgen` grammars) must respect them.

| Level | Meaning | Example |
| :--- | :--- | :--- |
| **Stated** | Players can read it plainly in game text. | The Homeland is an archipelago at war. |
| **Rumoured** | Characters believe and say it; it may be wrong. Different settlers believe different things. | "The Stewards are the old lords, still guarding their city." |
| **Hidden** | Designer-only truth. **Never** stated in any game text, journal, rumour, item name or API field. It only shapes behaviour and description. | The Stewards are household servant machines. |

**Hidden protects the text, not the player's inference.** The levels govern what the *game* says. They never try to stop the player working things out, and nothing is designed on the assumption that players won't guess. The player is in on the joke; the characters never are ([§7.7](#77-in-on-the-joke)).

---

## 1. Tone & Era

- **Era:** roughly the late 1200s – early 1300s, pushed slightly forward. Galleys, cogs, and the very first carracks; crossbows, bows, pole-arms, boarding axes, bucklers; **early cannon** (vase-shaped pots-de-fer throwing bolts and stones) that are new, expensive, unreliable and changing everything.
- **Mood:** cold, wet, grey, and tired. Sleet on slate, silt-grey rivers, tar and pitch, wet hemp, charcoal smoke, salt rime on iron. Mud is the default ground texture. Against that, the beasts are startlingly **beautiful**.
- **Low fantasy, zero magic.** Nothing supernatural exists. The only "impossible" things are the First Folk's city and what is in it, and those are technology the characters cannot recognise (see [§7](#7-the-city--the-stewards)).
- **People, not heroes.** Settlers are contracted labour, debtors, veterans and younger children of minor houses. Nobody is chosen.
- **Nobody builds to last.** Everything in the Wilds is for one year. The Night is coming, and everyone knows the date (see [§4.1](#41-the-day-and-the-night)).
- **Naming register:** plain, earthy compounds such as *Greywater, Hook-Ridge, Ashford, Pell Fen-Born*. **No apostrophes**, no Tolkien vowels, no Latin-sounding grandeur.

---

## 2. The Homeland

- **Never named.** Always and only *the Homeland*. Characters may name their home island or town; the polity itself has no name in any text.
- **An archipelago.** Hundreds of islands strung across the grey water: narrow straits, tidal races, harbour towns stacked up rock faces, every island living by the sea. Travel, trade and war all happen by ship.
- **A Noble Republic.** Ruled by a council of great merchant-noble families; offices are elected from among them, and the state is run like a trading house. Institutions are referred to generically: *the Council*, *the Arsenal* (the state shipyards), *the factors* (the Council's agents abroad).
- **Out of timber.** A century of war has stripped the islands of every tree worth cutting. The Homeland can still build ships — it has the yards, the shipwrights and the sailors — but it cannot grow them. This is why anyone is in the Wilds at all.
- **Households** are noble or merchant houses (often minor branches, or younger sons and daughters) holding a **charter** from the Council to work a stretch of the Wilds. A charter is a contract: deliver, or lose it.

### 2.1 Faith: the saints of the sea
- **One God, far off; the saints close by.** The Homeland prays to **the Maker†**, who made the sea and keeps the ledger of every soul, and who is far too great to be bothered with a leaking hull. For that there are **the saints**: islanders who died at sea, most of them drowned, and who stand between the Maker and the people still afloat. Every trade, strait and harbour has one.
- **Churches are built from ships.** An old hull broken up is roofed over a church upside down, keel to the sky, and the nave is still called *the hull*. The islands are short of timber for churches too. A parish that can't re-roof prays for the Wilds Houses by name.
- **Sin is debt.** A trading republic's faith keeps accounts. To die owing (money, work, a promise) is the worst death there is: an unpaid soul is **kept in the cold** until its account is settled. Idleness, ingratitude and oath-breaking are all debts by other names, which is why *"Hunger is a sin against the house that feeds you"* (`EARNEST`) is an ordinary sermon line.
- **The cold is the punishment.** The kept are held somewhere without sun or warmth until their account is paid. Every settler has heard it since childhood, which is why the Night frightens even the people who know it is only weather.
- **Demons** are the drowned who died owing. They walk the tideline in fog, asking for what they're owed, and the pious leave a crust and a copper on the strand for them. More than one settler suspects the Stewards are exactly this: something calling in a debt nobody remembers.
- **The dead.** On the islands the dead go to the sea in sailcloth with a stone at their feet. In the Wilds they get a **cairn** on high ground above the Breaking's reach, which is why the Memorial Roll is also called the Cairn. The City leaves no body: the settlers say the lost were *taken into the City*, and the chaplain buries an empty shroud.
- **Chaplains** sail with the Convoy and keep a chapel-tent at the Yard. They bless keels when they go down and hulls when they launch. Upriver, a settler does their own praying.
- **The Church has no settled word on the City.** Some preachers say the First Folk were struck down for their pride, some that they were saints, and the Arsenal would rather nobody said anything that slows the timber.

| Saint | Patron of | The story | What settlers do |
| :--- | :--- | :--- | :--- |
| **Saint Orla of the Nets** | Fishers, cooks, anyone who feeds others | Fed a besieged harbour from her own nets for a winter, and drowned mending them. | Grace before biscuit is said to Orla. Cooks keep a knot of net by the pot. |
| **Saint Brannoc** | Shipwrights, carpenters, keels | Built a boat in one night to carry his village away from raiders, and went down with the last of them. | A **Brannoc nail** is driven into every keel as it is laid. |
| **Saint Wenn of the Straits** | Pilots, river-readers, the lost on water | Read the same tide-race for forty years and was wrong once. | Pilots touch the water before a run and say her name. |
| **Saint Ide the Debtor** | Debtors, the bonded, the poor | A bond-servant who worked off her master's debt as well as her own, and drowned with the account square. | The debt-bound wear an **Ide penny** on a cord. |
| **Saint Fennick** | Marines, crossbowmen, anyone paid to fight | Took a contract from both sides in the same war and kept faith with each. A soldier's saint for a war without causes. | Bowmen scratch an F on the stock. |
| **Saint Ambry of the Lamps** | Travellers, the dark, homecomings | Kept a harbour light burning through a night-long storm until the last boat was in. | Lamps are lit to Ambry through the Dusk. The last Convoy's stern lantern is **Ambry's light**. |

**Sea-luck** (everyone, pious or not): never name a hull before her keel is down; put a coin under the mast step; don't whistle on the water, or you'll whistle up a wind; don't count the Convoy before her sails are in sight; and a teg that won't step into a boat knows something you don't.

### 2.2 Oaths, law & debt-bonds
- **Everything is a contract.** The Homeland is run like a trading house, and its law is the law of the ledger: who owes what to whom, sealed and witnessed. There is a court for everything and a clerk in every court.
- **Oaths are sworn on salt.** A pinch on the tongue, or a hand on the salt-box, before a witness. Salt keeps, and so should the word. A broken oath is a debt the soul carries.
- **The House oath.** Everyone who sails for a House swears for the year: *"Yours from the Thaw to the last Convoy, and what my hands make is yours."* It binds both ways: the House owes them their keep, their passage home and their pay. This is what duty means in the Homeland ([§3](#3-the-long-war)): a promise to particular people, for a particular term.
- **The charter** is the House's own oath to the Council, sealed at the Arsenal: a stretch of coast for one Day, against deliveries.
- **Debt-bonds.** A debtor who can't pay may sell their labour against the debt for a term. The factors buy bonds in bulk and assign them to chartered Houses, and a year in the Wilds is reckoned at **three years at home**, so the Wilds are full of people paying off a lifetime in a season or two. The House holds the sealed bond, and at homecoming a clerk marks off the year. **Dying in a House's service clears the debt.** *"The Wilds pay all debts,"* people say, and the Church is not happy about how many of them find it a comfort.
- **Justice in the Wilds.** The charter gives a House the **low justice** inside its own Hold: docked pay, the stocks, dismissal at the next Convoy. Hanging is reserved to the Yard's factor, who would rather not; a hanged man doesn't saw. *(Characters never commit crimes, [P1](IronwoodWildsMechanics.md#2-design-pillars), so this is prose for origins and journals only.)*
- **Deserters** have broken their oath and are outlawed by both Republics. They walk off in Spring and live as they can, and in the Dusk most of them buy a berth home under a borrowed name on whichever convoy will take them. The factors know, and don't look too hard, because hands are short. The ones who miss every convoy are the ones who stayed.
- **Free companies** are the honest version: crews who sell a contract a year at a time, to either Republic or to neither, and keep it to the letter. A company that raids a House this year may have guarded its cousins last year. Nobody takes it personally. *(Recurring companies: [§5.1](#51-recurring-voices).)*

### 2.3 Houses: names & heraldry
- **House names are places.** A House is named for the island, town or headland its family first held: *Ashford, Greywater, Slatecombe, Thornholm, Hollin Sound*. The grammar is a **root** and a **landform ending**, run together or as two words:
  - **Roots:** island plants, colours, stone, weather, birds and beasts: *Ash, Thorn, Hollin, Rush, Sedge, Alder, Grey, Black, Red, Slate, Flint, Chalk, Salt, Gull, Heron, Crane, Seal, Wether, Mist, Gale, Frost.*
  - **Endings:** *-ford, -water, -combe, -holm, -ey, -wick, -stead, -haven, -mouth, -ness, -scar, -sound, -gate, -hithe, -mere, -stow.*
  - In text it is always **House Ashford**. A family member is *Mara of Ashford*; a retainer is *an Ashford hand*.
  - A player picks their House name from this builder at registration, never as free text, for the same reason discovery names can't be free text: nobody puts a slur on a public Chronicle ([Mechanics §11.5](IronwoodWildsMechanics.md#115-first-discovery-credit-changed)).
  - Rival Houses use the same grammar. Their Republic is a mirror, and their names could be ours.
- **Arms.** Every House has arms, painted on its tents, its boats and its stern lantern. The bible describes them in **plain-English blazon** (real heralds of the period used a French jargon; ours don't): field, then division, then ordinary, then charges.
  - **Colours:** red, blue, green, black, purple. **Metals:** white (silver) and yellow (gold). *Never colour on colour, never metal on metal*: the one rule every herald enforces.
  - **Divisions:** halved (down the middle), parted (across), slantwise, quartered, chequered, barry (striped). Any line can be **wavy**, and islanders love it.
  - **Ordinaries:** a bar, a pale, a bend, a chevron, a cross, a saltire, a chief (a band across the top), a border.
  - **Charges:** island and trade things: anchor, oar, galley, cog, hook, hammer, axe, adze, key, ring, knot, bell, sheaf, eel, herring, gull, heron, seal, gannet, star, crescent, wave, tower, salt-box. **No Wilds beasts and no ironwood**: those have to be earned (honours, below).
  - **Examples:** *Halved blue and white, a black anchor over all.* · *Red, a white wavy bar between three yellow herrings.* · *Chequered green and yellow, on a black chief a white bell.*
  - **Mottoes** are short, plain and never Latin: *We Hold. · Pay What Is Owed. · Late but Whole. · Salt Keeps. · Ask the Water.*
- **Honours.** The Council grants **additions to a House's arms** for deeds entered in the Hall of Chronicles, and they stay on the arms from Chronicle to Chronicle: a **keel** for a hull built alone, a **heart-tree** for heart ironwood felled, a **mossback feather** for a mossback taken, a **teg** for the finest beast of a year, a **door without hinges** for the deepest delve, a **star** for a first discovery. Honours change how the arms are described, and nothing else. *(Which deeds earn which honour: [Mechanics §4.5](IronwoodWildsMechanics.md#45-the-hall-of-chronicles-scoreboard-new).)*

---

## 3. The Long War

- **Two Noble Republics, a hundred-plus years of war.** The enemy (the Rival†) is the Homeland's mirror: another archipelago, another council of merchant houses, the same ships, the same contracts, the same debts. Like the Homeland, it is never named.
- **No nationalism.** Nobody fights for a flag or a people. They fight out of **duty** (an oath to a house, a contract signed, a family that has always sailed) or for **money**. Hatred of the enemy is rare and slightly embarrassing; weary professionalism is normal. A settler may have a cousin who rows for the other side; free companies change employer between seasons.
- **Fought at sea.**
  - **Galleys:** oared, fast, manoeuvrable, coastal; built for ramming and boarding; need huge crews.
  - **Round ships — cogs, and now carracks:** sail-driven, high-sided, with fore and aft castles as fighting platforms for crossbowmen and archers, and lately for cannon. Slower and less manoeuvrable than galleys, but they carry more and fight from higher up.
- **Cannon changed the war.** Shot smashes an ordinary oak hull, and the **splinters** kill more crew than the ball does. Ironwood doesn't splinter; it takes shot like a slate wall takes hail. *Whichever Republic builds more ironwood hulls wins the next decade.* That is the stakes of every Chronicle.
- **Marines and sailors are mostly the same people.** Crossbows, short bows and longbows, boarding pikes, short spears, falchions, axes, grapnels and bucklers. Armour that drowns you is worse than no armour, which is why **hide armour that floats** (see [§6](#6-the-beasts)) is worth a fortune.

---

## 4. The Ironwood Wilds

- **A cold, unfeeling continent across the grey water.** Forest covers most of it, from the shoreline to the glaciers, and ironwood is common in it. Short grey summers, a sleet-bound Dusk, low cloud, high wind off the ice.
- **Ironwood** is slow-growing, grey-barked, resinous and extremely dense. Seasoned, it is close to rot-proof, hard to burn, and **does not splinter**; it dents and holds. It ruins ordinary axes.
- **Better the further in.** The coastal stands are young growth, already cut and re-cut. **Old-growth** ironwood upriver is big enough for galleys and cogs. Only the rare **heart ironwood** giants of the deep interior are tall and straight enough for a carrack's mainmast. *(Mechanics: [ironwood grades](IronwoodWildsMechanics.md#73-ironwood-grades).)*
- **Mineral wealth:** bog-iron in the fens, hematite in the crags, slate and good building stone everywhere, and saltpetre crusting the cave walls where the beasts den (for the powder the new cannon need).
- **The rivers are the roads.** Broad, braided, glacier-fed, fast and silt-grey. Their channels **shift week to week**: gravel bars walk downstream, banks collapse, fallen trees (sweepers and snags) block yesterday's channel, and ice clogs them in season. Charts go stale within a week. Most travel is by boat: poled punts, keelboats and river barges. A pilot who can *read the water* is worth more than a good smith.

### 4.1 The Day and the Night
- **Five seasons, then the Night.** The Wilds have **Thaw, Spring, Summer, Autumn and the Dusk**, and together they are called **the Day**. **There is no winter in the Wilds**: the cold comes with the Dusk, and after the Dusk comes the Night. The Homeland, far to the south, keeps the ordinary four seasons, and settlers still call the beasts' thick cold-weather feathers *winter plumage*. *(Mechanics: [the Wilds year](IronwoodWildsMechanics.md#41-the-wilds-year-new).)*
- **A charter runs for one Day.** Ships bring the Houses in with the Thaw, and **the last Convoy** takes them home before the Night. Nobody stays.
- **The Night.** This close to the ice, the sun goes and does not come back for months. The wind comes down off the glacier hard enough to strip a roof and cold enough to kill a sleeper before morning. The sea freezes, so no ship can come or go. A few have stayed: a crew that missed the last Convoy, a House sure its hall was stout enough. **None of them has ever been seen again.** The next spring's ships found nothing they could recognise.
- **The Breaking.** At Thaw the ice lets go all at once. Meltwater floods tear down the valleys, rivers jump their beds, and the coast is scoured to gravel. Last year's Holds are gone: a scatter of nails, a hearthstone, a ditch half full of silt. It doesn't matter, because nobody charters the same coast twice. The Council sends each year's Houses to a fresh stretch.
- **The year has a texture:**
  - **Thaw:** high brown water, sweepers in every channel, mud to the knee, beasts still in winter feathers. Tents go up and the first seed goes into the silt.
  - **Spring:** the water dropping, the silt drying pale on the flats, the beasts starting to turn. The first galley keels go down, and every House with a carrack in mind is racing to lay its keel before the season ends.
  - **Summer:** long grey days, glacier melt braiding the rivers, the beasts in moult and the pens being plucked. Expeditions push deep.
  - **Autumn:** rivers falling clear, the best travelling of the year, plumage coming in thick. The Rival grows brazen.
  - **The Dusk:** short days, rivers icing from the edges in, the beasts in full winter plumage, the best hides of the year for anyone who can still find them. The raiders are at their boldest. Everyone is counting days. Walls come down to be rafted to the Landing; slipways work by torchlight; the Convoy rides at anchor, waiting.
- **The Rival keeps the same calendar.** Both Republics arrive with the Thaw and race the same Night home.
- **Rumoured:** *"Where do the beasts go in the Night?"* As the Dusk draws on, the dens empty, the deepest first. *(Mechanics: [the dens empty](IronwoodWildsMechanics.md#82-plumage-seasons-replaces-torpor).)* Some say the beasts burrow and sleep; some say they walk north into the ice; some say they go to the City. *"The ones who stayed are in the City still."* (`SUPERSTITIOUS`) *"A wise House has its people home before the Dusk."* (`METICULOUS`) *"They found my uncle's cookpot the next spring. Good pot."* (`WRY`)
- **Hidden: the beasts winter in the City.** Its halls stay warm through the Night, and the beasts are part of the estate the Stewards keep ([§7.3](#73-the-truth-hidden--designers-only)), so as the Dusk wears on they walk in, deepest dens first, and the Stewards let them. The few who tried to winter watched the beasts go, followed them toward the warmth, and were **tidied away**. The Stewards were only doing their jobs. None of this is ever Stated. The rumours circle it, and `SUPERSTITIOUS` comes closest without knowing it.
- **Stated, once in a long while: a Night page.** Very rarely, a City scout brings out a single page in a Homeland hand, found somewhere the Stewards hadn't cleaned yet, dated in *weeks of the dark* ([§4.5](#45-counting-the-day)). It is never explained, never signed with a name anyone can trace, and never followed by a second page in the same hand. Master Vell ([§5.1](#51-recurring-voices)) writes one letter about it, and it's the only letter he ever writes without a theory. *(Mechanics: [the Night page](IronwoodWildsMechanics.md#113-the-city-new).)*
  - **Writers' rules:** the page is ordinary: cold, hunger, a quarrel, the beasts going past in the dark, the warmth. It stops mid-thought. It never shows a Steward doing anything to anyone.
  - *"Ninth week of the dark. Warm again in here, warm as a bakehouse. The slatebacks lie in heaps in the long room and don't mind us. Tam says if we keep to the beasts' end nothing will"*
  - *"The cold is like the sermons said. We follow the tegs now. They know where the warm is."*
  - *"Twelfth week of the dark, I think. I lost the count once. Edda went to find where the light comes from and"*

### 4.2 Holds: build for the year
- **No castles.** There isn't time to raise one, and the Night would take it anyway. A House arrives with charter-issue tents and whatever its hold carried, raises a timber hall, sinks a stone-lined cellar beneath it, and throws up a palisade.
- **Stone is for hearths, kilns, forges, footings and cellars.** No curtain walls, no keeps.
- **The proudest Holds stand behind an ironwood stockade.** It won't burn, and shot only dents it. But every trunk in the wall is a trunk not going home, and the Night takes the wall too.
- **So in the Dusk, the walls come down.** The trunks are pulled, trimmed and rafted down to the Landing for the last Convoy, just as the raiders are at their boldest. Strip the wall too early and there is nothing between the Hold and the torches; too late, and the trunks are still on the bank when the Convoy sails. *(Mechanics: [build for the year](IronwoodWildsMechanics.md#9-household-tech-tree-changed), [the Hold](IronwoodWildsMechanics.md#121-rings).)*

### 4.3 Outposts: build for the month
- **The Hold is where a House sleeps; the outposts are where it works.** A felling camp in a grove two days upriver, a weir across a side channel, a farmstead on the silt, a scrape of diggings in the fen. A few tents, a sawpit or a drying frame, a ring of sharpened stakes, and a boat pulled up on the gravel.
- **Silt flats.** The Breaking takes the coast, but upriver it leaves the terraces under a skin of fresh grey silt, and the silt is good. A House that sows barley and oats in the Thaw can reap them before the cold. One sowing, one harvest: there isn't time for a second.
- **Every camp is noticed eventually.** Smoke carries. The ring of an axe carries further. The first visitors are a pair of deserters watching from the treeline; then a Rival boat that goes past slowly; then a night of torches. A wise House works a camp hard and leaves before the torches come. A proud one stays a day too long. *(Mechanics: [outposts](IronwoodWildsMechanics.md#125-outposts-new).)*
- **Nobody dies for a woodpile.** Raiders want the timber and the stores, not a fight to the last man. When a camp is overrun its people are driven off, bruised and furious, and walk home along the bank. Behind them the stakes are pulled and the tents are burning.
- **Rumoured:** *"Three days at a camp is honest work. Four is asking for it."* (`METICULOUS`) *"They burned the weir. Took the eels, too. Even the small ones."* (`WRY`)

### 4.4 Food: the biscuit and the table
- **Ship's biscuit.** The charter ship unloads it by the cask: hard, grey, and there is always more of it. Nobody at a Hold goes hungry, and nobody is happy about it either.
- **A good table is worth more than it costs.** Fresh eel, slateback chops, barley bread, turnips, a pot of something with skink eggs in it: a House that eats well works well and is talked about well. The Council hears which Houses kept a good table, and it remembers.
- **Away from the Hold, you eat what you carried.** When the biscuit in a camp or a boat runs out, there is no heroics about it: the people pack up and come home.
- **Rumoured:** *"Biscuit again. I've started naming the weevils."* (`WRY`) *"Hunger is a sin against the house that feeds you."* (`EARNEST`)

### 4.5 Counting the Day
- **Settlers count in weeks.** A date is a season and a week: *"third week of Thaw"*, *"first week of the Dusk"*. Only the factors' clerks number the Day as a whole, writing *"the ninth week of the Day"* in ledgers and dispatches.
- **The Homeland week** has seven days: six counted plainly (*first day, second day…*) and the seventh, **Saint's Day**, kept for rest and church. The charter suspends Saint's Day in the Wilds. Nobody likes it.
- **A full date** is the day, then the week: *"Fourth day, third week of Thaw."*
- **The countdown.** Everyone knows when the last Convoy sails ([§4.1](#41-the-day-and-the-night)), and plenty of settlers count toward it instead: *"Eleven weeks to the Convoy."*
- **The year has a name.** The Homeland names each year for the Council's presiding First Councillor, by their House: *the Ashmere year*. Each Chronicle takes that name, drawn from the House-name grammar ([§2.3](#23-houses-names--heraldry)), and the Hall of Chronicles shows it beside the number.
- **The Night has no weeks.** The calendar stops at the last Convoy. Anyone who kept counting past it wrote *"weeks of the dark"*.
- **Voices date differently** (journal grammar):

| Voice | Habit | Example heading |
| :--- | :--- | :--- |
| `METICULOUS` | Full date and the countdown | *"Fourth day, third week of Thaw. Seventeen weeks to the Convoy."* |
| `STOIC` | The week only | *"Third week of Thaw."* |
| `WRY` | Whatever's on their mind | *"Biscuit day. They're all biscuit day."* |
| `SUPERSTITIOUS` | The week and a saint | *"Third week of Thaw, Saint Wenn keep us."* |
| `GRIM` | Weeks since landing | *"Ninth week ashore."* |
| `EARNEST` | Marks the Saint's Day nobody keeps | *"Saint's Day, third week of Thaw. Worked through it, as ordered."* |

*Units: these are Wilds days and weeks on the logical clock ([Mechanics §4.1](IronwoodWildsMechanics.md#41-the-wilds-year-new)). How many real hours a Wilds day takes is a mechanics question.*

---

## 5. Who Is in the Wilds

| Presence | What they are | How players meet them |
| :--- | :--- | :--- |
| **Chartered Households** | The players. Each holds a stretch of coast and a charter. | Never directly in conflict (zero PvP); they share the Landing, the Yard, the city map's rumours, and the public Chronicle. |
| **The Arsenal's Yard** | The Homeland's dockyard at the main Landing, run by a Council factor. | Households bring timber, iron, cordage, provisions — and people — to build ships there. |
| **The Rival's expeditions** | The enemy Republic, doing exactly what the Homeland does on the far side of the fens and crags. | Seen through rumours, raids on Holds, contested groves, burnt camps, and a public count of launched hulls. Never playable. |
| **Deserters & free companies** | People who walked off from either side and now answer to nobody. | Raiders, scavengers, occasional sources of rumour. |
| **The Beasts** | The Wilds' feathered, warm-blooded reptiles. | Hunted, captured, bred, plucked, ridden, and run from. |
| **The Stewards** | The pale figures of the First Folk's city. | The wall at the edge of the known world; see [§7](#7-the-city--the-stewards). |

### 5.1 Recurring voices
The Rival never appears in person, and no player ever talks to another. Continuity comes from a small cast who come back Chronicle after Chronicle in dispatches, letters and raid reports, so players get to know them. They are prose only: none has any mechanical effect.

- **The Yard factor** narrates Convoy and Yard dispatches on the Chronicle Wire. Each world gets one, drawn from a small fixed cast who come back year after year:
  - **Factor Odo Brisk†:** ledger-dry, exact to the nail, quietly proud of every hull. *"Received of House Ashford: forty old-growth, sound; nine, not. The Yard thanks House Ashford for the forty."*
  - **Factor Wenna Coyle†:** a pilot before she was a factor; blunt, salty, and fonder of the Houses than she will admit. *"Galley away on the morning tide, crewed by every fool who could hold an oar and a few who couldn't."*
  - **Factor Aldous Penhale†:** pious and anxious, prays over every Convoy, and reads out the Memorial Roll himself. *"Nine hulls this year. Saint Ambry light them home."*
- **Master Ennis Vell† of the Council's Cabinet of Curiosities** receives the curios and glyph sheets ([§7.6](#76-the-first-folk-themselves)). His letters come back on the Convoy, learned, delighted, warm and always wrong: *"The reliquary from House Greywater is the finest I have handled. Its hinged lid, and the crumbs within, confirm my view that the First Folk venerated bread."* (The bread bin of [§7.5](#75-rules-for-writers--grammars).) Players should look forward to his letters.
- **The free companies** come back by name in raid reports and rumours, each with a habit the reports mention. They change employer between Chronicles, and the reports say so without comment.

| Company | Habit |
| :--- | :--- |
| **The Lantern Company** | Raid only at night, and leave a lantern burning on the gatepost when they go. |
| **The Oarless** | Galley-rowers whose galley went down. They always take the oars. |
| **The Sixpenny Men** | The cheapest contract in the Wilds: badly armed and in no hurry. |
| **The Quiet Company** (Corin Hask, captain) | Polite, thorough, and gone before the alarm. |
| **The Wet Company** | Fen-men who come through the reeds, and smell like it. |
| **The Grey Penitents** | Deserters in sackcloth who pray before a raid and take only food. |

- **Rival hulls** have names too, from the same grammar ([§10.2](#102-ship--company-names)), and the Rival keeps its own fleet list across Chronicles. Dispatches name Rival hulls when they launch and when they are seen at war, and the same names come back year after year: *"The Rival carrack Black Mercy, launched in the Ashmere year, was seen off the Narrows."* In time a House's Fleet List ship and a Rival hull may meet in a dispatch. *(Stretch, with [Fleet List dispatches](IronwoodWildsMechanics.md#hull-names).)*

---

## 6. The Beasts

The animals of the Wilds are **reptiles, but warm-blooded and feathered**. Scaled legs and faces, cold patient eyes, and bodies wrapped in **silky, beautiful feathers**: dense, soft and layered against the cold. **None of them fly**; the feathers exist only for warmth. In a grey land they are the only colour: slate-blue, rust, moss-green, frost-white. Settlers who arrive expecting monsters write home about how lovely they are.

Their **feathered hides** are, frankly, **better than anything the Homeland can make**: warm, waterproof, light, and in the best cases tough as mail. Hunting them pays. Keeping them pays better: a penned flock can be **plucked each moult**, the way the Homeland shears sheep.

| Name | Role | Description |
| :--- | :--- | :--- |
| **Mossback** | Apex quarry; the prize hide | A monitor-like giant the size of an elephant or bigger, wrapped in **long, shaggy, moss-green feathers** that hang like a curtain of lichen and hide it perfectly among the old trees. Beneath the feathers the hide is studded with bony plates **honeycombed with air**. With its trapped-air down, mossback-plate armour **floats**. Marines will pay almost anything for it. Its bite festers. Killing one takes an expedition; capturing one takes a legend. |
| **Slateback†** | Common hide, meat & down | Cow-sized grazing lizards in herds along the gravel bars, slate-grey plumage over tough hide. Good leather, good down for jerkins and bedding, good meat. The bread-and-butter hunt and the first flock most Holds pen. |
| **Teg** | The dog that isn't a dog | Knee-high pack hunters with a russet crest and a tail-plume they flag to signal each other. Imprinted from the egg, they are fiercely loyal: they track with their forked tongues, guard camps, flush game, and can **taste iron in running water**. Every Hold wants a clutch. |
| **Strider†** | Riding mount | A long-legged, high-walking beast with a ruff of stiff feathers, picking its way through bog and shallows where a horse would founder. Bad-tempered, sure-footed. |
| **Shellback†** | Pack beast & living larder | Huge slow tortoises with feathered necks and limbs. They haul, they barely need feeding, and they live for months in a ship's hold, so ships carry them home as **live provisions**. |
| **Fen-skink†, river-turtles, eels** | Livestock | Egg clutches, meat, down, and fat for lamps and caulking. |

**Why bring them home alive:** the Arsenal wants breeding stock for hides and down it can't otherwise get. Homeland noble houses want the most beautiful of them for their menageries. Ships want shellbacks in their holds.

**Avoid:** flight, fire, venom-spitting, anything draconic or magical. These are animals: large, strange, gorgeous, entirely natural, as far as anyone knows.

**Hidden:** they *were* bred for this place. The First Folk shaped them for this climate, as livestock, as pets, and as the fauna of their parks. They are part of the city's estate, which is why the Stewards ignore them ([§7.3](#73-the-truth-hidden--designers-only)).
**Rumoured:** *"Nothing wild is this beautiful."* *"The feathers are too fine — someone kept these once."*

---

## 7. The City & the Stewards

### 7.1 What players see (Stated)
- Up the rivers lies **the City**: the one great ruin of the **First Folk**, and the only one on the continent. It is **vast**, far bigger than any charter can reach. Each year's coast faces a different **quarter** of it, whose outskirts begin in the middle reaches and whose heart lies far inland, near the ice. The Council issues a **map** of that quarter's streets on the first day. Every House has a copy, but nobody knows what any of the buildings *are*.
- The stone seems seamless and poured rather than laid. The halls are warm in the Dusk, and lit with no flame anyone can find. Doors have no hinges. Rooms are clean.
- Within it walk the **Stewards**: tall, pale, still-faced figures **made in the likeness of people**. They do not speak to intruders (or speak, politely, in no tongue anyone knows). They do not tire, do not bleed, and **cannot be killed**. Strike one down and it gets up again. Drive a few off and more come back. Stay too long and the whole quarter turns out. **They are why nobody gets very far into the City.**
- Expeditions are sent in with an objective and come back with a story. They might bring a few things out, or never come back at all.
- **The Rival goes in too.** Nobody ever meets them there, and there are never Rival dead to find, because the Stewards tidy up. What scouts find are traces, and only where the Stewards haven't cleaned yet: a chalk mark in a Rival hand, half scrubbed away; a scrap of Rival-cut feathered cloak caught on a railing. Rival names for City buildings drift back through deserters and captured papers and turn up as rumours on the Chronicle. *(Mechanics: [Rival traces](IronwoodWildsMechanics.md#114-scouting--map-labels).)*
- **The Stewards ignore the beasts.** A teg can wander a City street unmolested. A clever House eventually notices, and its people start going in **dressed as the local animals**, in feathered cloaks and crested hoods, shuffling along on all fours. This works far better than it has any right to.
- Things carried out of the City (**salvage**) are wondrous to colonists:
  - **Old steel**: vessels and plates of a metal no Homeland smith can match. Pots, pans and lids are hammered flat and riveted into **armour**; a marine wearing a refashioned stewpot as a breastplate is a familiar sight.
  - **Glass-stones**: brilliant coloured gems, shipped home as treasure.
  - **Curios**: objects that are plainly made but do nothing anyone can discover. They are shipped home for the Council's scholars to puzzle over.

### 7.2 What colonists believe (Rumoured)
No belief is ever confirmed. Each settler's temperament leans them toward one (the journal grammar uses it):
- *The Stewards are the First Folk themselves, deathless, guarding their city.* (`SUPERSTITIOUS`)
- *They are soldiers, and the City is a fortress.* (`STOIC`, `GRIM`)
- *They are ghosts, or saints, or demons.* (`SUPERSTITIOUS`, `EARNEST`)
- *They are something the First Folk made, the way we make clocks.* (`METICULOUS`, never more specific than this)
- *Who cares, the pans are good.* (`WRY`)

### 7.3 The truth (Hidden — designers only)
- The First Folk did not die out. **They left.** The City is what they didn't bother to take.
- The Stewards are **ordinary domestic and maintenance robots**: household and municipal staff, built to look like their owners. They are still doing their jobs: cleaning, repairing, tending, and **pest control**, keeping the City ready for owners who are never coming back. To them, humans are **vermin**, and an infestation that keeps coming back gets a bigger response each time.
- The beasts are part of the estate (livestock, pets, park fauna), so pest control leaves them alone. A human in a feathered cloak, moving like an animal, falls under the beast rule. The Stewards are **not very smart**: their rules are simple, and they can be gamed.
- Their "weapons" are **pest-control and maintenance equipment**. They are dangerous because they are strong, tireless, unbreakable, and utterly indifferent.
- All real knowledge lives in **systems built invisibly into the City**. Nobody can see it, so nobody can learn from it. Nothing truly dangerous is ever recovered, because nobody would recognise it or know how to work it.
- **Salvage is junk.** Old steel is kitchenware. Glass-stones are **plastic rhinestones**, and the Homeland pays for them as gems. Curios are appliances, toys and fixtures.
- **The buildings are ordinary modern buildings**: offices, flats, schools, a hospital, shops, a car park, a laundromat, a gym, a transit station.

### 7.4 Reading the City (the map labels)
When a scout reports on a building, the House map gets **a label written by that scout**, generated from what they saw and who they are. A modern reader can usually tell what the building really is from the description. The settlers cannot, and their labels are sincere, confident, and often hilariously wrong.

| What it really is (Hidden) | What the scout saw (Stated) | What goes on the map |
| :--- | :--- | :--- |
| Office block | *Glass cells in rows, each with a chair and a dead black window* | **"The Prison"** (`GRIM`) / **"A Counting-House"** (`METICULOUS`) |
| Multi-storey car park | *Bare floors stacked on pillars, ramps winding up, no rooms at all* | **"The Ramp Fortress"** |
| School | *Small chairs in rows facing one wall; coloured pictures, badly drawn* | **"Barracks for Children"** / **"A Shrine"** |
| Laundromat | *A row of round iron altars, each with a glass eye* | **"The Temple of Round Altars"** |
| Gym | *Benches with weights chained to them; machines for pulling and pressing* | **"The Torture House"** |
| Shopping centre | *A great hall of empty stalls under a glass sky* | **"The Market of the Dead"** |
| Hospital | *Narrow beds on wheels, curtains on rails, everything white* | **"The Hall of the Dying"** (sometimes accidentally right) |

Rules:
1. **Descriptions are honest, labels are guesses.** The description must let an attentive modern reader infer the truth; the label must never use the true word.
2. **Labels differ by scout.** Two scouts, or two Houses, can label the same building differently. Rival labels spread as rumours on the Chronicle.
3. **Sometimes they're right by accident.** Not often.
4. **First to find it gets the credit.** The House that first discovers a building or a place in the Wilds is entered in the Chronicle as its finder, and every House that finds it later sees *discovered by House Ashford* on its map. The place keeps the name the world gives it (*the Ramp Fortress*, *the Drowned Reach*, *the Temple of Round Altars*), following the naming register in [§1](#1-tone--era). *(Stretch: the finder names it, from a constrained name builder only. [Mechanics §11.5](IronwoodWildsMechanics.md#115-first-discovery-credit-changed).)*

### 7.5 Rules for writers & grammars
1. **Modern concepts stay out of the text.** The characters don't have them, so the text doesn't either. This is enforced in two parts:
   - **Lint list (hard ban).** Words with no period meaning. They must never appear in any game text, journal, rumour, label, item name or API field, and a grammar test fails the build if one does: *robot, android, automaton, computer, program/programme, plastic, electricity, electric, battery, technology, car, car park, laundromat, gym*, and their equivalents.
   - **Meaning rule.** Words that are fine in period use but must **never be used for City things or the Stewards**: *machine, mechanical, engine, power, office, school, hospital, shop, station*, and any true building archetype. "Offices are elected" and "the Council's power" are fine; "a Steward machine" and "an office block" are not. This one needs a human (or a reviewing agent) to read for it.
   - *Later version (stretch):* grow both parts into a **period dictionary**: modern word → period equivalent (or "no equivalent: describe the effect"), with the canon level each entry may appear at. Not needed for the first release.
2. **Describe effects in period terms**, never causes: *"a sound felt in the teeth rather than heard"*, *"a sweet grey fog that closed the throat"* (fumigation), *"by morning the floor was clean, and Jory was gone"*.
3. **Stewards tidy up.** The fallen are never found again. There are no bodies to recover and nothing to loot from the dead.
4. **Stewards never leave the City.** They evict; they do not pursue beyond its edge, and they never come to the Holds. (Behaviour stated; the reason is hidden.)
5. **Stewards are unhurried, never angry.** Even at their worst they are calm, polite and thorough, like a cleaner who has found mice.
6. **Let the irony be quiet.** A spoon worn as an amulet. A shipment of "rubies" earning a House a commendation. A scholar's letter from the Homeland thanking a House for "the reliquary" (a bread bin). A crossbowman crawling past a Steward in a slateback cloak, and the Steward politely stepping around him. Never wink at the player.

### 7.6 The First Folk themselves
- **They were people.** Everything in the City is made to a person's size: doors, stairs, chairs, cups, beds. Small chairs mean children. The Stewards are made in their likeness, but the Stewards are all alike, and the First Folk weren't.
- **Pictures truer than paint.** The City is full of them: on walls, behind glass that won't break, twenty feet high across the fronts of the market halls. They show **ordinary-looking people** (old and young, dark and fair, fat and thin) in strange close-fitting clothes, smiling at nothing and holding up things nobody can name. The same smiling face turns up street after street.
- **Deep in, a few pictures move.** Very rarely, a scout in the core reports a window in a wall where the same woman laughs at the same thing, over and over, lit with no flame. Nobody explains it and nobody can carry it out.
- **Their writing is on everything.** Signs over doors, letters on walls, marks on the bottom of every pot. Nobody in the Homeland can read a glyph of it. Scouts copy what they see, and the copies (**glyph sheets†**) go home on the Convoy to Master Vell and the Council's scholars, who argue about them by letter ([§5.1](#51-recurring-voices)). In text, glyphs are only ever described by their shapes: *a sign of six glyphs: hook, ring, ring, ladder, bar, comb*.
- **Some little pictures, though, anyone can half-understand:** a little running figure over a door, glowing green; a figure in a skirt and a figure without one on neighbouring doors; a cup with steam coming off it. Scouts describe them faithfully, and the labels guess.
- **What colonists believe (Rumoured):**
  - *They were giants.* Nobody who has sat in a First Folk chair believes it, and people say it anyway.
  - *They were us, before the Flood, and they were drowned for their pride.* (`EARNEST`, and plenty of preachers)
  - *They went into the ice, and they're sleeping there.* (`SUPERSTITIOUS`)
  - *They are the Stewards. The pictures are what they looked like before.* (`SUPERSTITIOUS`, `GRIM`)
  - *They kept accounts. Look at all those little cells.* (`METICULOUS`)
  - *They went somewhere better and didn't bother taking the spoons.* (`WRY`, and right by accident)
- **Hidden:**
  - The pictures are photographs and advertising, and the moving ones are screens the City's hidden systems still run.
  - The script is a **letter-for-letter cipher of English**: a fixed alphabet of shapes, one per letter. A patient community can crack it from glyph sheets, and that is allowed ([§7.7](#77-in-on-the-joke)). Most signs are trade names (seeded nonsense words), and many are damaged or half fallen; only some carry a plain word (*LAUNDRY*, *EXIT*). Cracking the script **helps** a House read the City and never **solves** it.
  - Because glyphs only ever appear as shape names, the [lint list](#75-rules-for-writers--grammars) never sees a modern word. A decoded word must never appear in any game text.

### 7.7 In on the joke
- **The player knows; the characters never do.** Modern players will see that the Stewards are machines within minutes, and a community wiki will map the features to building types within a week. That is the point. The fun is watching sincere people be wrong about something you can see plainly, and being right yourself.
- **Hidden protects the text, not the inference** ([§0](#0-canon-levels)). The canon levels bind what the game says. They never try to stop the player working it out.
- **So decoding is a skill.** What a building really is decides what is worth taking from it and how hard the Stewards guard it ([Mechanics §11.3](IronwoodWildsMechanics.md#113-the-city-new)). Flats are full of old steel, the market halls are full of glass-stones, and the glass-celled counting-houses hold curios and little else. A House that reads the features well picks better targets and loses fewer people. A House that goes by its scouts' labels is going by guesses.
- **The characters stay sincere.** Nothing a player works out changes what their settlers say. A House that has cracked the glyphs still has a scout who writes *the Temple of Round Altars*, and that is the joke.

---

## 8. What the Homeland Needs (Exports)

- **Ships, above all.** A ship is the most complicated thing this age can build. It isn't just a hull: it is ironwood frames and planking, iron fittings and anchors, cordage and sailcloth (or oars and rowing benches), pitch and tallow, stores, perhaps a cannon or two. Above all it is **a crew**: people who must be fed, housed, trained and armed before the ship sails. **Sending a ship home means sending people home.**
- **Ships take time.** A galley wants a season on the slip, a cog two, and a carrack three. A carrack's keel has to be down by the end of Spring or it won't swim before the Night; a carrack laid on the last day of Spring goes down the ways on Night-eve, with the Convoy waiting for her. The Arsenal is famous for working from pre-cut parts, and the Yard does the same.
- **The keel is the commitment.** Nobody counts a ship as begun until her keel is down, and a keel is old-growth timber hauled from the middle reaches. Only a carrack's mainmast must be heart ironwood.
- **The Yard** at the main Landing is where ships are built in common. Any House may bring materials and people. Each launch is entered on the public Chronicle with its muster roll and the Houses that built it. A ship is named by the people who built her, and her name goes on the Chronicle with her. Late in the year the Yard lays down nothing it can't finish, and the last galley out is crewed by everyone who could hold an oar.
- **Built alone.** A proud (or reckless) House may try to build an entire ship, crew and all, on its own slipway. A slipway needs a **slipway kit**: a master shipwright's chest of tools, the launching ways, and the Arsenal's warrant to build. The Council only grants these to a House with the standing to deserve them, and the kit fills most of a charter ship's hold. A House saves for years to try it. A slipway holds one hull at a time, so a House that wants a carrack lays its keel the moment the ways are clear. If the ship launches, the House's name is on every dispatch and the hull goes on the House's **Fleet List** for good. Years later a dispatch may still mention her (*"the Grey Heron, built alone by House Ashford, took a Rival cog off the Narrows"*). If it fails, the Council credits the House with nothing.
- **Direct consignments** go home on the scheduled **Convoy**: timber, iron, finished arms, mossback-plate, hides and down, live beasts, poultices and medicines, and salvage. **The last Convoy** sails on the eve of the Night, and everyone goes home with it.
- **Supply Favor** is the Council's ledger of what a House has delivered. It buys fresh settlers off the next ship.
- **The race with the Rival** is a matter of pride. Dispatches compare the season's launches, and nobody is paid for winning.

### 8.1 The House ship
- A House that has built a great merchantman of its own (a **great cog†**) keeps her. She is the **one thing the House built that outlasts the Night**, because she isn't there for it: she sails home before the ice and comes back with the Thaw.
- She anchors off the House's coast as its first hall and strongroom, so her people sleep aboard while the tents go up around everyone else's. Over the years she is fitted out: a shipwright's loft, a forge on deck, pens below, a deeper hold. She is too big for the rivers and never goes up them.
- Her sailors are Homeland hands who come with the ship, not the House's settlers. *(Mechanics: [the House ship](IronwoodWildsMechanics.md#107-the-house-ship-stretch-new).)*

---

## 9. Chronicles (Seasons) in the Fiction

Each **Chronicle** is **one Day of the Wilds**, Thaw to the Night: a year of the Long War, with a fresh charter, a fresh stretch of coast, a fresh quarter of the City, and a fresh state of the war. **Myth Flags** describe that year: how hard the Rival is pushing, what the Homeland is short of, what is stirring in the interior, whether the Night comes early, and what the Dusk brings.

The Night ends every Chronicle, and the Breaking wipes the coast clean. What a House carries forward is its name, heraldry and Hall of Chronicles, its **Fleet List**, its **House ship** if it has one, its **retinue**, and its **standing with the Council** (Renown†). Standing is spent like coin, and the Council keeps the accounts. A House that delivered well is granted more of the next charter ship's hold: more hands, better tools, a hall frame instead of tents, copies of the Arsenal's pattern-books, and in time a slipway kit. Over the years it earns **charter rights** too: its own records office, a trade its recruits are drilled in, a clerk at the Council who answers its letters faster. The hold is only so big, though, so even the proudest House starts each year with mud on its boots. Its goods and buildings do not carry forward. *(Mechanics: [Renown](IronwoodWildsMechanics.md#43-renown-changed).)*

**Letters to the Council.** A House need not wait for the Night to spend its standing. A letter goes home on one Convoy, and the answer comes out on the next: pattern-books, a crate of Arsenal tools, a retainer sent for by name. The clerks charge for haste, and whatever comes out still has to fit in the tonnage the charter allows. *(Mechanics: [Council requests](IronwoodWildsMechanics.md#432-two-spending-windows-new).)*

**Forerunners.** Before the Houses sail, the Council's pilot boats go out to sound the Breaking, and a House with standing can put a few of its own people aboard. They are on the beach to meet the charter ship with the tents up and the fire lit. They are pilots' guests, not explorers: whatever they find is the House's to use, but nobody credits a discovery to a pilot boat. *(Mechanics: [Forerunners](IronwoodWildsMechanics.md#433-the-outfit).)*

**The retinue.** Everyone goes home on the last Convoy, and over the Night a House keeps a few of its people **on retainer**: named settlers on the House's roll who winter at home and sail again in the Thaw, each swearing a new oath on salt for a new Day. They come back **out of practice**, because what they learned in the Wilds was learned on ground the Breaking has since scoured away. But the hands remember, and within days they are themselves again. The best of them are expensive: a master sawyer knows what she is worth, and so does every House that wants her. A settler who sailed as crew can be kept too, with a muster to talk about.

**Returning hands.** A House may also write for anyone who served it before and is not on its roll: the same person, with their journal, their scars and their memories, but starting again from what they knew at home.

**Legacies.** The dead and those left to the Night never come back. What they leave is a **legacy**: their notes, their tools, and an apprentice who worked at their elbow and now knows part of what they knew. *(Mechanics: [the Retinue](IronwoodWildsMechanics.md#58-the-retinue-new).)*

---

## 10. Voices: Origins & Temperaments

**Origins (why they crossed)**, re-cut for the naval setting:
*Disgraced galley-sergeant · Debt-bound Arsenal sawyer · Oarsman whose galley went down · Widowed caulker · Third-born child of a minor House · Crossbowman whose contract ran out · Exchanged prisoner of war · Quarry-mason from a treeless island · Ropewalk apprentice · Salt-marsh fowler.*

**Voice archetypes** (unchanged): `STOIC`, `WRY`, `GRIM`, `SUPERSTITIOUS`, `EARNEST`, `METICULOUS`.

**Habit facets**, examples:
*notches tally-marks into tool hafts · won't sleep under First Folk stone · hums rowing cadences at the bellows · talks to the tegs · keeps a moulted mossback feather in their hat · complains whenever the sleet sets in · keeps a City spoon on a cord · counts the days to the last Convoy on a knotted string · swears they'll winter here one year · taps every biscuit on the table before eating it · keeps a pouch of silt-barley seed "for luck" · wears an Ide penny and touches it when the factor's name comes up · leaves a crust on the tideline every Saint's Day · copies First Folk glyphs onto anything flat.*

### 10.1 Personal names
Settlers are islanders, and their names are short, plain and a little worn, like their boots.
- **Given names** come from one shared pool, mostly one or two syllables: *Pell, Mara, Jory, Wenna, Odo, Hal, Tamsin, Bran, Edda, Corin, Gil, Nell, Ysse, Aldo, Kit, Maud, Rook, Sabe, Tobin, Hesk, Lark, Doran, Ulla, Merrit, Sef.* Children are often named for saints (*Orla, Brannoc, Wenn, Ide, Ambry*).
- **Commoners** have a given name and a **byname** that says something about them:

| Byname kind | Form | Examples |
| :--- | :--- | :--- |
| **Place** | Where they're from, as a compound | *Pell Fen-Born, Mara Saltcombe, Edda Ness-Side* |
| **Trade** | What they do, or did | *Jory Caulker, Wenna Ropewalk, Hal Sawyer, Tam Netter* |
| **Parent** | *-son* or *-daughter* on a parent's given name | *Corin Halson, Nell Maudsdaughter* |
| **Nickname** | Something people noticed | *Gil Two-Coats, Bran Long-Oar, Maud Quiet, Kit No-Luck* |

- **Gentry** (younger children of minor Houses) take *of* and their House: *Ysse of Thornholm*. Only gentry are ever *of* a House.
- **Origin weights the byname:** a debt-bound Arsenal sawyer is likely *Hal Sawyer*; a salt-marsh fowler is likely *Lark Fen-Born*.
- **Titles:** none in common speech, except **Master/Mistress** for a guild master or a scholar, **Factor** for the Council's agents, and **Captain** for a free company's leader.
- **Hyphens yes; apostrophes never inside a name** (an ordinary possessive is fine: *Pell's Ramp Fortress*).
- **Rival names** use the same pool and grammar. A captured Rival paper reads like a Homeland one, which unsettles people.
- **Generator rules:** two characters in a House never share a given name (re-draw), and a byname never repeats a House name.

### 10.2 Ship & company names
- **Hulls** ([Mechanics: hull names](IronwoodWildsMechanics.md#hull-names)) are named the way sailors name boats: *the* + a colour or quality and a bird or beast, a virtue, a saint, or a plain homely thing: *the Grey Heron, the Slow Mercy, the Good Debt, the Saint Wenn, the Patience, the Salt Kettle, the Late Gull, the Iron Hen, the Stubborn*. Never grand, never Latin.
- **Rival hulls** use the same grammar. Nothing in the name says Rival; only the dispatch does. *(The Black Mercy and the Grey Crane could as easily be ours.)*
- **Free companies:** *the* + a noun or colour + *Company*, or a plural nickname: *the Lantern Company, the Oarless, the Sixpenny Men*. The recurring cast is in [§5.1](#51-recurring-voices).
- **Places and Sites** follow the register in [§1](#1-tone--era): *the Drowned Reach, Hook-Ridge, Greywater*.

---

## 11. Names Register

Change a name here first, then sweep both documents.

| Thing | Name | Status |
| :--- | :--- | :--- |
| Home polity | **the Homeland** | Final (never named) |
| Enemy republic | **the Rival** (design) / *"the other Republic"* (in-world) | Working† |
| Old civilisation | **First Folk** | Final |
| Their ruin | **the City** (one per world) | Working† |
| Ruin robots | **Stewards** | Final |
| Elephant-size hide beast | **Mossback** (moss-green feathers) | Final |
| Dog-equivalent | **Teg** | Final |
| Riding mount | **Strider** | Working† |
| Pack tortoise | **Shellback** | Working† |
| Common grazer | **Slateback** | Working† |
| Shared shipyard | **the Yard** (the Arsenal's Yard at the Landing) | Final |
| Scheduled transport | **the Convoy** | Final |
| Salvage gems | **glass-stones** | Working† |
| Carry-over standing | **Renown** | Working† |
| The habitable year | **the Day** (Thaw, Spring, Summer, Autumn, the Dusk; no Winter) | Final |
| The killing season | **the Night** | Final |
| Last season of the Day | **the Dusk** | Working† |
| Thaw floods that wipe the coast | **the Breaking** | Working† |
| Final sailing home | **the last Convoy** | Final |
| Renown-bought starting kit | **the Outfit** | Working† |
| Settlers kept between Chronicles | **the Retinue** (on the House's **roll**; one is a **kept hand**) | Working† |
| What keeping one costs | **retainer's fee** | Working† |
| Mid-Chronicle Renown purchase | **Council request** (in the fiction, a *letter to the Council*) | Working† |
| Permanent Renown perks | **charter rights** | Working† |
| Pre-done Thaw work | **Forerunners** | Working† |
| What the dead pass on | **legacy** (to an **apprentice**) | Working† |
| Permanent register of solo hulls | **the Fleet List** | Working† |
| A House's own merchantman | **great cog** (alt. *holk*, *nef*) | Working† |
| Worked camp away from the Hold | **outpost** (kinds: felling camp, diggings, weir, farmstead, grazing run, saltpetre works) | Working† |
| Fertile ground left by the Breaking | **silt flats** | Working† |
| Outpost escalation | **Notice** | Working† |
| Unlimited baseline food | **ship's biscuit** (not *hardtack*, which is a much later word) | Working† |
| House-level food tier | **the Table** | Working† |
| The distant God | **the Maker** | Working† |
| Intercessors | **the saints** (Orla, Brannoc, Wenn, Ide, Fennick, Ambry) | Working† |
| Weekly rest day | **Saint's Day** | Working† |
| Chronicle year | **the *Ashmere* year** (named for the First Councillor's House) | Working† |
| Wilds burial / Memorial Roll | **the Cairn** | Working† |
| Copied First Folk signs | **glyph sheet** | Working† |
| Rare wintering find | **the Night page** | Working† |
| Re-hired settler | **returning hand** | Working† |
| Additions to arms | **honours** | Working† |
| Yard narrators | **Factors Odo Brisk, Wenna Coyle, Aldous Penhale** | Working† |
| Council scholar | **Master Ennis Vell** of the Cabinet of Curiosities | Working† |

---

## 12. Open Questions

*No open flavour questions as of 2026-11-30. Resolved:*

1. *(Resolved 2026-11-30: "bred for this place" stays Hidden; players only ever suspect it (Rumoured). [§6](#6-the-beasts).)*
2. *(Resolved 2026-11: the Rival goes into the City, as traces only. [§7.1](#71-what-players-see-stated).)*
3. *(Resolved 2026-11-30: keep* the Council, the Arsenal *and* factors *as generic names. [§2](#2-the-homeland).)*
4. *(Resolved 2026-11-30: yes, grim land and lovely beasts is the tone. [§1](#1-tone--era).)*
5. *(Resolved 2026-11-30, with 7: the beasts winter in the City's warm halls (Hidden). [§4.1](#41-the-day-and-the-night).)*
6. *(Resolved 2026-11-30: returning hands, with the same persona, journal and life marks, and skills reset. Extended 2026-12-04: settlers kept on the House's retinue keep their skills, out of practice for a few days. [§9](#9-chronicles-seasons-in-the-fiction).)*
7. *(Resolved 2026-11-30, with 5: those who wintered followed the beasts into the City and were tidied away (Hidden). The one Stated trace is the rare Night page. [§4.1](#41-the-day-and-the-night).)*
