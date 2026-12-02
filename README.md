# Harrow's End

A first-person survival horror game that runs in the browser.

You crash on a detour and end up in a small town that isn't on any map. Every road out loops back in. A handful of people live here, and none of them know how to leave. At night, human-shaped things come out of the trees, and the only safe place is a room with a talisman hanging by the door.

**Play it:** https://covenant-systems.github.io/harrows-end/

## Run it locally

Open `index.html` in a desktop browser (Chrome, Edge or Firefox). You need a keyboard and mouse. Or serve the folder:

```
python -m http.server 8000
```

Then go to http://localhost:8000.

## Controls

| Key | Action |
| --- | --- |
| W A S D | Walk |
| Shift | Run (uses stamina) |
| Mouse | Look |
| E | Talk, open and close doors, read, pick up (hold for some things) |
| 1 – 6 | Choose what to say in a conversation |
| F | Flashlight |
| R | Swap in fresh batteries |
| M | Map (if you can find one) |
| J / Tab | Journal: leads, tasks, what people told you, notes |
| C | Character sheet: condition, skills, gear, the people you know |
| I | Inventory: use, eat, wear, read or drop what you carry |
| T | Hold to wait for dawn while protected |
| Z | Sleep where you stand (floor or ground) |
| G | Strike a road flare and drop it |
| Q | Eat something you're carrying |
| B | Drink from your canteen |
| N | Music on or off |

## Getting started

You wake up in your wrecked car on the road south of town at 2 p.m. Open the trunk and take what you need, one thing at a time: your flashlight, two spare batteries, three road flares, a wool blanket, a thermos of cold coffee and an old road atlas. The flashlight drains while it's on (a set of batteries lasts most of a night), so you'll want spares. Road flares burn red for about a minute of real time, and nothing from the woods will step inside their light, which can buy you a way out of a bad spot. The blanket makes sleeping on a floor or the ground less miserable. For more batteries: you can find them in the sheriff's office, the general store, the gas station and the Tanners' barn, and two of the townsfolk will give you some if you ask.

## Settings

**Settings** is on the title screen and the pause menu (Esc). Changes apply straight away and are remembered in your browser.

- **Controls:** mouse sensitivity, invert mouse Y.
- **Sound:** overall volume, plus separate sliders for music, effects and voices, and ambience.
- **Display:** graphics quality, field of view (60° to 100°), brightness, and head bob on or off.

| Quality | What you get |
| --- | --- |
| High | Everything, including shadows cast by your flashlight |
| Medium | Sun shadows at lower resolution, about half the grass, no flashlight shadows |
| Low | No shadows and no grass, for older or slower computers |

## Saving

Press Esc to pause, then **Save game**. You can save any time in daylight, but after dark only behind a talisman. The game also saves itself at dawn and whenever you wake up from a proper sleep. Next time you open the page, **Continue** picks up from whichever save is newer; **New game** starts over at your car without deleting your save until you save over it.

Saves live in your browser's local storage, so they stay on that browser and that device. Everything you've done is kept: where you are, the time, what you're carrying, what you've learned and who told you, the talismans you've moved, the doors you've left open, the relics, and who in town is still alive.

## Skills, trust and gear

Press **C** for your character sheet.

**Skills** grow as you use them, up to level 5, and each level adds a perk:

| Skill | Grows from | Perk |
| --- | --- | --- |
| Endurance | Running | Running tires you less and you recover faster |
| Farming | Planting, watering, harvesting, the hens and the cow | Bigger harvests, extra eggs, more corn |
| Scavenging | Picking things up, searching, looking in cars | Searches turn up more, sometimes two things |
| Nerve | Being close to them and keeping your head | They notice you later, fewer hallucinations, noises wake you less |

**Inventory.** Everything you pick up goes into one inventory (I), sorted into food and drink, supplies, tools, gear, books, things and quest items. Each item has a weight; carry more than 25 kg (35 with Nessa's satchel) and you're too heavy to run. In the inventory, W/S choose, A/D change tab, E uses the item (eat, drink, read, wear or take off, swap batteries, strike a flare) and X drops it in a sack on the ground you can come back for. The world waits while you're in a menu.

**Containers.** Shelves, counters, cupboards, dressers, wardrobes, iceboxes and crates all hold things, and what's inside depends on where they are: food in kitchens and iceboxes, keepsakes in dressers, stock on the store's shelves, whiskey at the Lantern, batteries and flares in the sheriff's office, sleeping draughts at the clinic, seeds in the barn. Open one with E and move things across (E for one, X for the stack, R to take everything). What you leave stays where you left it. Four skill books are out there to find; reading one teaches you something.

**Things** like a pocket watch, a harmonica or a hair ribbon are worth nothing, except to the right person: everyone in town has a favorite gift.

**Trust.** Everyone starts as a stranger. Talking each day, giving them something to eat (everyone has a favorite), doing the farm chores, filling the pantry and pulling them out of a creature's grip all raise it. At *Acquaintance* they'll ask you for help; at *Close* they tell you who they were before Harrow's End (it goes on your character sheet).

**Tasks** (in your journal once someone asks) pay out in gear, one piece per slot:

| Who | Task | Reward |
| --- | --- | --- |
| Pip | Find Biscuit's collar in the woods east of the farm | Tanner work boots: faster recovery, running tires you less |
| Dale | Hang a talisman in the empty house | Police flashlight: brighter, wider, batteries last longer |
| Marisol | Bring twelve meals' worth to the pantry | Wool hat: tiredness builds slower |
| Ruth | Bring her eight eggs | Leather gloves: one more of everything you harvest |
| Nessa | Fix the Lantern's generator (spark plug from the gas station, fuel from the barn) | Canvas satchel: canteen holds five. The Lantern keeps its lights in a power cut |
| Dr. Vance | Find three first-aid kits (sheriff's office, chapel, empty house) | Dark wool coat: they notice you later |

## Food, water and the farm

You get hungry and thirsty. Thirst comes faster: you'll want a drink every half a day or so, and a real meal about once a day. Hungry or thirsty, your stamina shrinks; worse than that and you slow down and the world dims. Go long enough with nothing and you collapse. The first time it happens in town, someone finds you and you wake up in the clinic the next morning. After that, or out in the woods, or with nobody left alive to find you, you don't wake up.

**Water.** Most houses have a working tap, though nobody can explain where the water comes from. Some mornings the taps run dry until someone turns the valve at the foot of the water tower. The hand pump by the farmhouse always works. The general store has a canteen (three drinks, refill at any tap or the pump).

**Food.** Everyone in town eats from the pantry in the diner's kitchen, and each living person eats a day's worth every dawn. Bring what you grow and gather to the pantry, take a meal when you need one, or eat at the counter while Marisol is cooking. The general store has a few cans left, and Ruth will give you bread.

**The farm.**
- **Garden:** eight plots west of the corn. Take seeds from the sacks in the barn (once a day), plant them, and water them every day with the watering can from the barn; they're ready in three days. Two days without water and they die, and ripe plants rot if you leave them.
- **Hens:** five, in the coop south-west of the farmhouse. Scatter feed every day and they lay the next morning. Latch the coop at dusk, or something will get in. Unfed for four days, they start dying.
- **The cow:** in the barn. She needs hay and a full trough (two cans of water) every day before she gives milk. Neglect her and she falls sick, then dies. Keep the barn door shut at night.
- **Corn:** pick a few ears a day from the end of the field.

Abel and Ruth do the farm chores while they're alive, and Abel's corn feeds the town. If they die, all of it falls to you, and if the pantry runs dry the town goes hungry.

**Power.** The lights work, somehow. Some nights every light in town goes out at once, and stays out until someone resets the breakers on the post by the diner. Dale fixes it in the morning if he's alive.

## Sleep

You have to sleep. Stay awake too long and you get tired, then exhausted, then delirious: your stamina shrinks and is slower to come back, the edges of the screen blur and darken, you lose seconds to microsleeps, and you start seeing and hearing things that aren't there (figures in your peripheral vision that vanish when you look, knocking at the door, footsteps behind you, a friend calling your name).

Press **E** on a bed, cot, couch or armchair to sleep there, or **Z** to lie down wherever you are. Where you sleep matters:

| Where | How well you rest |
| --- | --- |
| Bed | Best. A full night's rest in about seven hours |
| Cot | Nearly as good |
| Couch | Decent |
| Armchair | Poor, and you wake up sore |
| Floor | Poor, and you wake up sore |
| Ground | Worst. And if it's night and you're outside, something will probably find you |

Sore means less stamina until you get a proper night's sleep.

At night the things outside knock, rattle bottles, tap on the glass and say your name, and any of it can wake you. Every time they do, you get a little more insomnia: it takes longer to fall asleep, sleep restores you less, and you get tired faster. Bad enough insomnia makes you delirious even when you've slept. A long, unbroken sleep eases it.

To sleep through the night:
- **Earplugs.** There's a tin of wax earplugs by the till in the general store.
- **A back room.** Sleep in a bedroom or storeroom behind an interior wall, away from the door and front windows.
- **Company.** Sleep in a house where some of the townsfolk are.
- **Dr. Vance's draught.** If you look like you're not sleeping, her check-up comes with a sleeping draught. Almost nothing will wake you, so only take it behind a talisman.

## The town

| Who | Where | Notes |
| --- | --- | --- |
| Sheriff Dale Boone | Patrols the road | Lives with his family in the Boone house |
| Marisol Boone | Runs the diner | Dale's wife; wrote the note on the counter |
| Eli Boone | Hangs around the chapel | Their son, 15 |
| Dr. Imogen Vance | The clinic | A surgeon; lives at the clinic |
| Abel and Ruth Tanner | The farm, east of town | With their kids June (9) and Pip (6) |
| Cormac Reilly | The Lantern (bar) | Lives there with his daughter Nessa |

Everyone keeps a daily routine: out to work in the morning, home before dark. They open and close doors as they go, glance at you as you pass, say hello, and shout at you to get inside if they catch you out at dusk. You can stay the night with any of them.

The townsfolk aren't safe either. The things at night hunt anyone they find outside or in a room without a talisman. Once in a while one of the grown-ups loses track of time and starts home after dark (you'll hear at dusk that nobody has seen them leave). If you take the talisman off someone's wall, that family goes to sleep somewhere that still has one, and they'll tell you so; only if nowhere in town is protected are they left in the open. Someone who gets caught has a fair chance to fight free, and the town never loses more than one person in a night. When one of them catches someone it holds on for a couple of seconds while they struggle; a flare dropped beside them in that moment drives it off, and they'll run for home. Whoever dies stays dead, and the people who loved them will tell you about it the next time you talk. They leave their things where they fell, and if they knew something you needed, you'll find it written there.

Talking to someone opens a menu: ask about getting out, about the things at night, about the other townsfolk, ask for a favor (coffee from Marisol makes running less tiring, bread from Ruth helps you get your breath back, Dale and Nessa hand over batteries, Eli shares a survival tip), or just chat. Options with something new to hear are marked. People talk with their hands and their heads, and their mouths move with a murmur of voice as they speak.

The buildings have working doors, clear glass windows you can see through in both directions, porches with posts, railings and steps, shutters, chimneys and furnished interiors split into rooms, with wallpaper or panelling, ceiling lights, and furniture you can recognise: fridges, stoves, sinks with taps, stocked shelves. The Boone house and the farmhouse have a living room with a kitchen and fireplace, and a bedroom behind. The sheriff's office has two fully enclosed barred cells. The diner has a kitchen behind the counter, the Lantern has a storeroom where the Reillys sleep, and the clinic has a waiting room and an exam room. There's also a general store, a gas station, a water tower, a payphone outside the diner, power lines down the main street and picket fences in front of the houses. Abandoned cars sit around town and along the road; every one of them has something inside worth a look. The barn, Hal Cobb's house, the chapel, the store, the gas station and the empty house have no talisman.

## Sound

All sound is generated in the browser. There's a low drone that darkens as night falls, sparse piano-like notes, and tremolo strings that rise when something is hunting you. During the day you hear birds; at night, crickets, owls, distant screams, laughter in the trees and twigs snapping behind you. Creature sounds come from where the creature is: knocks at the door, tapping on the glass, the Milkman's bottles, the Bride's humming. The crickets go quiet when one of them is close. Sound is muffled indoors, and you breathe hard when you're winded or being chased. Headphones help.

## The things at night

Most of them look like ordinary people, until you're close enough to see the smile: far too wide, far too many teeth, and eyes that never relax. Some you'll learn to recognize. Each one has its own look, its own way of hunting and its own voice at the door. None of them moves faster than you walk, so if you keep moving and don't get cornered you can stay ahead, and running buys you distance until your breath gives out. The townsfolk will warn you about them, and the first time you see one, it goes into your journal.

| Creature | First night | What it does |
| --- | --- | --- |
| The Milkman | 1 | White uniform, cap, a crate of bottles. Walks a route door to door every night, rattling his bottles and offering a delivery. You hear the clink before you see him. |
| The Bride | 1 | Grey-hemmed wedding dress, veil, bouquet. Hums the wedding march. Slower than you, but once she has seen you she never gives up until morning. |
| The Boxer | 2 | Red gloves and trunks, guard up. Charges in long bursts, then stops and bounces on his toes. Run while he's waiting for the bell. |
| The Twins | 2 | Two women in matching yellow sweaters. Move side by side and say everything twice. |
| The Gentleman | 3 | Top hat, tailcoat, cane. Slow and polite, but when he spots you he rings a bell and every creature nearby comes for you. |
| The Nurse | 3 | White uniform and cap. Claims Dr. Vance sent her. Dr. Vance has never had a nurse. |

## How it works

- **Day and night.** A full day takes about 16 minutes, and night lasts about 6½ of them. People head home in the late afternoon; a bell rings at dusk. More creatures come each night, and they spread out over everyone still alive: each person in town draws as many as you do, so going out into the woods means most of them are back in town, not on your heels. The Bride always comes for you.
- **Talismans.** A room is safe only while a talisman hangs by its door. Creatures can't cross that doorway; they knock and try to talk you into opening up, sometimes in the voice of someone you know. In a room without a talisman, a closed door won't stop them. You can carry one talisman at a time and move it from room to room.
- **The loop.** Walk out of town in any direction and you come back in from the other side.
- **Finding the way out.** Nothing tells you what to do at the start. You learn it from the townsfolk, from notes, and by stumbling onto things in the woods. Characters with something new to say are marked when you look at them, and everything you learn goes into your journal. The map belonged to a man who went missing, and you have to find it.

## Spoilers

<details>
<summary>The full path out</summary>

- Ask Marisol or Dale about leaving: they point you to **Hal Cobb's house**, which holds his map and notebook.
- Four places in the woods each hold a relic:
  - **The bus (NW):** June tells you about it. Return three carved figures hidden around it.
  - **The stones (NE):** Ruth tells you about them; Nessa or a note gives the order (eye, hand, moon, tooth, door).
  - **The radio tower (SW):** Eli tells you about it. Tune the receiver to the frequency written on the shack wall (it changes every game) and listen to the end.
  - **The well (SE):** Dr. Vance tells you about it. It only gives after dark, and the crank draws every creature to you. Bring a talisman for the shed.
- Abel, Cormac or Hal's notebook tells you about the **waystone** under the NOW LEAVING sign. Fill its four hollows, then walk the road north in daylight.
- If they catch you, you wake up in the diner the next morning. You keep your progress.
- Once the waystone is full, every townsperson you talk to gets a new option: tell them the road is open. Most will meet you by the road in daylight. Dale stays while his family is alive, and Dr. Vance stays unless everyone else is gone.
- The ending tells you who walked out with you, who stayed, who never heard, and who didn't live to see it, and its title changes with how many you brought.

</details>

## Tech

A single `index.html` built with [three.js](https://threejs.org/) r128 (loaded from cdnjs). All models, textures and sounds are generated in code, so there are no asset files. Textures (clapboard, shingles, brick, stone, planks, asphalt) are painted from tileable noise at load time and mapped by world position, so they keep their scale on every surface. The sun moves across the sky and casts shadows that follow you, the flashlight casts its own shadows, and the night sky has stars and a moon. People are built from dozens of small shapes (faces, hands, collars, buttons, hats) and merged into one vertex-coloured mesh per body segment, with knees and elbows that bend as they walk. Static geometry is merged by material into a handful of draw calls, and the forest, grass, undergrowth and crops are instanced.

For testing, open the page with `#debug` on the end of the URL. That exposes the game state as `window.__he` in the browser console, including `__he.step(n)` to fast-forward the simulation by `n` frames.
