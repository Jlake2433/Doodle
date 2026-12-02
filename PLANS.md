# Parked plans

Decisions we've agreed on but haven't built yet. We're finishing the Stone Age first.

## Great minds (switched off for now: `GREAT_MINDS = false` in game.js)

- Great minds are not a Stone Age thing. Early on, a tribe gains research on its own and stays insulated.
- Later, peoples leak knowledge to each other through trade, and great minds push research forward.
- A great mind **masters a field the people already know**; they don't unlock it. For example, after agriculture is known, a farming genius dominates that field.
- While they live:
  - their own people get **+25% research** in that field
  - the rest of their **continent** gets **+10%**
- Continents are the standard ones: Europe, Asia (including the Middle East), Africa, North America, South America, Oceania.
- Sharing across a continent should depend on good trade relations. To be designed later.
- **World history:** only the dominant mind in a field, meaning the greatest living one anywhere, is remembered. Everyone else stays in their own people's history.

## World history: who counts as notable

- **Conquerors (Alexander level)** (built): within one lifetime, they break 3 peoples (capital taken or people destroyed), triple their people's land, and rule the greatest realm in the known world.
- **Empire founders** (built): only if their empire is the greatest realm in the world.
- **Nation founders**: not notable (removed).
- **Faith founders** (built, cosmetic): they appear in the place they really lived. They should **belong to whoever holds that land** and bring traits that matter while they live. The traits are still to be approved (see below); Muhammad will need special care.

## Founder traits (built)

Each founder appears in the place they really lived, among whoever holds that land (or the nearest people), and shapes that people for their real years of teaching. You get a popup when one appears in your land and when they die.

| Founder | Where | Years | While active |
|---|---|---|---|
| Moses | Canaan | 40 | Lawgiver: steadier people (elders +6, commoners +4); customs and government change twice as easily |
| Zarathustra | Bactria | 35 | Prophet of order: steadier people; they lean devout |
| Mahavira | Bihar | 30 | Non-violence: much calmer people; army at 80% |
| Siddhartha Gautama | Bodh Gaya | 45 | Enlightened teacher: more content; the faith spreads to neighbors |
| Confucius | Qufu | 25 | Teacher of order: steadier people; research +10% |
| Laozi | Luoyang | 30 | Sage of the Way: more content; food +5% |
| Jesus of Nazareth | Galilee | 3 | Preacher of mercy: happier commoners; the faith spreads widely |
| Muhammad | Mecca | 22 | Prophet and war leader: army at 150%; conquered peoples often take up the faith |
| Guru Nanak | Punjab | 30 | Teacher of equality: happier commoners; martial spirit rises |
| Martin Luther | Wittenberg | 29 | Reformer: research +10%; upheaval in the church (elders −10) |

The faith's birthplace takes it up (AI peoples). Muhammad will need more special care later.

## Military (Stone Age core built; the rest later)

**The rule for the whole game: you can't be great at everything.** A war-focused people can terrorize a region for generations, but it pays in growth, knowledge and economy. Eventually it stagnates and crumbles.

Built (Stone Age):
- Power = warriors × warrior level. The level is an exchange rate: a level-9 warrior is worth 9 level-1 hunters, and dies taking them down. Base levels: fields 0.8, hunters 1, trained 2, warrior upbringing 3. Later: professionals 4–5, Spartan training about 6.
- Level multipliers: gear (stone 1, spears and bows up to 1.2, then each age's arms), fed (hungry 0.6 to well fed 1.1), training grounds (up to 1.2), martial spirit (0.9–1.2), war weariness, the chief's skill.
- Odds follow the power ratio: equal is 50/50, 2:1 about 85%. Outnumbering more than 5:1 always keeps at least a 20% chance.
- Losses follow the exchange rate: the winner loses roughly the fallen enemy's power ÷ the winner's level, rolled between half and all of it.
- The commander decides retreats. Each chief rolls nerve (how readily he pulls back), hold (how long he fights on when losing) and judgment (how well he reads the odds). He may pull back after the first clash even when he could have won.
- Wars become possible once hunting lands meet (claimed land plus scout range), not only borders.
- Quality comes from:
  - how warriors are raised (a custom): hunters' skills, every hand in the fields, trained warriors, a warrior upbringing
  - being fed: hungry ×0.7, well fed ×1.05
  - martial spirit
  - training grounds
  - war weariness
  - the war chief (ordinary in the Stone Age: ±15%)
  - plus the existing government, culture, tools, funding and stability
- War-focus costs:
  - how warriors are raised changes growth and research: a warrior upbringing gives ×0.82 growth and ×0.88 research
  - a warrior share above 15% also cuts growth and research
- Battles per quarter: campaign seasons (winter rarely, summer up to 3 per war); a band is ready again after a season or two.
- War chiefs keep a win/loss record for later.

To do (later ages):
- Expand the strength ratio (agreed to revisit).
- Legendary figures: generals and rulers roll attributes (tactics, ferocity, logistics, charisma; administration, diplomacy, ambition). The rare brilliant roll becomes a terror. They're remembered only by record:
  - undefeated in the field: 10+ wins at a 75%+ rate
  - giant-slayer: 3+ wins against an army twice their size or the greatest realm
  - scourge: 5+ settlements sacked or raided, or great tribute taken, from much bigger peoples
  - defender: threw back a much larger invader
  - conqueror: the Alexander-level bar
- **Tactics (later ages):** the leader decides how much of the army's quality gets used. A poor general blunders often: ambushed, outflanked or caught in bad ground, his army fights at half strength or worse. A brilliant one lands masterstrokes for double strength or more. A great general with a great army is your Alexander. Stone Age chiefs stay simple.
- When they die, their people's power drops.
- Organized armies and military buildings (barracks, armories) in later ages.
- Expand the customs that shape a military.

## Survival period (built)

- The first ~400 years are about surviving. About 2,000 tribes start out, spread over all livable land: thickest on fertile lowlands and plains, thin in forest and steppe, rare in deserts, tundra and mountains. No two start closer than 5 map units.
- Hard years (about 10% a year per tribe, 1–3 seasons): drought, brutal winters (cold lands), sickness (worst in big villages), failed hunts. Stores, warmth, health, healers, water and a food surplus soften them.
- AI tribes roll a hidden competence; about 30% are poorly led and suffer far more in hard years.
- A tribe collapses if it falls below 45% of its peak for 6 years, or under 12 families. About 70% of its families survive and scatter:
  - They split into 2–4 bands (one if only a handful are left), each heading a different way.
  - Each band joins the best people it finds in its direction within about 60 units, as a minority people.
  - A band with no one in its direction is lost on the road.
  - If refugees reach you, you're told.
- Temperament toward outsiders, rolled per AI people:
  - about 50% keep to themselves (relations drift toward −15)
  - about 30% are wary (no pull either way)
  - about 20% are friendly (with another friendly people, relations drift toward +60 at about 2 a year; with a wary people or you, toward +35 at about 1 a year)
  - It shows in the World tab.

## Scarcity wars (built)

- A tribe short of land or food is more willing to fight its neighbors:
  - crowded land (hemmed in by neighbors)
  - hunger
  - a drought, or the game leaving its lands
- The shorter it is, the less hostile relations need to be, the worse odds it will accept, and the likelier it is to strike. It still needs its lands (or hunting grounds) to touch the target's.
- Scarcity also sours relations between touching neighbors: they compete for the same land.
- When a tribe attacks you out of need, the declaration says why.

## Merge requests (built)

- A small tribe (under 40 families) in real trouble can ask a nearby neighbor to take it in. Real trouble means it has shrunk below 75% of its peak, gone hungry for a year, or is losing a war.
- It only asks:
  - a people with "Warm" relations or better (above +20)
  - within about 15 map units
  - not at war with it
  - bigger than itself
  - not struggling too (the player is always a candidate)
- Only the struggling tribe can ask. It asks about 30% of years while it struggles, and waits 10 years after asking.
- AI peoples accept more readily the warmer their relations are. You get a popup and take them in or refuse.
- On joining, its villages become the other people's and its families live on as a people of their own among them, under that nation's policy for minority peoples.
- Merging is jumping to another ship before yours sinks; collapsing is swimming away. A tribe asks to join only while it can still choose, and only a friendly neighbor. In a 100-year test, about 46 tribes joined neighbors and 185 fell apart.

## Engineering notes for a world of thousands

- Diplomacy is kept only for pairs of peoples who have dealt with each other, and each people keeps a list of them. Loops run over a people's contacts, not the whole world.
- **First contact is by distance now, not region.** Regions are huge: Lower Egypt alone starts with about 30 tribes. Under the old rule, a tribe knew everyone in its own and neighboring regions, about 230 others by 3350 BCE. Now a people meets those living within walking distance: about 8 map units (roughly 180 km), plus twice its scouts' sight, never across open water on foot. Sailing adds 12 units, and the navigation age meets the whole world as before. At the start you meet your 3 nearest neighbors; about a third of tribes start alone.
- Saves go to IndexedDB, compressed. Browser local storage is too small for a world this size.
- Measured on a desktop browser with 2,000 tribes (a phone will be slower):
  - about 250 ms per turn at the start
  - about 730 ms per turn by 3200 BCE (1,750 tribes, 6,200 villages, 306,000 families)
  - memory steady around 100–250 MB
  - the save is about 13 MB before compression
- What's left is mostly each tribe's own yearly work. It grows with the number of villages.

Results of a 400-year test (3600 to 3200 BCE):
- 264 of 2,000 tribes collapsed (13%), most of them early.
- No wars: tribes keep their villages close together, so after 400 years neighbors are still about 7.5 units apart and their lands don't touch. There's no scarcity yet.
- No merges: no pair of peoples gets above +16 relations (see the open question above).

## Ancient cultures (built)

- 23 real cultures start in their real homelands in 3600 BCE, at their real size: people ÷ 4 = families, rolled inside the historical range. Khvalynsk is left out because it was already gone. AI only.
- Their real big sites are towns and cities (Uruk is a city); the rest of their people live in towns and villages across the homeland. Ordinary tribes don't start inside their homelands, and they keep clear of your start.
- They start as settled peoples with chiefs and warriors, and with their real know-how: farmers know the whole Stone Age; foragers (Botai, Jōmon, Jeulmun, Chinchorro, Dapenkeng) lack farming and a few other things; Maykop knows bronze; Uruk gains the wheel (3500) and writing (3300).
- **They hold their homeland:** the land is already full, with room for about 25% more people. They don't found villages beyond it until history frees them (a rise, a spread or a unification lifts the limit by half). Their heirs inherit a full land too. Ordinary tribes are unaffected.
- **Real pressures, real timing.** Each culture has its real history as stages at the real dates:
  - long squeezes (drought, cooling, worn-out land, lost trade, plague) shrink the homeland's capacity and hit everyone living in that region, you included
  - breakups into named successor peoples: each settlement goes with the successor whose heartland is nearest, and some people flee as refugees in several directions
  - changes into what came next (Daxi → Qujialing, Susa → Proto-Elamite state, Amri → Indus civilization)
  - Upper Egypt's war to rule the whole Nile (3250), then the Kingdom of Egypt (3150): this can reach you if you start in Lower Egypt
  - spreads (Yamnaya across the steppe, Dapenkeng to the islands, new Indus cities)
  - how hard a squeeze hits is rolled, and breakups and endings are chances (likelier if already weakened), so cultures usually go the way they really did, and sometimes hold together or linger on
- A culture that drops below 15% of its peak falls apart and scatters.
- **They don't play by the normal rules.** They don't research, hold elder talks, develop fields, change laws or government, upgrade towns, drift in their customs or switch faiths. What they know, their age and their government come only from their history:
  - starting governments: Uruk a temple state (theocracy); the farming cultures chiefdoms; the foragers tribal councils
  - Bronze Age at the real time: Maykop from the start; Uruk 3300 (writing); Yamnaya 3300; Egypt 3150 and Elam 3100 (kingdoms, writing); Indus 2600; Oxus 2300; Mumun 1500; Yayoi 900
  - the Sumerian city-states start as kingdoms
- Their heirs (the peoples they break into) follow history too: no research or policy changes. They have no stages of their own yet, so they stay as they are until their next chapters are written (for example Akkad conquering Sumer, Longshan to Erlitou, Corded Ware to Bell Beaker).
- **Watching them:** world history records every rise and fall. You get a popup when it happens to a culture you've met, or when a regional squeeze reaches you. They're marked 🏛️ in the World tab, with a short real-history note, and labeled on the map. Successors show as "Heirs of …".
- Speed: about 280 ms per turn at the start; about 800 ms by 3350 BCE (desktop).

## Births, deaths and leaving (built)

- Every settlement has births and everyday deaths, counted per real year (no longer tied to the calendar's pacing, which used to cut growth to a third after 3000 BCE).
  - Births: 5% a year (about 50 per 1,000), nudged by the tribe's fertility (food, homes, water, comforts, healers, midwives, room, mood): about 5% at a typical fertility of 1.2, about 5.5% for a well-developed tribe. Small villages +2.5%. A warrior upbringing costs about 5% of births. Hungry peoples have half the children.
  - Everyday deaths: 4.7% a year (about 47 per 1,000): many children are born and many die young. Towns +6%, cities +15% (sickness spreads where people crowd); the old cultures' towns count as countryside, since each stands for a stretch of farmland. Healers cut deaths up to 6%; a nation's health spending cuts them too.
  - Ages: medicine and clean water cut deaths first (Industrial ×0.7, Modern ×0.4, Information ×0.3); births fall later (Industrial ×0.92, Modern ×0.6, Information ×0.45).
- Leaving: about 0.15% of families a year leave to live among a neighbor they know (within about 25 units, chosen by relations), arriving as a minority people. More leave when the people are unhappy (up to 2.5×), crowded (up to 3×) or hungry (3×); a law restricting migration cuts it to 30%. With no one nearby they're lost. The old cultures lose a quarter as many.
- The Nation tab shows last year's births, deaths, losses to hard times (by cause), leavers and newcomers.

## Busts (built)

- **Sickness that spreads:** outbreaks start more often in bigger, more crowded places (up to village-size crowds; towns and cities far more), kill 4–10% a season for 2–4 seasons, and jump to settlements within about 4 units, likelier the bigger they are. Healers and clean living (tribes) or health spending (nations) hold it back, and so does medicine in later ages. Survivors are immune for 15–35 years.
- **Regional droughts:** about 5 a year worldwide, centered wherever people live (dry lands more often), 8–22 units across, lasting 2–6 years. Everyone inside loses people each season (up to about 1.2%), softened by food stores; farmers' harvests fail.
- **Failed harvests:** farming peoples (by how much they depend on farming) have a bad harvest about 10% of years (3% dire) and always in a drought. The next year costs about 0.6% a season (1.5% when dire); two bad years running double it (famine). Storage pits, smokehouses and granaries soften it.
- You get a popup when one reaches you (at most one of each kind every two years), and a line in your history.
- The old cultures: a land emptied by hard times fills back up (more children survive while below what the homeland holds); their ordinary years feed them; they keep their villages rather than found new ones until a rise frees them.

Measured over 400 years (3600 to 3200 BCE):
- The whole world grew about 22% (610,000 to 742,000 families), about 0.05% a year: the real long-run pace.
- The old cultures, about three quarters of the world's people, hold roughly steady between their historical pressures.
- Ordinary tribes shake out first, then boom: flat for the first century while about 20% of them fall, then about 0.5% a year as the survivors spread into empty land (53,000 to 244,000 families). That matches early farmers expanding into open country.
- 406 of 2,000 tribes fell, almost all in the first 250 years; 80 joined neighbors.
- Turn time: about 270 ms at the start, about 710 ms by 3200 BCE (desktop).

## Births: quality of life, women's work and schooling (built)

- A better life raises births: in a tribe through its fertility (food, homes, water, comforts, healers); in a nation through food, wages, welfare and health spending, and homes (×0.9 to ×1.1).
- **The trade-off of women's work** (the custom "Men's and women's work"): more hands at work means more output and fewer children.
  - separate roles: output ×1, births ×1 (the most children)
  - side by side (from farming on): food, materials, gold and research +5%, births ×0.98 (farm women still raised large families)
  - equal standing (from Ideology on): output +15%, births ×0.7
- Schooling lowers births: up to −40% as the people's education rises (from an education level of 30 to 90).
- Together a modern, educated people with equal standing has about 60% fewer children (that's a little more than the 40% first proposed, to match real modern birthrates).
- The fixed drop in births by age is gone.

## Health advances (built)

- New research, not needed to enter a new age:

| Age | Advance | Effect |
|---|---|---|
| Bronze | Drains and Sanitation | the extra deaths of towns and cities ×0.6 |
| Bronze | Physicians | everyday deaths ×0.97 |
| Classical | Hippocratic Medicine | everyday deaths ×0.96 |
| Classical | Baths and Sewers | towns and cities ×0.7; sickness spreads ×0.85 |
| Medieval | Hospitals | outbreaks ×0.8; deaths ×0.98 |
| Medieval | Quarantine | sickness spreads ×0.5 |
| Renaissance | Anatomy | deaths ×0.97 |
| Renaissance | Inoculation | smallpox ×0.5 |
| Industrial | Vaccination | smallpox ×0.15; deaths ×0.97 |
| Industrial | Germ Theory and Clean Water | deaths ×0.85; outbreaks ×0.7; spread ×0.7; towns and cities ×0.5 |
| Industrial | Antiseptic Surgery | deaths ×0.96 |
| Industrial | Medicine (existing) | deaths ×0.92 |
| Modern | Antibiotics | deaths ×0.75; outbreaks ×0.5 |
| Modern | Mass Vaccination | deaths ×0.85; outbreaks ×0.7; smallpox ×0.05 |
| Information | Modern Medicine | deaths ×0.85; outbreaks ×0.6 |

- With everything, everyday deaths fall to about a third and outbreaks to about an eighth. The fixed drop in deaths by age is gone: a people that lags in medicine keeps dying like the old world.
- The Indus civilization gets drains and Egypt gets physicians with their history.

## Historical diseases (built)

- Real pandemics at their real times and places: the Plague of Athens (430 BCE), the Antonine Plague (165), the Plague of Cyprian (249), the Plague of Justinian (541, returning until 750), the Black Death (1338 in Central Asia, returning until 1720), cholera (1817, returning until 1923), the Third Plague (1855), the Spanish flu (1918), HIV (1981, slow) and COVID-19 (2020).
- Smallpox reaches the Americas with the first contact between an American people and one from across the ocean, kills about half of those it reaches, and returns every 30 years.
- Each strikes whoever lives in its homeland then (if no one does, the nearest people within three times the distance), spreads to neighbors and jumps along contacts (more along trade and war), and kills about its real share where it reaches, softened by health advances. Survivors are immune for a while.
- World history records each outbreak; you get a popup when one reaches your people, and the "Last year" card names it.

## Death causes and research dangers (built)

- Everyday deaths have causes, per 1,000 people a year in a typical early tribe:
  - childhood illness about 31: always the largest. Herb Lore and Midwifery each cut it 7%; healers, clean water and good food lower it; hot, wet farmland adds fevers (+15%); towns and cities add more
  - accidents about 4–5: more hunters means more accidents; tools lower it; mountains and tundra +30%; mines +2; factories +2 (+1 after germ theory)
  - skirmishes and raids: near zero when isolated; about 3 more for each hostile neighbor whose land touches yours (up to 3), or at war; firearms ×1.3, rifles ×1.6; a warrior upbringing ×1.3
  - old age about 9
  - medicine cuts childhood illness fully and accidents and old age partly
- Outbreaks need herds, crowds and contact: a tribe without herds ×0.3, without farming ×0.6, with few contacts down to ×0.3. Foragers almost never see one; farming villages and well-connected peoples see the most.
- Research that brings dangers: Animal Husbandry (outbreaks more often), Agriculture (crowd sickness, fevers), Mining (accidents), Sailing, the Wheel, Navigation, Railroad and Flight (sickness travels farther and faster), Gunpowder and Rifling (deadlier fighting), Steam (factory accidents; slums breed sickness until Germ Theory). You get a popup when you gain one.
- The "Last year" card lists deaths by cause.
- Observed: every tribe farms by 3525 BCE (agriculture comes too easily through the elders' talks). Since sickness now rarely reaches small tribes, tribes grow faster: about 56,000 to 344,000 families by 3250 BCE.

## Farming spreads slowly; foragers live differently (built)

- Agriculture can only arise on its own in the real farming homelands: the Levant, Mesopotamia, Anatolia, Persia, Lower Egypt, the Indus, the North China Plain, the Loess Plateau, Jiangnan, New Guinea, Central Mexico, Peru, Bolivia, Ethiopia, Mali and the Midwest.
- Everywhere else a people can take it up only from farmers it knows (the ancient cultures count), on land that can be farmed (fertile lowlands, plains, forest, jungle or steppe, below 58° latitude): about a 0.5% chance a year per farming contact, roughly the real pace of a kilometer a year. You get a popup when your elders can discuss it; until then it's locked ("No farmers we know of yet").
- Peoples who start in lands that had already farmed for centuries by 3600 BCE start knowing Agriculture: most of Europe (Iberia to Ukraine, Britain and Ireland, southern Scandinavia excluded), Anatolia, the Caucasus, the Levant, Mesopotamia, Persia, Turkmenia, Baluchistan, Egypt and Nubia, the Indus and Punjab, northern and central China, Manchuria and New Guinea. You too, if you start there.
- Fixed: every people started with Agriculture preset as its research, and the research chooser always picked it first, so all tribes farmed within 75 years.
- Foragers:
  - births ×0.82 (mothers on the move space their children further apart)
  - childhood illness ×0.85 (fewer crowd sicknesses)
  - their hunting lands feed only so many: about 0.1 people per km² (12 families per map square of food-average land) across their camps plus about 25 km of range; births fall as they approach that (×1.1 at low density down to ×0.6 when full)
- Measured over 350 years: foragers fill their land (a typical tribe from 30 to about 60 families) and level off around 70% of what it feeds; about 170 farming tribes (the homelands plus about 30 that learned from neighbors in 200 years) grow and spread at about 0.5% a year; the whole world grows about 0.05% a year.

## Long test: 3600 to 2500 BCE (1,100 years)

Ran cleanly: no errors, no crash, memory steady (about 200–260 MB), save about 17 MB.

Fixed along the way:
- Broken ("not a number") populations when attacking an undefended place: infinite odds now count as certain; a safety net repairs any bad number at the end of each turn.
- Would-be settlers who couldn't find room were deleted instead of staying home (this was shrinking Egypt and the rising cultures).
- Forager camps split only when full, and new camps barely widen their hunting land; risen old cultures grow their towns and only send settlers out when full. Settlements at 3000 BCE fell from about 14,000 to 6,700.
- AI economies are worked out once a turn; hot lookups use number keys. Turn time at 3000 BCE fell from about 2.2 s to 0.8 s.

What the world did:
- History played out: Michelsberg and Chasséen broke up (3500); Repin became the Yamnaya (3300), who raided their neighbors; Egypt united (3150) and took the Delta tribes; Uruk faded into Jemdet Nasr and Susa became Elam (3100); Cucuteni–Trypillia broke apart (3100); Sumer split into city-states (2900); Funnelbeaker gave way to Corded Ware (2800); the Indus cities rose (2600). Some went differently: Yangshao and Maykop held together against the odds.
- Farming spread slowly: about 175 farming tribes at 3500 BCE, about 210 by 2500 BCE.
- Tribes filled their land and leveled off around 300,000 families by 2800 BCE; the whole world stayed around 700,000–850,000 families.
- Wars began around 3200 BCE as farmers and growing tribes met: usually 10–20 under way at once; about 430 battles by 2500 BCE. About 400 of 2,000 tribes fell (most in the first 300 years); 71 joined neighbors.
- By 2500 BCE most peoples are in the Bronze Age and about 56 in the Classical Age.
- Turn time still grows with settlements: about 0.8 s at 3000 BCE, 1.7 s at 2500 BCE (desktop; a phone would be slower). This is the main thing left to work on.
- Repetitive history: when a tribe loses several villages in a row, each one is recorded as "took X, capital of …" because the capital moves each time.

## Speed on phones (built)

Measured with the CPU slowed 4× to stand in for a mid-range phone:
- 3600 BCE: about 0.4 s a turn
- 2500 BCE (about 1,500 peoples, 10,800 settlements): about 2.3 s a turn, down from about 6 s, with no long freezes

What changed:
- **Level of detail.** A faraway people you've never met, at peace, and not one of the old cultures or their heirs, is updated every fifth turn in one five-quarter step. Turns rotate through the seasons. Rates are scaled to the step; losses compound so a big step never takes more than everything; hard years count only the seasons they last; big steps use the year's average harvest. Anyone you know, anyone at war, and the old cultures update every turn. Checked against a run without it: the world's population matches; somewhat more tribes fall early (about 17% more by 3500 BCE) and tribes total about 7% less.
- Borders of quiet peoples grow every fifth turn, by five turns' worth.
- Which peoples' lands touch is worked out once a year (and whenever you build or found); each people looks for new contacts once a year, a quarter of them each season.
- New villages only check the land corridors of peoples living nearby (this caused an 8-second freeze).
- Territory counts are worked out once for everyone.
- Autosave at most once a minute, when the phone is idle; always when you leave or switch apps.

## Simple peoples (built)

- AI peoples beyond your surroundings run a simple model instead of the full machinery. They don't track who does what quarter by quarter, hut-by-hut building, upkeep and decay, or comforts in every village.
- One number, their living standard, stands in for homes, water, tools, healers and comforts. It sits near what fully run AI tribes actually keep (about 98% of needs covered), falls with hunger (−20%), hard years (−15%) and war (−8% per war), and recovers over a few years.
- Buildings they can build count as mostly covered; ones they can't build yet count as missing, as for real tribes. Poorly led peoples keep half the tools they need and build new things more slowly, as measured on fully run tribes.
- They still run everything else: births, deaths, busts, leaving, knowledge and farming, wars and diplomacy, merges and collapse, settlements and borders. They manage their affairs once a year (roles, laws, government), and if at peace they update once a year in one step, a quarter of them each season.
- Full detail: you, the ancient cultures and their heirs, and every AI people you've met or are at war with. Who's around you is reviewed once a year. A people that enters your surroundings gets its villages filled in with buildings matching what it can build; one that leaves is summed back into a living standard.
- New games start every AI people simple; your first neighbors switch to full detail on the first turn.
- Checked against a run with every people in full detail: falls, tribe populations and the world total match within normal variation.
- Speed (CPU slowed 4× for a phone): about 0.2–0.4 s a turn at the start; about 2 s at 2500 BCE, with a slower turn once a year when the land-contact map is rebuilt. As the world consolidates into fewer, bigger countries, more of them can run in full detail.

## Map and history clean-up (built)

- The old cultures' towns start with their land already claimed, so a culture shows as one territory instead of a web of corridors.
- At ordinary zoom an old culture names only its real historical sites; the other towns get names when you zoom in.
- A people's fallen capital is world news once in ten years; the stand-in capitals that fall after it don't repeat the headline.

## The Americas before contact (built)

- AI peoples in the Americas (west of 30°W) stay tribes in the Stone Age until colonization: the first contact between an American people and one from across the ocean (the same moment smallpox arrives).
- Until then they can still settle Stone Age matters (fire, tools, pottery, and farming in the real homelands of Mexico, the Andes and the Midwest), but they never enter the Bronze Age or grow into nations.
- After contact they advance normally.
- Held to tribal ways, they grow very skilled instead: they earn prestige (below) as they settle the Stone Age's matters, so their warriors become up to 50% stronger and their hunting, farming and crafts up to 15% more productive. After contact it works as for everyone: half carries into the next age.
- Contact brings smallpox: about half of those it reaches die in the first wave, and it returns every 30 years (roughly a 75–80% decline over a century and a half). They meet the newcomers capable but few.
- You can't start in the Americas.

## Territory plots (built)

Replaces Expand. The land is cut into invisible plots, each with its own shape; you choose which to claim, the way the United States grew state by state.

- Plot shapes: each plot grows out from a point scattered unevenly over the land until it meets its neighbours, so no two are alike and edges wobble. Where the land changes (desert to grass, plains to mountains) edges bend along that line. Plots stop at coasts. A people's land is drawn as one shape with one outline.
- Straight borders come later: a people that knows the Enlightenment surveys new land, claiming square-cut blocks (about 250 km) whose edges are straight lines, like the western US states.

- A plot is about 30 km across, roughly one band's hunting range. Each first village owns its plot and the ring around it (its home range).
- Claim size grows with the age: one plot in the Stone Age, a whole region of about 100 km in the Bronze and Classical Ages, about 250 km from the Middle Ages on.
- Claim: Land card → Claim land. The free plots beside yours light up; tap one. Tribes pay materials, nations gold; the cost rises slowly with how much you hold.
- Your people know your own land and what lies just past it, so the plots you can claim are never hidden by fog.
- AI peoples claim too, when their land gets crowded, picking the richest free land beside them. Ancient cultures start with their real homelands.
- Foragers are limited by the land they hold (about 0.1 people per km²). Other peoples' plots can't be settled. Plots pass on in merges, conquest and to heirs, and go back to the wild when a people falls.
- Holding many more plots than settlements needs warriors guarding the borders.

## Prestige (built)

Mastering an age instead of rushing through it.

- When your people are ready for the next age, a popup asks: enter it now, or stay and master this one. If you stay, the Elders or Research tab shows your prestige and a button to enter the next age whenever you choose. A 10-year simulation pauses for this choice.
- Each year you stay in an age you've completed adds 1 prestige, full at 100 (a century).
- Prestige gives better skills: warriors up to +50%, food and materials up to +15%.
- Entering the next age keeps half your prestige.
- The trade-off: while you stay, peoples who move on gain the new age's knowledge and ways.
- AI peoples choose too. Peoples who keep to themselves are likelier to stay (45%, wary 25%, open 12%) for 30 to 150 years; a war with a more advanced people can end it early (10% a year). The ancient cultures follow their history and never stay.
- The Americas earn prestige while held in the Stone Age, replacing their earlier special skill rule.

## Bronze comes from metal, and spreads (built)

- Entering the Bronze Age needs bronze-working as well as the old matters settled. The Elders card shows whether your people know it.
- It arises on its own only in the real homelands (Anatolia, Armenia, the Caucasus, Persia, the Levant, Mesopotamia and the Aegean), from 3300 BCE: about a 2% chance a year. The Balkans have ore but learn it from neighbours (they had early copper; tin-bronze came later).
- Everywhere else it spreads through contact: about 0.15% a year per bronze-working people you know (any people not yet in the Bronze Age, tribe or state), counting at most 3 teachers; a far-off acquaintance (beyond about 12 map units) teaches a tenth as well as a neighbour, since smelting is learned up close. ×1.5 if you trade with them, ×1.3 for herders. Foragers (no farming) take it up at a quarter of that rate.
- Smiths need copper or tin: in your own land (the real ore lands: Anatolia, the Caucasus, Iran, Oman, the Balkans, the Alps, Bohemia, Iberia, Cornwall, Ireland, the Urals and Kazakh steppe, the Altai, Yunnan and south China, Malaya and others) or from a trading partner who has it.
- Where there was never a Bronze Age (Africa south of the Sahara, Australia, New Guinea, New Zealand), only ironworkers of the Classical Age can bring metal.
- You get a popup when your people learn it, and the first time it reaches a people you know.

- The early farming lands start more crowded (Europe ×2.5; the Near East, Egypt, the Indus and China ×1.6), and the cold north and the deserts thinner, with about the same number of peoples in the world. Before, Europe started almost empty and bronze couldn't cross it.

## The heirs' next chapters (built)

Through the Bronze Age collapse (about 1000 BCE). Each stage names who acts; if that people is gone, whoever holds its land takes up the chapter (never you).

- Egypt: Old Kingdom (2686) → drought and the First Intermediate split into Herakleopolis and Thebes (2181) → Middle Kingdom (2055) → Hyksos take the Delta (1650) → New Kingdom (1550) → collapse (1100) and split into Tanis and Thebes (1070).
- Sumer: Sargon of Kish conquers the cities and founds the Akkadian Empire (2334) → drought and Gutians (2200), fall (2154) → Ur III reunites Sumer (2112) → Elam marches on Ur (2010) and sacks it; Isin, Larsa and Babylon (2004) → Hammurabi's Babylon (1792).
- Elam: the march on Ur (2010) → the Middle Elamite peak (1200).
- Yamnaya: up the Danube (3000) → found Afanasievo in the Altai (2900) → split into Catacomb and Poltavka (2700) → Sintashta with chariots (2100) → Andronovo across the steppe (1800) → Indo-Aryans reach the Punjab (1500).
- Corded Ware → Únětice bronze culture (2300).
- Indus: the river dries (1900) → the cities empty into Cemetery H, Jhukar and Late Harappan villages.
- Longshan: floods (2000) → Erlitou and Taosi (1950) → the Erlitou palace state (1900) → Shang (1600) → Zhou founded in the Wei valley (1100), conquers Shang at Muye (1046).
- Majiayao → Qijia bronze culture (2200).
- Oxus: the oases shrink (1800) → fades (1700).

## Outsiders: your policy and your people's openness (built)

- A new law, **Outsiders** (Closed / Guarded / Open), available from the start, tribes included. It says what your people may do with foreigners, separate from formal trade agreements.
  - Closed: nothing is swapped across the border. Copper and tin come only from your own land or a formal trade partner.
  - Guarded (default): copper and tin can come from any neighbour you've met who already works bronze.
  - Open: from any neighbour you've met who has ore or works bronze.
- How much actually happens depends on your people's **Openness** trait (Insular 0 to Open 100), which drifts with contact, trade and newcomers. Learning metal and farming from neighbours runs at policy (Closed ×0.5, Guarded ×1, Open ×1.5) × (0.5 + Openness/100): from ×0.25 to ×2.25. A formal trade partner still adds ×1.5.
- A policy at odds with how your people feel makes the commoners unhappy: Closed on an open people ("Kept from foreigners") or Open on an insular one ("Foreigners let in"), up to −15 mood. Guarded rarely matters.
- Over time your people grow used to the policy: it pulls their Openness target 20 points toward it (Closed down, Open up), and the trait drifts there at its usual pace (a few decades), so the unhappiness fades.
- AI peoples use their attitude toward outsiders: keeps to itself → Closed, wary → Guarded, friendly → Open, with their own Openness on top.
- When metal reaches you through your people's own swapping, the popup says so.

## Research by sector (not built yet): what neighbours can teach you

Agreed design, to be built into the research-by-sector overhaul (not onto the current research list). Today every technology a bordering, trading or allied neighbour knows is up to 60% cheaper, nukes included; that changes to this:

- **Common knowledge** (everyday know-how anyone can see and copy) can be **picked up outright** through your people's own contact, as farming is now, at the Outsiders policy × Openness rate. Examples: most Stone Age matters (fire, tools, snares, pottery, weaving, bows, canoes, herding…), Agriculture, the Wheel, Sailing, Drains.
- **Learned knowledge** (needs teachers, practice or materials) is never picked up, but is **cheaper to research** when neighbours know it (up to 60%, as now). Formal agreements (alliances, trade pacts) only make it cheaper too, never free. Examples: Masonry, Writing, Mathematics, Currency, Construction, Astronomy, Navigation, Printing, medicine, and ideas like Monarchy, Philosophy, Republic, Democracy.
- **Guarded knowledge** (the cutting edge of its age, kept close) gets **no help from neighbours**: full cost. Examples: Bronze Working, Iron Working, Chivalry, Gunpowder, Rifling, Steam, Combustion, Flight, Fission, Rocketry, Computers, Robotics. (Learning metalworking from neighbours, as now, only lets you enter the Bronze Age.)
- **The means to handle it:** you can only pick up or get help with something whose prerequisites you already have, and only from your own age or earlier: a Stone Age people gets nothing from a neighbour's iron, and nobody gets muskets without gunpowder and metalworking.

## Travel routes and the Bell Beaker people (built)

- Travellers journey along established routes: each year a people may meet the peoples its contacts know (about a 2–3% chance per route), up to about 600 km away. Across water only on short crossings by boat.
- Off the known paths, across open country within the same range, much more rarely.
- How far your own people travel follows your Outsiders policy and Openness (Closed: they don't travel out; Guarded: some; Open: freely). Travellers from far can reach anyone, at their own policy's rate.
- Popup the first time your travellers reach a far people, or far travellers reach you.
- Bell Beaker chapter: about 2800 BCE the Bell Beaker people arise on the Tagus with copper; they spread to southern Gaul (2600), Brittany and the Rhine (2500) and Britain (2450); in Britain they become the Wessex culture with bronze (2200).
- Cost: each people looks at its routes about every 4 years (at 4× the chance). Phone turns at 3600 BCE went from about 280 to about 380 ms at 4× slowdown.

## Decisions on what's next

- No scripted history after the Bronze Age: after about 1000 BCE the world's story should unfold uniquely in each game. The heirs' chapters stop at the Bronze Age collapse.
- Start dates for players (begin in a later year): maybe later, not now.
- Phone speed: later, once the first pre-Bronze-Age stretch is complete, together with a small loading indicator to hide the wait between turns.
- Research by sector and national building: built (below).

## Research by sector (built)

Stone Age elder talks stay as they are. From the Bronze Age, research works by sector:

- **Sectors:** Farming & Land, Herding, Crafts & Industry, Warfare, Building & Defence, Trade & Travel, Knowledge & Sciences, Faith & Ideas, Health, Governance. Later ages add Energy and Space.
- **You split your scholars across sectors with sliders.** Every sector moves at once; each works on one discovery at a time (its cheapest available, or one you pick).
- **Today's technologies become milestone discoveries (★)** inside their sector, so everything they unlock keeps working.
- **Each discovery does what it would really do,** through the systems the game already has (food, stores and famine, goods and industries, trade, deaths by cause, raids, warriors, migration and newcomers, factions, administration), not flat bonuses. Defence bonuses from walls and border posts are fine.
- **Ideas and sciences open new governments and policies.**
- **Kinds:** C common (can be picked up from neighbours), L learned (cheaper when neighbours know it), G guarded (no help). You only benefit from what you have the means to handle.
- **A new age** needs about 70% of the age's discoveries, with at least one in every sector.
- **AI peoples** set their sliders by personality.

### Laws only work as far as you can enforce them

Every law has an enforcement level from related discoveries; what isn't enforced leaks:
- Migration restricted / Outsiders Closed: without Border watch, Border posts and a Census, some settlers and newcomers slip in and some of your people slip out.
- Taxes: without Tallies, Census, Tribute in kind and Tax collectors, only part of what's owed comes in.
- Conscription: without Organised levies and a Census, fewer answer the call.
- Assimilation: without Temples, Law codes and Scribal schools, newcomers keep their ways longer.
- Raiders: unwatched borders and roads let raids strike before anyone's ready.

### Bronze Age discoveries

**Farming & Land**
- Ox-drawn plough C (needs Husbandry): one family farms more land.
- Granaries C: grain keeps; failed harvests and famines kill fewer; surplus can be sold.
- Irrigation canals L: big yields on river and dry land, fewer failed harvests in droughts; canals need upkeep.
- Orchards & vines C: fruit and wine become goods; wine is a luxury where vines grow.
- Olive presses C: oil for food, lamps and trade, where olives grow.
- Flax & linen C: cloth: warmer families, a trade good.
- Beekeeping C: honey, mead, a trade good.
- Fallow & manure C: crowded farmland keeps its yields.
- Seed selection C: better strains: slowly rising yields.
- Terraces L: hillsides and mountains can be farmed.
- Land survey L (needs Geometry): fields measured: fewer boundary quarrels, land taxes possible.

**Herding**
- Milk & cheese C: herds feed people without slaughter; cheese keeps through lean times; a good to sell: cheaper food.
- Wool sheep C: warm clothing and wool cloth to sell.
- Pack donkeys C: goods move overland cheaply; trade reaches further; builders haul faster.
- Transhumance C: herds use mountain and steppe pastures: poor land feeds more.
- Selective breeding L: herds grow faster.
- Horse taming L: scouts see further, messages travel faster (far villages easier to run), riders' raids more dangerous both ways.
- Leather tanning C: hides into leather: gear, shields, a trade good.
- Veterinary lore L: fewer herds lost to sickness; fewer animal sicknesses spread to people.

**Crafts & Industry**
- Charcoal burning C: fuel for kilns and furnaces: smelting cheaper; forests thin.
- Potter's wheel L: pots fast and cheap: storage and goods cost less.
- Mine shafts L: copper and tin mines yield more; mining accidents rise.
- ★Bronze Working G: needs metalworking known and access to ore.
- Tin trade L: tin brought from far mines: bronze where there's only copper.
- Lost-wax casting L: fine bronze goods that sell abroad and lift your industry's reputation.
- Faience & beads L: luxury goods for trade.
- Glassmaking G: glass vessels and beads: prized luxury goods.
- Dyes & purple L: dyed cloth worth far more.
- Specialist workshops L: full-time craftsmen: more materials; craftsmen start to matter in politics.
- Carpentry & joinery C: better boats, carts and roofs.

**Warfare**
- Organised levies L: the Conscription law raises its full number.
- Bronze weapons G: warriors hit harder; armies need copper and tin.
- Shields & armour G: fewer warriors die in battle.
- Drill & formations L: warriors fight as one: more strength.
- Chariots G (needs the Wheel and Horse taming): strong on plains and steppe, little use in mountains and forest.
- Composite bow G: archers outrange others.
- Fortified camps L: armies hold ground away from home.
- Siege ramps L: walled towns can be taken.
- Scouts & signals L: enemy moves seen sooner: fewer surprise attacks.
- Standing guard G: a paid core of warriors who don't go home at harvest.

**Building & Defence**
- Mudbrick C: cheap, quick houses where wood is scarce.
- ★Masonry L: stone buildings; towns can grow into cities.
- City walls L: sieges and raids much harder.
- Border watch L: posts on paths and passes: raiders spotted early; Migration and Outsiders laws hold.
- Bridges L: rivers stop blocking trade and armies.
- Monuments L: pride for commoners and elders; visitors bring trade.
- Corbelled vaults L: bigger halls and storehouses.
- Paved streets L: towns cleaner and easier to move through.
- Cisterns L: towns keep water through dry spells and sieges.

**Trade & Travel**
- ★The Wheel C: carts and roads.
- ★Sailing C: sails.
- Markets C: a place to swap: goods cheaper.
- Weights & measures L: fair dealing: more trade income, fewer quarrels with partners.
- Seals & tokens L: owners' marks on goods: less cheating, more trust in trade.
- Caravans L: trade partners further away.
- Harbours L: ships load and shelter: more sea trade.
- Roads L: goods, armies and messengers move faster overland.
- Inns & waystations C: travellers stay: travel routes carry further.
- Credit & loans L (needs Tallies): merchants lend: trade grows faster; debts can ruin.
- Navigation by stars L (needs Astronomy): sailors cross wider seas.

**Knowledge & Sciences**
- Tallies L: count stores and debts: taxes collected better.
- ★Writing L.
- Arithmetic L: reckoning stores, wages and trade.
- Geometry L (needs Arithmetic): measuring fields and buildings: Land survey, bigger buildings.
- Calendar L: sowing at the right time: fewer failed harvests.
- Astronomy L (needs Calendar): star tables: better calendars, Navigation by stars, omens.
- Maps L: travellers find far peoples more readily.
- Scribal schools L (needs Writing): trained officials: more settlements can be run; scholars train faster.
- Libraries & archives L: knowledge kept: research a little faster; lost less in wars.
- Medicine texts L (needs Writing): remedies written down: Physicians work better.
- Wisdom literature L: proverbs and teachings: steadier people; opens Philosophy in the next age.
- Natural lore L: plants, animals and minerals catalogued: dyes, medicines, ores found more easily.

**Faith & Ideas**
- Epic songs C: a shared story: newcomers take up your ways sooner.
- Oracles C: people trust their rulers' decisions: steadier mood.
- Temples & priests L: organised faith, temple stores against famine; elders gain weight.
- Law codes L: disputes settled by law: steadier; laws enforced better; opens the Rule of law policy.
- ★Monarchy L.
- Divine kingship L: a king's rule is hard to challenge: more stable under Monarchy; opens god-king rule (theocratic monarchy).
- Assemblies L: free men meet to decide: opens Council government (rule by an assembly of elders and nobles).
- Festivals C: shared feasts: happier, newcomers welcomed.
- Afterlife beliefs C: tombs and offerings: pride, and an elders' boost.

**Health**
- Bone-setting C: fewer die from accidents.
- Wound care L: fewer warriors die after battle.
- ★Physicians L.
- ★Drains & sanitation L.
- Herbal pharmacy L (needs Medicine texts): remedies prepared and kept: fewer die of illness.
- Clean wells C: fewer stomach illnesses.
- Isolation of the sick C: outbreaks spread less within settlements.

**Governance**
- Tribute in kind L: far villages pay in goods: taxes reach the edges.
- Royal stores L: the state's reserves feed the hungry in famines; opens the State granaries policy.
- Census L: you know who lives where: taxes and levies collected in full; Migration laws hold.
- Messengers & relays L: orders reach far villages: more settlements can be run.
- Courts & judges L: laws enforced; crime among your own people down.
- Envoys L: treaties hold better; relations improve with peoples you deal with.
- Tax collectors L: Taxes law enforced; opens Land tax / Head tax choices.
- Provinces & governors L: settlements grouped into provinces under governors (see national building).
- Treaties of alliance L: formal alliances possible with peoples beyond your borders.
- Hostages & marriages C: ties between ruling families: peace lasts longer.

### Later ages
For now each later technology becomes a milestone in its sector so the whole game keeps working. Then the smaller steps are written out one age at a time. Philosophy, Logic, Mathematics proper and the other sciences come in the next age and open new governments and policies.

## National building (built)

Replaces per-settlement buildings and the Stone Age tribal works (one system for the whole game).

- **Discoveries unlock kinds of works** (granaries, walls, workshops, temples, wells…). You don't place them.
- **You set each settlement's share of the building budget** (with a sensible default). Each settlement builds what it needs most with its share: a village short of food builds granaries and fields first, a raided border town walls, a crowded town housing and wells. Its production then rises and it grows.
- **As you grow, settlements group into provinces** (once Provinces & governors is known, or past a size): you set shares per province, and each province shares its money among its settlements by need.
- **National orders** stay yours: building border posts along your frontier, clearing farmland, roads between towns, and other national works.
- **Each settlement shows a summary only:** how developed it is in each area (food stores, defence, faith, trade, health, housing) and what it's short of. No building lists.
- **In the Stone Age** the same rules apply with builders' hours instead of money: your builders' work is shared out among your camps by your shares.
- **Storage:** each settlement keeps a few development levels per area instead of a list of buildings: much smaller saves.

### How it was built

- **Levels:** layered discoveries have levels (for example Basic geometry → Advanced geometry, Irrigation ditches → Great canals); each level costs 1.5× the last and does more.
- **Many small steps:** about 130 Bronze Age discoveries, most with 2 levels: 228 steps in all. Each step costs about 10% of the age's base (some harder, some easier, ±30%), each further level 1.3× the last; a milestone costs what its technology did. The next age needs 70% of the age's steps (about 160) plus one in every sector and the field levels: about the same total as the old list, so the age keeps its length, but a leading people makes a step every two years or so instead of one every five to ten. Effects reach their full value once every level is known.
- **The smaller steps added:** sickles and threshing sledges, shaduf, date palms, wet-rice paddies, fowl, felt, copper smelting and arsenical copper (before Bronze Working), gold and silver work, lime plaster, bitumen, hot kilns, slingers, battle axes, standards and horns, fired brick, quarrying, fortified gates, seasonal fairs, silver by weight and silver rings, river barges, trading colonies, clay tablets and pictograms (before Writing), hymns, a festival calendar, votive offerings, surgery, tooth-pulling, midwives' lore, corvée labour (national orders finish a year sooner), boundary stones, seals of office.
- **Neighbours:** learned and common discoveries cost up to 60% less when bordering, trading or allied peoples know them; common ones can also be picked up outright each year (about 2% per neighbour who knows it, times your Outsiders policy and Openness, up to 4 neighbours). Guarded ones get no help.
- **Effects** act through the existing systems: food (plough, irrigation by river and dry land, terraces on hills, seasonal pastures on steppe and hills, dairy, seed selection, fallow on crowded land), food stores against droughts and famine (granaries, cheese, royal stores, temples, State granaries), failed harvests (calendar, irrigation, improved strains), goods to sell (wine, oil, linen, wool, honey, cheese, leather, bronze ware, faience, glass, dyed cloth), materials (workshops, potter's wheel, charcoal, mines, joinery, donkeys), trade income (markets, weights, seals, caravans, harbours, roads, inns, credit, star steering), taxes collected (tallies, census, tax collectors, tribute; without them about 10% goes uncollected), research (archives, scribal schools), how many settlements can be run (relays, scribes, provinces, horses, roads, writing), army strength (bronze arms, armour, drill, chariots on open land, composite bows, camps, siege, a standing guard), defence (walls, border watch, signals), deaths (bone-setting, wound care, armour, wells, prepared remedies, medical texts, paved streets; deep mines add accidents), the call-up (levies, census), mood (law codes, courts, oracles, festivals, monuments, wisdom, divine kingship), the elders (temples, tombs), newcomers taking up your ways (epics, festivals, laws, scribes, temples), travel (inns, maps, roads, horses, caravans), sickness spreading (keeping the sick apart, animal healing), room in towns (vaults, mudbrick, cisterns) and scouting (horses).
- **Enforcement:** border holding = 30% + 40% with Border watch + 30% with a Census. Restricted migration lets families leave and found villages in proportion to what isn't held; a Closed Outsiders policy lets some of your people travel out in the same proportion.
- **New governments:** Council (Assemblies) and God-king (Divine kingship). **New laws:** Justice (Custom & chiefs / Rule of law), Granaries (Each family's own / State granaries), Tax on (Land / Heads).
- **National building:** Stone Age villages plan their own works by need (homes and water first, defences when raiders threaten), with your share of builders' time for each; great works stay your orders. Later, each province builds by need from the Production budget (about 60% of it goes to building), AI peoples too; region buildings now actually take effect. You set each province's share from its map card.

## Settlement goals and funding (built)

- **Funding:** every place gets a basic share for its essentials (half of your builders' time or building budget, by size); the other half follows the shares you set (Little to Most), so you fund the places you care about.
- **Goals:** you set what each place is for, and its extra share goes into that. Families and goals: Rural (Hunting camp, Breadbasket, Herding land), Industry (Toolmakers' camp, Mines & smelting, Workshops & crafts, Arms manufacturer), Commerce (Market town, Port), Military (Warriors' camp, Fortress & garrison), Culture (Holy place, Seat of learning, Seat of government). Stone Age camps have goals too; when a tribe becomes a state its camps carry on as the nearest kind (hunting camp → breadbasket, toolmakers → workshops, warriors → fortress).
- **Specialisation** grows from 0 toward 100%: about half in 10 years, most in 30. A goal's line gets up to +40% (food, materials, gold, research), or adds to army strength (arms makers, warriors' camps: up to +30% by their share of your people), defence (fortresses: up to +0.5), settlements you can run (seats of government: up to +4 each) and mood (holy places: elders and commoners).
- **Changing a goal:** to another goal of the same family keeps 70% of the specialisation (a lateral change, such as an oil town turned tech hub); to another family starts again from 0.
- A city's goal is also the field it pushes ahead (replaces the old city emphasis), once 30% specialised.
- AI peoples set goals by their land and character.

## National orders (built)

Works you order for the whole people (Production tab in the Stone Age, Develop tab after), built over a few years with materials (and gold once you're a state); each level costs 1.5× the last and more for a bigger people:
- Clear farmland (Agriculture, 5 levels, 4 years each): +4% food per level.
- Border posts (Border watch, 3 levels, 3 years): border holding +15% per level (Migration and Outsiders laws), raid deaths −7%, frontier defence +0.03.
- Roads between towns (the Wheel, 3 levels, 5 years): trade +5%, +2 settlements you can run, travel +10% per level.
AI peoples order them now and then when they can afford it.

## Stone Age only mode (built)

- New-game setup has a Mode choice: **Stone Age only** (the default while we work on this age) or Full game.
- In Stone Age only, the game ends the moment your people enter the Bronze Age (from the elders or the "enter the next age" button), with a summary: the year and how long it took, families, villages and towns, land, peoples you know, old matters settled, prestige, and how you got farming and metal.
- Focus: the Stone Age until this mode feels finished.
