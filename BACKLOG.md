# Sundown Row: backlog

Updated 2026-12-25. BC decides the order. Plan: `ideas/n1/PLAN.md` at the repo root.

## Done

- 2026-12-05: reference review, name check, MVP plan and brief (`ideas/n1/PLAN.md`, `ideas/n1/BRIEF.md`).

- 2026-12-06: 0.1.0 The first night released. The street, the clock, riding, paying, the Whistle, drifters, deputies, carpenters, barricades, sneaks, the star and Retry the night.

- 2026-12-07: 0.2.0 The town released. Office levels, new plots, the Ranch and ranch hands, street lamps, lookouts, the stagecoach, five nights with bigger raids, twelve achievements, the sheriff puppet rig, the jackrabbit deputy and no sun string.

- 2026-12-09: 0.3.0 The gang released. Rammers with barrels, Snuffers that put out lamps, mixed raids, the dust cloud, the easy pack, Ease this night, the stagecoach from day 1, a strongbox a day, tumbleweed coins, the night edge, fifteen achievements, the cat sheriff on a penny-farthing, the painted tin outlaw sneak and a new start screen.

- 2026-12-11: 0.4.0 The railroad released. Ten nights, the toy train and the win, four new achievements (19), win stats on Records, the painted Rammer, more Reduce motion stills and the six fresh review fixes (P17).

- 2026-12-24: 0.5.0 The look released. The painted town (office at three levels, barn, crates, planks, lamps, lookouts, signs, campfires, hideouts), the painted train and Snuffer, landscape only with the turn card, Steady raids between Greenhorn and Rough and the fresh review fixes.

- 2026-12-24: 0.6.0 Music and title released. Start screen, day and night music, a wooden sound for every event, the title font Rye, a Credits page and the Menu button closes an open talk box first. Picks by BC: Cattails, Hillbilly Swing, Southern Gothic, Rye and Wooden toy box.

- 2026-12-25: 0.6.1 Lost horseshoes released. Ten finds with clues and story lines, the Journal, the lucky board, the percent done, three stars, the achievement Lucky Ten (20), the painted prairie dog drifter (picked by BC) and two small fixes.

- 2026-12-25: 0.6.2 Daily goals and levels released. Three goals a day, a daily gift, the sheriff's level, seventeen looks for the hat, bicycle, coat and lamp glow, the Looks page, the painted badger carpenter (picked by BC) and notes that show on the screen again.

## Now

- 0.6 The hook is complete.
- Next, when BC says so, from the 2026-12-24 review: the late game. From day 6 there is little left to buy, and Greenhorn has almost no danger. Ideas: a third barricade level and one new thing to spend coins on.
- Open: no person has played all ten nights by hand.
- Shared kit idea: the list page scrolls with a controller by itself. This game does it with a small helper of its own.
- Shared kit idea: the save writer on Windows. If another program holds the new file open at the wrong moment, the slot can read Empty until the next save, though the backup is there. Seen only in a forced test.
- Shared kit idea: the note box can end up with no width when it joins a finished screen, so notes are drawn outside it. This game fixes it in its own code.
- The next painted characters: the ranch hands, then the stagecoach. They are still simple shapes.

## Asked for by BC, not built yet

- Nothing open. The MVP in `ideas/n1/PLAN.md` is built.

## Ideas to choose from (BC picks by number)

1. Knock out a hideout. Pay for a posse that rides out by day and closes one bandit hideout, so that side goes quiet for a few nights.
2. Pay the rail crew. Spend coins to bring the train a night sooner. A choice between safety now and winning sooner.
3. Endless nights. After the train, nights keep growing. Best night count is the record.
4. A bank. It holds spare coins and pays a little extra each sunrise.
5. A bandit boss on night 10. Off until BC says so (no bosses on N6, N14 and N63).
6. Two riders on one screen. A second sheriff with a second controller.
7. Dust storms. Some nights shorten how far deputies see, so lamps matter more.
8. A water tower. Carpenters mend faster near it.
9. Wanted posters. Each bandit kind unwound a set number of times fills a poster in the journal.
10. A wagon barricade. A barricade a carpenter can push one plot outward.

## Later

- A second street with its own look, such as a mining camp or a river crossing (G4.13). Only after BC says Sundown Row plays right.
- Horse stamina and grazing, if riding needs more to it.

## Not planned (they break the pillars)

- Build or hire menus during play. Pillar 1: everything happens on the street.
- Direct orders to one worker. Pillar 2: the town works for itself.
- An attack button for the sheriff (BC picked coins plus one move, 2026-12-05).
- Purchases, ads, wait timers and online play (G6.13).

## Decisions from BC

- 2026-11-16, 6:55 PM: "Calm rules don't apply" to N1. It plays as the original does, with raiders and a way to fail.
- 2026-12-05, evening: "Plan N1".
- 2026-12-05, evening: theme pick, toy western. The name Lantern Keep was taken, so the theme came with the working name Sundown Row.
- 2026-12-05, evening: fail state pick, retry the night. Lose the star and the game rewinds to that morning. BC was told it needs a small G4.1 override.
- 2026-12-05, evening: hero control pick, coins plus one move.
- 2026-12-05, evening: "Yes, start 0.1". The brief is approved and the game starts now.
- 2026-12-06: "commit it then keep going on the plan". The plan, brief, starter folder and build briefs are committed (`b0fa3cb`).
- 2026-12-06: look pick, style test 2. Flat cut-out wood figures, teal and indigo cardboard mesas and a felt street.
- 2026-12-06: sheriff pick, option A. Later the same day BC: "i dont like the main character, we need to redesign this". He asked for new ideas, picked idea 1, an armadillo sheriff riding a roadrunner, and approved him in game ("Yes, keep going").
- 2026-12-06: (earlier) option A. Backdrop: "Yes, use them" for the mesas and the street strip.
- 2026-12-06: "Yes, publish 0.1.0". Released the same afternoon.
- 2026-12-06: "Yes, write 0.2". The 0.2 brief and three build briefs are written.
- 2026-12-06: "Yes, bigger raids now". 0.2 makes nights 2 to 5 bigger, sneaks only.
- 2026-12-06: "the animation of the character needs to be improved. we need to add better images for each character. 1 in each release". Picks: a puppet rig for the sheriff and the deputy first, option 1, the jackrabbit. Piece P8 in 0.2.
- 2026-12-06: the string over the sun goes ("i dont like it"). P8.
- 2026-12-06: "complete the next release and release it to game shelf". Finish and ship 0.2, then pause.
- 2026-12-07: "improve the animation in this release", scope "Sheriff and deputy". Polish added to P8: crouch, skid and dust, quick turn, hat tip on pay and a puff on whistle.
- 2026-12-08: "move on to the next release of sundown row". Full 0.3 with the sneak bandit painted. Bandit pick: idea 1, the masked tin outlaw with a loot sack.
- 2026-12-08: "I still dont like the main character. we need to redesign this before moving forward. We also need more ways to get coins early on to progress." Hero pick: idea 4, a tabby cat sheriff on a penny-farthing. Approved in game: "Yes, keep him". Coins: strongboxes out of town, tumbleweed coins and the stagecoach from day 1.
- 2026-12-09: Shelf picture for 0.3.0: option 1, the Rammer's barrel.
- 2026-12-24: "Paint the town first", over fixing the late game first. Art approved the same day: "Town yes, Snuffer 1".
