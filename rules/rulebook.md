# Rulebook - High-Performance Team (v0.43 draft)

Status: prototype draft, first full playthrough done (2026-09-25). Bump this version header
whenever a playtest changes a rule, and log the change in
[../playtests/README.md](../playtests/README.md).

> **v0.43 (2026-12-12): Shared Practice from the Zone takes two flips, and Cross-Trained is a 2nd column.** Shared Practice +1 now comes for **every second tile that flips to its stacked face** (it was every flip), §8. **Cross-Trained** (Capability +1 for the team) now fires the first time a character has squares in a **2nd column** of their own SPECIMEN, not a 2nd or 3rd row, §8. On THE DEVELOPMENT the Cross-Trained strip is now first and in the Capability colour. **Not yet simulated:** `balance_sim.py` still pays Shared Practice on every flip and Cross-Trained on a new row.

> **v0.42 (2026-11-25): Demo gives +1 Adaptability again (it was +2 since v0.39), and the cards say what Plan does.** The Demo card is reworded so the presenter, the Capital gate and the three rewards read in order. **The Plan card says it covers ONE feature,** and the Work card now shows the +1 extra Work a Planned feature earns. No other rule changes except that **Reflect no longer gives +1 Motivation to characters on 3 or less** (the Reflect card also loses its "Look back at last week." line). **Not yet simulated:** `balance_sim.py` still has Demo at +2.

> **v0.41 (2026-11-25): Learn never flips a tile.** Learn covers a **free square**, one with **no tile on the Zone yet**, and always puts a tile down. Only **Teach** flips a tile to its stacked face, so Shared Practice from the Zone now comes from Teach (and from two characters starting on the same square), never from Learn (§7, §8). If two characters want the same free square on one Learn card, only one may take it. The Learn card is reprinted to say so, and the Reflect card is reworded with no rule change. **Not yet simulated:** `balance_sim.py` still lets Learn flip.

> **v0.40 (2026-11-14): lower starting values, after the latest playtest.** **Everyone starts on Motivation 3 (was 5) and the adapt pool opens with 2 tokens (was 3).** Simulated with the optimal strategy (`--staging v40`): failure 8%, quits 0.21 a game. **Management Events can only be cancelled by paying 1-2 Capital from the character with the most Capital (1 for a cost-1 Event, 2 for the rest) or with a Hero**; tokens and Authorized Voice no longer work on them (§6.1, §18). **A Competitive character's repeat Hero is no longer free: every Hero after the first costs 2 Motivation and gives no +2 Capital** (§5.1, §5.2). **Motivation timing is now one table** (§6.1, "The week at a glance"): payments move at once, everything else is counted once at step 7. The Onboarding replacement also starts on Motivation 3, §12.

> **v0.39 (2026-10-26): the least-played moves are buffed; the upper score line stays at 160.** The simulator found Demo (46% of optimal games), Workshop (77%) and Take One For The Team (never) the least played. **Demo now gives +2 Adaptability (was +1), Workshop +4 (was +3), and Take One For The Team can be played in a week that already has an Engagement** (Trust still rises one step a week, so then it gives the +1 Capital only), §7, §5.2. **Not yet simulated** (`--staging v39`; v38 is the same game without these three changes). **A new Event, THE FIXED PART (Amdahl's Law: no Work card makes more than 2 Work this week), makes the deck 26 cards.**

> **v0.38 (2026-10-26): the cards are re-staged.** **Week 1: Work, Engagement, Learn, Celebrate. Week 2: Teach and Plan. Week 3: Workshop, Demo and Reflect.** Everything else stays as v0.37 (Motivation, the Need and the Ledger in week 2; Events, Adapt, the pool and the Hero in week 3). Demo and Reflect now open in week 3, the same week the adapt pool does, so their adapt token has no "from week 3" caveat any more. Plan moved from week 1 to week 2 (it does nothing at Shared Practice 1 or less anyway). Celebrate in week 1 has nothing to lift yet, since nobody is on 3 or less before the grind starts in week 2. **The habitus is staged too: week 1 education and skill, week 2 upbringing and instinct, week 3 values, the Hero and the Need.** The Need moves from week 2 to week 3, so Combos (which need the Need, Demo, Reflect, the Workshop or the Hero) are all week 3 now. **Simulated 2026-10-26 (`--staging v38`, 5 players, 8 weeks, 2000 games each): the starting values hold - Motivation 5, adapt pool 3, Ledger tracks 1, score lines 100 and 160.** Balanced play: 3% failures, last feature banked in week 7.1, 59% above 160. Invested play: 5.5% failures, week 7.2, 43% above 160. Optimal play (the policy the search settles on, the same after a deeper search): 7% failures, week 7.5, 51% above 160, and 80% of its games reach 148, but **the upper line stays at 160 (decided 2026-10-26)**. A Ledger that starts at 2 is too easy (the project is done in week 6 and about a fifth of games end below 100), Motivation 4 and a pool of 2 are each a little harsher, a pool of 4 a little safer.

> **v0.37 (2026-10-21): week 2 was too complicated (playtest 2026-10-20), so the staging is re-cut.** **Week 1** is the project only: Work, Engagement, Plan. **Week 2** is the team and its people: the Ledger, **Motivation** (the grind, **your Need**, Celebrate), Demo, Learn, Teach, Reflect, Combos. **Week 3** is reality: **Shit Happens and Adapt, the adapt pool, the Hero and the Workshop, all together** - so Events are drawn from week 3 (weeks 3-8, the deadline week included: **twelve**), and Reflect and Demo add adapt tokens from week 3. **Week 4** is THE DEVELOPMENT, Flex and Overtime (they were week 3). Weeks 5-8 open nothing. The Need and the grind start in week 2 (they were week 1); Celebrate and Workshop moved with the systems they serve (Celebrate with Motivation, Workshop with adapt tokens). **THE DATE MOVES UP is only held back in the last week**: the Hero it needs opens in the same week as Events. **Starting values checked by the simulator (2026-10-21, 5 players, 8 weeks): Motivation 5 and a pool of 3 hold.** Motivation 3 and a pool of 1 are clearly worse, and a pool of 4 is too safe. **Work Costs are now A3 B5 C5 D4 E3 F2 (22 Work; v0.37 had A4 B5 C5 D4 E3 F3, 24 Work, and v0.36 18), and the upper score line is 5 × characters + 135 (160 at five players, was 150)** after the 2026-10-22 runs (§3.2, §20, §16). The Event-day figures in §3.2 are not re-derived. **Plan no longer carries into the next week on a High feature (§7).**

> **v0.36 (2026-10-13): Need starts in week 1.** Every character's Need is read when week 1 closes, not week 2 (§3.0, §5), and the Need tile is in play from setup. Week 2 no longer opens it. The Quality Need's -3 now applies in week 1 too (a Quality character with no Work added in week 1 loses 3), and the Autonomy Need is met in week 1 because no Event is drawn yet. In week 1 only Work, Engagement, Celebrate, Workshop and Plan exist, so Hierarchy is met only by a Workshop, Community only by an Engagement, and Recognition only by a banked feature. The simulator reads it from week 1 (`Rules.need_from_week`); **the balance figures have not been re-run.** **THE DATE MOVES UP drawn in week 2 or the last week is discarded and a new Event drawn** (it used to be put back in week 2, and do nothing in the last week), §6.1, §11.

> ## BALANCE PASS (2026-10-11 to 2026-10-12, v0.35)
> **The Flex marker is two-sided** (five are printed, the team still holds at most one): the owed face is up while the day is owed; to give the day back you place it in a weekday slot and **flip** it, and it goes back to the supply at the close. No scoring change, §7.
> **Demo also gives the character who receives its +1 Capital +1 Motivation** (a public success lifts you), §7. **EQUIPMENT OUTAGE no longer costs everyone 1 Motivation**: it removes one Work card and only Hierarchy characters lose 1 Motivation, §11. **Psychological Safety meets the Community Need only in a week when no Management or People Event landed on the team**; otherwise it takes an Engagement or a Reflect, §5. **Demo also gives the team +1 Adaptability at the close**, §7.
> **Own It now takes the blame for an uncancelled Event** (unlimited, but it needs an Event to land): the character loses 1 Motivation and the team gains +1 Trust at once; Trust 1 or less still costs them 1 Motivation, and the old +1 at Trust 3 or more is gone. It shares Trust's one step a week, §5.2. Grounded in Edmondson 1996, Nembhard & Edmondson 2006, Kim et al. 2004 and Mayer et al. 1995.
> **Take One For The Team is played by a Dependable character only** (it was open to anyone for 1 Motivation): 2 Motivation for +1 Trust and +1 Capital, at once, once a week, §7, §5.2. **THE DATE MOVES UP is not in play in week 2** (put it back and redraw), §11.
> **Combos open from week 1** (they opened in week 5), §3.0, §18.1.
> **Speak Up no longer reads Standing. Once a game its holder may give any teammate +1 Motivation** (the gift needs Trust over 2, and can be given at any time up to the quit check at step 7; cap 5), §5.2. It used to pay +2 Motivation at Standing 3 or more and cost 1 at Standing 1 or less. **Authorized Voice now flips at Standing 4.** **The upper threshold is now 5 × characters + 75** (100 at five players), §16. **STATUS MEETING now costs only Autonomy characters 1 Motivation** (it used to cost everyone 1, Autonomy 2, Hierarchy none), §11.> **THE DATE MOVES UP now moves the deadline one week closer** (the week marker goes one box down on THE CLOCK, for good), and it does nothing in the last week. **Only someone saying no cancels it: a Speak Up Hero or Authorized Voice.** Adaptability tokens, Habits and Trust cannot buy it off, and it has no ADAPT cost any more (it used to cost 3 and make every Work card this week produce 1 less), §6.1, §11.> **THE AUDIT and EVERYONE IS EQUAL cost 1 less Adaptability while the plinth holds 1 feature or none** (so 1 instead of 2 in the opening weeks; it stacks with a Habit), §6.1, §11.> **Demo opens in week 2** (it was week 3). **Only Work meets the Quality Need** (a Demo does not, §5). **The Challenge instinct is now Speak Up and reads Standing**, not the Adaptability pool (§5.2). **The Take Charge instinct is now Own It** (it reads Trust).
> **New action card: Onboarding.** After a quit, the replacement only joins when the team lays Onboarding, which costs a day (§7, §13). All the quitting rules are printed on that card.
> **A quit costs 40 Team Score** (it was 20), §16. **Everyone starts on Motivation 5** (it was 4 for one pass; the Onboarding card says so too). **A Demo no longer protects a feature from NEGATIVE FEEDBACK.** **Coordinate is renamed Engagement** (Wenger's mutual engagement; card text now cites Wenger and Edmondson). **Rushed Onboarding is removed**: a replacement joins at once with no penalty (§12). **Plan does nothing at Shared Practice 1 or less, so nothing in week 1, and nothing on a Low complexity feature** (it was 0 or less), §4. **Only Work meets the Quality Need**, so a team can't live on Demos, §5. **Authorized Voice cancels only Management or Customer Events** (it cancelled any Event), §18. **The upper threshold is now 5 × characters + 125 and the lower 5 × characters + 75** (150 and 100 at five players; they were +45 and −15), §16. **If a feature is missing the Team Score is 0, and it is never below 0**, §16. **Recognition's +1 Motivation to a teammate fires once a week for the whole team** (it fired on every Capital gain), §5.1. **Workshop no longer meets the Community Need** (only an Engagement or a Reflect does; it still meets Hierarchy), §5, §7. **Engage now loses 1 Motivation only in weeks 5 and 6** (it was every week from week 4; week 4 and weeks 7-8 are now free), §5.2. **REORGANISED now costs only Autonomy characters 1 Motivation and EVERYTHING AT ONCE only Hierarchy characters 1** (both used to cost everyone 1), §11. **Authorized Voice now flips at Standing 4** (it was 5), §18.
> **When a character quits, everyone still in the team loses 1 Motivation** (§6.1, §16).
> **Teach may also step diagonally** (Learn stays left or right in your own row), but **only onto a square someone already covers**: it only flips a tile to stacked, never puts one down, §7, §8.
> **Plan does nothing on Low complexity features** (A and E) and gives +1 per Work card on Medium and High ones (B, C, D, F), §7. B and C are Medium in the sim, as printed.
> **Reflect: at most one a week** (one card, §7). **Celebrate does nothing if the team also celebrated last week** (the sim's best play was celebrating almost every week), §7. **Plan is open from week 1; Learn, Teach and Reflect open in week 2** (they were week 3), §3.0. **Celebrate: at most one a week** too (one card), and the Onboarding card is now on the first Activity sheet, so sheet 5c is gone. **Align and Workshop are merged into one card, Workshop: +3 Adaptability, every character pays 1 Motivation, open from week 1** (the old Workshop was +1 and free; the old Align was +3 and opened in week 2).
> **Starting Motivation is 5** (was 3, then 4), and **Take One For The Team moves Trust at once, from week 1** (§7), so a Dependable character can pay for it early (§5.2). **Team Score: each feature and each Habit held is now worth 12** (was 10), §16.
> **Motivation economy:** Bookish gets **+2** for Learn and Hands-On **+2** for Teach (their dislike stays −1), and a Legs
> strength now pays at track **3 or more** instead of 4, §5. **Team Score** now counts **12 per Habit held**, and has **two thresholds**: 5 × characters + 75 (Sustainable
> Performance) and 5 × characters + 125 (Sustainable High Performance), §16. **Celebrate** gives +1 only to
> characters on 3 or less and only if there is something to celebrate (a feature banked, or every Event
> cancelled), §7. **Reflect** with evidence also gives +1 Motivation to characters on 3 or less, fills the
> matching Team Reflexivity well **and** still gives the pool token; a spent token counts as process
> evidence, §7, §18. **Align** gives +3 Adaptability. Eight Events cost 1 more to cancel: BUDGET CUT,
> REQUIREMENTS CHANGE, PRIORITY CHANGES, FALSE START (now 2); STATUS MEETING, NEGATIVE FEEDBACK, SCOPE
> CREEP, EQUIPMENT OUTAGE (now 3), §6.1. **Trust no longer cancels an Event**: the "Trust 4+, one Event a week"
> rule is gone (§4, §6.1); Trust 4 still turns over the Psychological Safety Habit. **Capital:** banking a feature
> no longer pays Capital to anyone, the Work + Plan combo is gone, and **Cross-Trained** now fires on a **2nd row** and
> pays the **team Capability +1**, not Capital (§5.1, §8). **The team holds at most one Flex marker**, §7, HERO MOMENT. **Needs:** Quality is met only by Work added (-3 without), Recognition is also met when the team held a Demo, and Hierarchy is met by a Teach, Learn or Workshop (§5). **Plan** now only does nothing at Shared Practice 0, so it works from the week it appears (§4).
> Thresholds and costs are first guesses from the simulator.

> ## TEAM REFLEXIVITY: NOT A POOL FLIP ANY MORE, BACK AS A REFLECT HABIT (2026-10-10)
> Adaptability is a currency, so the old flip ("the pool holds 4") and its row on THE TEAM are gone.
> **Team Reflexivity returns, earned by Reflect** (§18): a Reflect that finds real evidence may bank
> its token in one of three HABIT wells beside the pool on SHIT HAPPENS - **◎ objectives, ↝ strategy,
> ↻ process**, West's three objects of reflection - and **three filled wells turn the coin over for
> good**. There are five Habits again. The Customer Event cards and the Quality Need
> tile that print it are correct as printed. The old rules and the other ways to bring it back are
> kept in [../extensions/team-reflexivity/README.md](../extensions/team-reflexivity/README.md).

> **v0.33 - two Management Events about power** (§6.1, §11). **EVERYONE IS EQUAL** (cost 2): no
> Hero, no Authorized Voice and no Capital gained this week - with nobody to speak for the team,
> nobody does. **THE WOLF** is the first Event that **cannot be cancelled**: not by tokens, a
> Hero or Authorized Voice. Management goes after the standing of the character with the most
> Capital: **they stay on the team, but their Capital is erased** unless the team **steps up** to
> protect them - that character gains +1 Capital, at the price of **every
> character losing 1 Motivation**. Stepping up is
> not a Hero play (no Hero tile, no Legs trigger, no 3-Motivation gate). The deck is now 25
> cards (24 can be bought out; average cost 1.8). Drawn from Nietzsche (the shepherd who is told
> he is a sheep, so that nobody guards the flock) and Foucault's pastoral power; see
> `docs/theoretical-sources.md`. Never played. **Also in v0.33, no rule change:** the Zone tiles
> are printed in the Ledger colours of what they pay (one-person face Capability, stacked face
> Shared Practice, §8), and the printed explanations of what the Ledger reads off the Zone
> (leaflet, THE DEVELOPMENT, the tile sheet, the Teach and Learn cards) use the §8 wording. Also
> no rule change: Trust 1 or less stops only **Teach** (never Learn), and Teach is listed among the cards
> that open in week 2 (§3.0); Plan is open from week 1.
>
> **Rulebook brought in line with the printed cards and boards (2026-10-10).** The cards and boards
> are the authority where they differ. **(12) Learn is done by the whole team, not one named
> character:** every character marks a free square beside one they cover, in their own row, so one
> Learn card can add up to five new squares (four Learns can cover the whole Zone). This replaces
> v0.32 (4), "the team names the learner". Every Activity card is the team's; only **Demo** hands
> a gain (+1 Capital) to one character. **(13) The Autonomy Need is "at most 1 Event landed on
> the team"** (was "no Event landed"): with two Events a week from week 2, simulation showed Autonomy
> characters quit at 1.6 to 1.9 times the average; at most 1 brings that to 1.25 to 1.4.
> **(14) ALIGN is a new card: the meeting nobody wants and everybody sits through.** Every
> character pays 1 Motivation and the team gets +2 Adaptability. It is the one way to turn Motivation
> into Adaptability, and only that way (§7). **(15) Unclear is removed from the game**, with the
> flag and everything that set or cleared it: Plan has no exception and Demo clears nothing. The old
> Align card (which also cleared Unclear) was then identical to Workshop, so it is gone and the second
> copy on the card sheet is a Workshop. UNCLEAR REQUIREMENT is now **REQUIREMENTS CHANGE** (the
> unbanked feature with the most Work left loses 1 Work it already has) and THE DATE MOVES UP now
> moves the deadline one week closer (a Speak Up Hero or Authorized Voice cancels it). **(16) Every card says when its
> result arrives** (§7): Work counters and Ledger steps at the close of the week, adapt tokens at the
> close and spendable from the next week, Motivation with the grind. **(17) The three Team
> Reflexivity wells carry symbols** (target, route, cycle), not abbreviations (§18). **(18) Reflect
> looks back at last week**, not this one, and **any** of the three kinds of evidence now gives its
> +1 Shared Practice (before, only a bank or two adapted Events did, while a Hero or a lowered track
> filled a well but paid nothing). The card, the board and §18 use the same three symbols.
> **(19) A quit now costs 20 Team Score points, not 10** (§16): losing someone has to hurt more than
> the Motivation they would have added. A Quality character with no Work added for several weeks takes
> -3 a week and can quit; the balance runs now report how often that happens (the aim is never).
> **(20) The Quality Need's penalty is -3 again (2026-10-11), and Team Reflexivity no longer meets it:** the Motivation
> economy is generous enough now to carry it. **(21) Each Ledger track that
> finishes in the low band (0 or 1) costs 5 Team Score** (§16): a team that only ever invested in one
> track, such as Trust, no longer scores as well as a team that built all three. **(22) Celebrate is +1 Motivation, or +2 when a feature was banked** (was +2 / +3, §7): celebrating
> every week was the best play by far.
> **(1)** The fourth Base option is **Dependable** (spend 3
> Motivation: +1 Trust and +1 Capital), not By The Book (§5.2). **(2)** **Withdraw** reads the week,
> not Capability: +1 Motivation in weeks 1-3, -1 from week 4 (§5.2). **(3)** **Recognition**'s Need pays
> +1 Motivation like every other Need; it has no Habit (§5). **(4)** *(Superseded by (15): Unclear is gone.)* **(5)**
> §11 lists the 25 printed Event cards, with the category **People** (not Team). **(6)** The
> **Hero** panel opens in week 3, as printed on the person board (§3.0, §5.1). **(7)** Step 4 of the
> week is **THE REST HAPPENS**, as printed on the person board. **(8)** The three Ledger tracks
> **start at 1**, not 2, so the game opens with Teach, the first Work card of the week and Plan
> doing nothing (§3.3, §4). The low band is now one switched-off Activity per track, as printed on
> the Team board, instead of -1 on Work. Events can take a track to 0. A neutral Team Score is 3
> lower; the 88 threshold (§16) stays, and the §3.2 balance figures are **not yet recalibrated**.
> **(9)** The Adaptability pool **starts at 3 tokens**, not 2 (§3.3, §4). **(10)** Adaptability is a
> currency only: no row on THE TEAM and no pool flip. **Team Reflexivity** is earned by Reflect
> instead: one Reflect token banked in each of three HABIT wells (objectives, strategy, process) and one
> named change, then the coin turns over (§18). **Standing** is
> a row printed on THE TEAM from the start (no separate strip). **(11)** A Habit takes 1 off with a
> minimum of **0**: an Event that costs 1 is **free** for a team that holds the matching Habit (v0.22
> had made the minimum 1). Cost 2 and 3 Events cost 1 and 2. The eight cost-1 cards now read
> "SO IT IS FREE".

> **v0.32 - the Zone is tracked twice** (§5.1, §7, §8, §18.1). Tracking squares as tiles
> on one shared 5x5 grid, five people at once, was close to impossible at the table (playtest
> 2026-09-25). **(1) Every character has their own 5x5 grid in the SKILLS box on their person
> board** (the SPECIMEN; the box that used to be "Item space"), same rows and columns as the Zone
> board: it is the record of what *I* cover. **(2) The Zone board is the team's picture: 25
> two-sided tiles**, one-person face and stacked face (two or more cover the square). Whenever
> someone Learns or is Taught, they **mark their SPECIMEN, then put down or flip a tile on the
> Zone** - the tile is updated at that moment, never scanned for. **(3) Geometry unchanged:** one
> start square (Head row x Item column), Learn left/right in your own row, Teach up/down/left/right
> of the *teacher's* square into any row. The sideways card becomes a two-faced counter, and the
> 4-player empty-row rule is gone. **(4) The team names the learner** (Learn had said "your own
> row", which meant nothing once the cards became the team's). **(5) The Zone pays:** Capability
> +1 when a whole row or column of the Zone is tiled; Shared Practice +1 when a tile flips to
> stacked; Cross-Trained: Capability +1 for the team on a 2nd row of your own SPECIMEN. **Removed:** the +1 on a fully
> covered column's Activity card and the Teach+Learn combo (five combos now, §18.1).
> **(6) Deleted** the stale "Skills modify Activities" table (Skill match went in v0.31 (7));
> the Capital table's "Learn as the teacher" row now says Teach.
> **(7) The week is seven steps:** Motivation (the grind, Torso, Need, quits) is now its own
> step 7 after CLOSE instead of sitting inside it (§6.1, and the THE WEEK panel on the person board).

> **v0.31 (7) - Activity cards belong to the team, not a person** (§6.0, §6.1, §7): nobody
> plays or executes a card, and no character's Skill, Knowledge, Habitus or Capital is applied
> to it. **Skill match is removed** (§7, §10, §5.2 Head): with no executor there is nobody for it to apply to.
> The Autonomy Need is now "no Event landed on the team this week, or the team has Shared
> Repertoire", and every Need except Recognition also counts as met while the team has its
> vindicating Habit (§5). Recognition is "a feature was banked this week, or you spent your
> Hero" and the Hierarchy Need is "the team played a Teach card" (§5). Overtime is a sixth card
> the team plays (§7). **The week-2 Capital catch-up is dropped** (§3.0): Capital starts at 0 and
> is earned only through play, since no character plays a card any more.
>
> **v0.31 (8) - balance pass (2026-10-07).** **Event Adaptability cost now follows the Event's
> size** (§6.1): 8 cards cost 1, 11 cost 2, 4 cost 3 (average 1.8, was 2.8), so buying out a
> small Event is worth a day and a big one costs more. A Habit still takes 1 off, minimum 1, so
> it cannot lower a cost-1 card. **Sustainable High Performance now needs Team Score 88**
> (§16, was 80): a surviving team on a neutral Ledger with a last-week Celebrate reached 82-84.
> Refreshed the stale Work/Event figures in §3.2 and §11 (12 Events, 23 cards).
>
> **v0.31 - first full playtest (2026-09-25).** Four rule changes, one clarification.
> **(1) Adaptability is a shared currency, not a Ledger track** (§4, §6.1): a pile of **adapt tokens** the
> whole team earns and spends (cap 6), with no weekly refresh and no coin. Team Reflexivity (§18) now
> flips when the pile holds 4 at week close. **(2) The Ledger opens in one week:** Trust,
> Capability, Shared Practice, Standing, Capital and the Need check all arrive in week 2 (§3.0);
> week 3 keeps the Zone lift and the Flex/Overtime panel; week 4 opens nothing. **(3) Only Competitive (Base)
> has a reusable Hero** (§5.1, §5.2): everyone else keeps one Hero per game, and every Hero
> play, reusable or not, still needs 3 Motivation. **(4) The Quality Need now punishes a week with
> no Work** (§5, "Need gives bonus Motivation"): +1 if Work was added to a feature, −3 if none was -
> the weeks-1-to-3 Learn/Celebrate exploit finally has a character it hurts. **(5) "Replace a
> card" is gone from the Adapt step** (§6.1): Adaptability tokens now only cancel Events, and the
> Autonomy Need briefly became "you executed at least one card" (replaced again, see (7)). **(6) Legs and Head swap
> their flavour, not their rules** (§3.1, §5): **Legs is now instinct** (Pressure Response -
> strength, tendency, Hero) and **Head is education** (your Zone row, your Skill). Every rule
> that was on one part is unchanged; it now sits on the other. The Hero tile moves under Legs
> and Flex under Head on the person board. **Clarified:** quitting is
> checked once a week, at close-the-week step 3 (§5, §13); the weekly turn is now a printable
> checklist (§6.1) and lives on every person board. Open items from the playtest are in the log.

> **v0.30 - Reflect gated; Align/Coordinate card-text fixes.** Reflect now needs **Trust 3 or more**
> to give its +1 Adaptability (previously unconditional) - a genuine after-action review needs
> enough psychological safety in the room to say what didn't work; earlier than that, it's just
> a meeting. Its Shared Practice bonus trigger changed from "a bank or an Event resolved since
> the last Reflect" to "a bank or the team adapted to 2 Events this week" - ties the bonus to
> *this* week's evidence instead of an open-ended lookback. Also fixed two stale printed cards
> that predated v0.21: Align's card still described the removed Unclear-clearing mechanic
> (now plain unconditional +1 Adaptability, matching the rulebook); Coordinate's card had a typo
> ("TRACKS RISE" → "TRUST RISE").

> **v0.29 - Combos, a fifth reveal at week 5.** "Weeks 5-7 are nothing new" is no longer quite
> true: week 5 now opens **Combos** (§18.1) - two named triggers (an Activity pair, or an
> Activity paired with Hero/Adapt/Need) landing in the same week pay a small, flat, always-the-
> same bonus. Maximum one Combo per team per week. Seven combos to start (Work+Plan was later
> dropped when banking and Work stopped paying Capital): Work+Plan,
> Teach+Learn, Demo+Celebrate, Coordinate+Workshop, Hero+Celebrate, Adapt-cancel+Workshop, and
> Need-met+Celebrate. Deliberately excludes a Habit-flip combo - Vindication (§5) already pays
> that trigger once, and a Combo on top would double-pay it.

> **v0.28 - Meet retired, replaced by Workshop; FALSE START no longer resets the day.** Meet's
> two-mode split (Working Meeting: +1 Trust, +1 Adaptability; Record Meeting: a no-op that only
> satisfied Event demands) is gone. The Activity is now **Workshop**: +1 Adaptability,
> unconditionally, nothing else - Meet's Trust bump goes with it, so **Coordinate and Take One
> For The Team (§7) are now the only two ways to raise Trust.** THE AUDIT and NEW REPORTING
> REQUIREMENT now name Workshop directly instead of demanding a Record Meeting. FALSE START
> (Event deck) is simplified: the first Work card this week still produces nothing, but the day
> no longer resets - it's just a wasted card, not a wasted day.

> **v0.27 - Capability and Adaptability can now fall.** Audit found Trust (`split`, `audit`,
> `CONFLICT`) and Shared Practice (`reorg`) each had at least one Event that moved their Ledger
> coin down, but Capability and Adaptability had none - two of four tracks only ever rose. Added
> two new Event cards (21\u219223 total): **SHAKY GROUND** (Environment, −1 Capability) and
> **ALWAYS REACTING** (Customer, −1 Adaptability). Both name the track directly in the effect
> line, distinct from the Torso reaction's personal Motivation loss underneath - per §18, this
> is the coin moving down, permanent until re-earned, never a one-week effect. Each card's HABIT
> is deliberately the one that track itself unlocks (Who Knows What / Team Reflexivity).

> **v0.26 - Item's axis renamed TOOL → SKILL.** Cosmetic, no rule change: every printed and
> written reference to the Item/Zone-column axis ("TOOL") now reads "SKILL" - the Zone board's
> column header, the Item habitus cards, the person board's caption, and this rulebook's own
> build-order and Zone (§8) text. Unrelated uses of the word "tool" (Vygotsky's "mediation by
> tools", the Internal Tools product parody, TOOLING OUTAGE) are untouched - they aren't this
> axis.

> **v0.25 - Take One For The Team.** A player asked for a Base habitus card that traded
> Motivation for Trust - refused as a habitus card (§5.2 confines Base to the character's own
> Motivation, never a shared track; see [../docs/habitus-model.md](../docs/habitus-model.md)'s
> "never two currencies" rule), but the underlying want was real: a way to nudge Trust in a week
> the team couldn't spare a Coordinate or Meet. Added as a new **standing action** (§7, alongside
> Overtime, not a card): any character may pay 1 Motivation for the week's +1 Trust, if Trust
> hasn't already risen that week. Shares Trust's existing "rises 1 a week, max" ceiling - it's an
> alternate route to that same point, spending Motivation instead of a card slot, never a stack.

> **v0.24 - Strict renamed to By The Book; habitus card wording cleanup.** The Strict card's
> two mechanic lines didn't hang together on the printed card ("the other" had no visible
> antecedent once "IGNORE 1 EVENT LOSS/WEEK" was trimmed to fit) and its flavour text read as
> generic. Renamed to **By The Book** (same rule, unchanged) and rewrote its card copy from
> scratch; Competitive's "-1 EXTRA" line now spells out what the extra is (Motivation), and
> every habitus part-card abbreviation (`MOTIV.`, `CAPAB.`, `SH.PRAC`, `ADAPT.`) was reverted to
> the full word, wrapped onto an extra line where it didn't fit - card-copy only, no rule change.

> **v0.23 - Performance Review cleanup.** v0.22 said Performance Review and Authorized Voice's
> Collective Bargaining use were extracted to `game/extensions/performance-review/`, but left
> the old dual-use wording sitting in §5.1's Losing Capital list and in the Habit discount
> table - both still described Authorized Voice shielding a Performance Review, contradicting
> "Authorized Voice now only cancels an Event." Removed; the extension's own README already
> carries the full restored mechanic.

> **v0.22 - Balance pass on the Event/Adapt escape valves.** Performance Review and
> Authorized Voice's Collective Bargaining use are extracted to `game/extensions/performance-review/`
> - Authorized Voice now only cancels an Event. A Habit always costs 1 less to cancel an Event,
> never fully removes it (minimum 1, was minimum 0). Every Event card's ADAPT cost below 3 is
> raised by 1 (four ADAPT-1 cards -> ADAPT-2, nine ADAPT-2 cards -> ADAPT-3). Motivation cost
> widened from 4 to 8 Event cards (added EQUIPMENT OUTAGE, THE TEAM SPLITS, EVERYTHING AT ONCE,
> THE AUDIT), to keep Motivation pressure real even as more Events get cancelled.
>
> **v0.21 - Feature Quality & Unclear extracted to an extension pack.** First playtest finding:
> too complicated. The Project feature system's hidden Quality (Low/Medium/High) attribute and
> the Unclear flag are cut from the base game - see `game/extensions/feature-quality-uncertainty/`.
> Align simplifies to unconditional +1 Adaptability; Demo keeps its Capital-gate and
> standing-concentration mechanic (§5.1) but is now an unconditional success (no hidden Quality
> roll); SURPRISE AUDIT and UNCLEAR REQUIREMENT move to the extension's Event deck. The Quality
> Torso's Need condition is simplified; its Strength/Tendency habitus pair and Vindication
> trigger have **no base-game replacement yet** - flagged as an open design gap in the
> extension's README.
>
> **v0.20 - Replacement replaces NEW TEAM MEMBER, and Brooks's Law gets a mechanic back.**
> Onboarding (§12) no longer waits on a random Event draw - it now triggers automatically and
> expensively whenever a character quits or is fired (§13): the seat sits empty for the rest
> of that week, then the replacement pays the usual 2-day onboarding cost with no shortcut.
> This also closes playability-assessment.md's M7 (Onboarding could go a whole game unseen).
> The freed Event card slot (was NEW TEAM MEMBER) now carries **REINFORCEMENTS ARRIVE**,
> giving Brooks's Law its first mechanic since the absorption cap was removed in v0.19 - see
> [Designer's Notes](../docs/04-designers-notes.md).

> **v0.19 - Both Work caps removed.** The per-feature "2 Work days a week" cap (§10) and the
> weekly output ceiling (§7) are both gone. If the team wants to pour every day into Work, they
> can - nothing is wasted just for landing on an already-busy feature, and stacked bonuses on
> one card are no longer capped. **The consequence moves from a rule to an opportunity cost:**
> every day on Work is a day not spent building Trust, Capability, Adaptability or Motivation,
> and a team with no Shared Practice already makes its 2nd+ Work card *worse*, not blocked
> (§4) - diminishing returns instead of a hard wall. This removes the last mechanical grounding
> **Brooks's Law** had in the game - see [Designer's Notes](../docs/04-designers-notes.md) for
> the honest accounting. The 55%-of-budget derivation in §3.2 is now flagged stale rather than
> silently wrong; nobody has re-derived it against an uncapped week yet.

> **v0.18 - Five-level documentation structure.** This document is now **Level 2 - the
> Rulebook** in a five-level reading order (Level 0 Overview, Level 1 Learn to Play, Level 2
> this document, Level 3 Rules Reference, Level 4 Designer's Notes) - see
> [../README.md](../README.md#reading-order). No rule changed. The Appendix moved out to its
> own Level 4 document, [Designer's Notes](../docs/04-designers-notes.md), and the full
> gameplay content here is now also indexed in [Rules Reference](../docs/03-rules-reference.md)
> for lookup. This document keeps its job: teach the game in playable order, start to finish.

> **v0.17 - Fixed a real contradiction in v0.16.** Saying Learn and Teach both get "up, down,
> left or right" directly contradicted Learn's own "in your own row" restriction - Learn can
> never actually move up/down, since that would leave the row. Split it correctly: **Learn is
> left/right only** (confined to your own row), **Teach is all four directions** (it can cross
> into any row, handing you a square you couldn't have reached alone). Board 4's LEARN/TEACH
> text and shared footnote rewritten to state this per-Activity instead of as one blanket rule.

> **v0.16 - Zone adjacency made explicitly the Zone of Proximal Development.** §8's "must touch one you already cover" was
> ambiguous about diagonals. Learn and Teach now require **orthogonal** adjacency only
> (up/down/left/right) - Vygotsky's zone of proximal development made physical: one step from
> what you can already do, never a diagonal leap. Board 4's "HOW YOU COVER" footnote updated
> to match. Also fixed board 3b's Capital highlight, which was sitting over the wrong word.

> **v0.15 - New Management Event: THE BARNUM EFFECT.** +1 Motivation to everyone, but no
> Trust/Capability/Shared Practice - a vague "personality profile" that feels personally true
> without the team having actually learned anything real about itself. §11's Management
> backlog is now 9 deep.

> **v0.14 - Complexity needed a real job back in Plan.** v0.13's flat +1-for-everyone fix
> stopped the exploit but made Medium and High identical under Plan - Complexity stopped
> mattering there at all. Restored a genuine High edge **without** reopening the one-card
> payoff: the per-card bonus stays flat at +1 (never big enough to outrun a feature's Work
> Cost alone), but **on a High-complexity feature the bonus now also applies the following
> week**. That rewards Complexity on the same axis it already costs on - High already takes a
> bigger rework hit from Events (§10) - so a hard feature that was Planned keeps paying off for
> as long as it's likely to still be open, instead of in one lump sum. Board 1's D/F callouts
> updated to "2 weeks." Still needs a playtest: does the 2-week window actually get used, or do
> most High features get finished or reworked before week 2 makes it matter?

> **v0.13 - Plan's High bonus was letting a feature finish too cheap.** D (Work Cost 3, High)
> could be fully banked in **2 days** (1 Plan + 1 Work, at +2 extra) against a 7-week/35-day
> project - way out of proportion. §7's Plan effect is now a flat **+1 extra per Work card**
> on Medium *and* High (still nothing on Low), matching the "roughly doubles" prose that the
> old +2-extra table entry already contradicted. Board 1's D/F callouts updated to match.
> Needs a playtest to confirm Plan is still worth taking on High features at the flat rate.

> **v0.12 - Two more Management Events.** **MANDATORY FUN (OFFSITE)** removes a card but
> raises Motivation anyway - the corporate ritual is bullshit *and* the free catering is
> nice, both at once. **PERFORMANCE REVIEW SEASON** neuters a Reflect into paperwork, no
> Adaptability or Shared Practice - bureaucracy standing in for genuine reflection. §11's
> Management backlog is now 8 deep, still short of the ~30-card target.

> **v0.11 - Software project reskinned to The Excel Workflow.** No mechanical change - Work
> Costs, Complexity and gates in §20 are untouched. Replaces Internal Tools (auth/CLI/SSO
> jokes about a team building for itself) with a client engagement joke instead: a customer who
> hands over a spreadsheet and can't explain it. B is reverse-engineering the macros, C is
> guessing the data model nobody wrote down, D automates "the button that fixes it," F
> reconciles three conflicting "final" sheets.

> **v0.10 - Corporate jargon purged outside the Event deck.** The game speaks plainly
> everywhere except Management-category Events, which are the one place the world is allowed
> to talk *at* the team like that (\u00a711 now says so explicitly). §7/§9's **Alignment
> Meeting** and **Status Meeting** Activity options are renamed **Working Meeting** and
> **Record Meeting** - same effects, same satire (a team can choose the ritual over the real
> thing), just without borrowing the Event deck's own vocabulary. Two new Management Events
> added for the deck, played straight-up corporate on purpose: **CORPORATE BUZZWORD BINGO**
> and **A NEW AI INITIATIVE**.

> **v0.9 - Sheltered, simplified.** Tying Sheltered to Celebrate timing needed a whole
> explainer paragraph just to say what it did - a bad sign for a five-word card. **Now it's
> two always-on lines, no conditions:** the weekly grind (§5) never touches your Motivation,
> and you never hold more than **3 Motivation** - the normal cap of 5 doesn't apply to you.
> Same trade as before (immune to the low, capped below the high), stated flat instead of
> riding on when Celebrate gets played. Log the first table's read on it in
> [../playtests/README.md](../playtests/README.md).

> **v0.8 - Project cards reskinned to three sectors.** No mechanical change - Work Costs,
> Complexity and gates in §20 are untouched. Healthcare (Patient Portal) and Finance (Loan
> Platform) are played straight; **Software (Internal Tools) is deliberately tongue-in-cheek** -
> the field study's wink at its own kind of team (auth rewritten a fourth time, SSO fronting the
> SSO, a CLI destined for a Rust rewrite). Replaces the old Customer Portal / Warehouse System /
> Migration flavour.

> **v0.7 - Unstable retired, Sheltered takes the slot.** Unstable's "gains and losses both hit
> harder" was a wash dressed up as a mechanic - it didn't give a team anything to actually
> decide, so it's gone. **Sheltered** replaces it: skip the weekly Motivation grind outright on
> any week the team plays Celebrate, but your own Celebrate is capped at +2 and never pays the
> +3 banked bonus. Same shape as every other Base option - a strength and a tendency, both on
> your own Motivation (§5.2) - but built around Celebrate and the weekly grind instead of
> Learn/Teach, so it doesn't overlap with Bookish or Hands-On. Log the first table's read on it
> in [../playtests/README.md](../playtests/README.md).

> **v0.6 - Base moved off Work entirely.** Two rounds of patching (v0.4's tendency, v0.5's
> Weekly Focus) were both attempts to make a Work-based Base bonus mean something, and both
> needed another rule bolted on just to make the tendency bite. **Base doesn't touch Work any
> more.** It governs a character's own **Motivation** (§5.2) instead - gains and losses on
> Learn, Teach, Overtime and Hero, nothing shared, nothing feature-shaped, nothing that a team
> can route around by working in parallel. Because patching Base's Work coupling was **Weekly
> Focus's only reason to exist, v0.5 is reverted**: Work can once again land on any feature,
> capped at 2 Work days per feature per week (§10), and phase 1 of the weekly turn no longer names
> a Focus (§6.1). This is a design correction made before any full-rulebook playtest; log the
> first table's read on Base in [../playtests/README.md](../playtests/README.md).

> **v0.5 - the team works on a feature, not on all of them.** v0.4 gave Base a tendency to
> pair with its strength, but that alone didn't fix anything: with every feature open to Work
> at once (§10's old "2 Work days per feature" cap, spread across up to three features a week), a team
> could always park its badly-fitted character on whichever feature they weren't penalised on,
> in parallel with everyone else. The tendency never actually fired. **Fixed at the root:** the
> team now names one **Focus** feature when it lays the week (§6.1), and Work cards can only
> ever target that one feature (§10). There is no "parallel" left to hide in - if the team
> needs Work done this week, it happens on the Focus, whoever that suits or doesn't. This is a
> design correction made before any full-rulebook playtest; it very likely changes how tight
> the 18-Work / 35-day budget (§3.2) actually is, and that needs re-deriving against real play,
> not assumed - log it in [../playtests/README.md](../playtests/README.md).

> **v0.4 - Base pays for itself.** Bookish, Hands-On and Competitive (§5.2, and the printed
> [habitus part-cards](../components/cards-habitus-parts-01-15-44x36mm-A4-landscape.svg)) were flat
> "+1 Work on two features" bonuses with no cost - a naked exception to the game's own design
> rule (never a flat bonus; see [habitus-model.md](../docs/habitus-model.md)) and, in practice,
> pointless: with no restriction on who works which feature, the team would simply always route
> that character's Work to their bonus features, so the +1 was guaranteed rather than a choice.
> Every Base option now pairs its strength with a tendency, the same pattern already used for
> Legs - see the updated table below and the part-cards. This is a design correction made
> before any full-rulebook playtest, not a playtest-verified fix; log the first table's read on
> it in [../playtests/README.md](../playtests/README.md).

> **v0.3 - the week is five team-days.** The turn is the week, and the week is **five Activity
> cards for the whole team** - not five per player. Three players or six, the week is still
> five days, so the game doesn't change shape with the player count (§6.0). The five slots are
> a **set, not a sequence**: the week happens at once and resolution order never matters, which
> is why Adapt buys you *different cards*, not a reshuffle (§6.1).
>
> **All five blocking defects from the
> [playability assessment](../docs/playability-assessment.md) are closed:** the currency is
> settled (§6.0), every Activity has an exact number (§7), Capital converts in and its gate is
> relative to the team average (§5.1), and the work economy is bounded and derived - output
> capped at *Work cards + 2, +1 per Habit* (§7), features absorb 2 Work days a week (§10), Work
> totals **18** against a **35-day** budget (§3.2).
>
> The design models to the skill curve in [concept.md](../docs/concept.md): **~5% random,
> ~50% competent, ~95% perfect.** **Every number here is derived, not observed.** Play
> [rulebook-lite.md](./rulebook-lite.md) first and don't tune anything until a table has
> played it.

## 1. Overview
The game opens with every player physically building their character's habitus, out of five
parts - Base, Legs, Torso, Head, Item - before a single project rule gets explained (§3.1;
see [../docs/habitus-model.md](../docs/habitus-model.md)). Only then do you become a team
delivering a project with a fixed feature set, inside **7 weeks / 35 working days**. Every
day the team decides freely how to spend its time - no weekday spot has a fixed ritual or
effect (see §7 Activities). The goal is simple to say and hard to do well: **build the
project's features** (§3.2) before Day 35, without wrecking the team along the way. Your
choices change both the project's progress and the team's own state, shaped throughout by
the habitus you built at the start.

## 2. Components (v0.1 prototype)
- Character boards/cards (Name, Habitus, Skills, Knowledge, Motivation, Role, Capital/influence - see §5.1)
- Habitus cards/tiles (used at character creation)
- Feature Tower (completed features only - a feature is placed here once its Work counter
  reaches its Work Cost; see §10)
- Feature Work counters (a small track or token pile per feature, off the tower, tracking
  accumulated Work toward its Work Cost)
- Week board (5 weekday slots, Monday - Friday - where the week's five Activity cards are laid
  before Events are drawn, see §6.1)
- Week counter (1-7 - one turn per week)
- Event Deck (26 cards; 2 drawn per week from week 3)
- Motivation tokens (per character)
- Knowledge/Skill markers (individual and shared)
- Ledger tracks: Trust, Capability, Shared Practice (scale 0-5), plus the Standing row (§5.1), all on THE TEAM
- Adaptability pool (a shared pile of adapt tokens on the ADAPT panel of SHIT HAPPENS, board 2 - cap 6, §4)

## 3. Setup

### 3.0 The staged first game
A full board is a wall. So the game opens with most of it **covered**, and uncovers itself one
idea at a time. Nobody is taught a subsystem before the week they need it.

| From | What opens | Cards in play |
|---|---|---|
| **Week 1** | **The week.** The week strip and the six features, and nothing else: no Motivation to count, no Need, no Events. Your figure and your Knowledge are on the board, and two parts of it already count: **your education and your skill** (where you start on the Zone, and what you can do). | Work · Engagement · Learn · Celebrate |
| **Week 2** | **The team, and the people.** The whole Ledger at once - Trust, Capability, Shared Practice, Standing and the Habits - with each character's Capital. **Motivation opens with it:** the grind, and with it **your upbringing and your instinct** (upbringing shapes your Motivation, instinct is your Pressure Response, read at step 7). | + Teach · Plan |
| **Week 3** | **Reality.** Shit Happens and Adapt, together: the Event deck, the shared Adaptability pool (it holds **2 tokens** from the first day it exists), the **Hero** panel (§5.1) and the Workshop. **Your values start to count** (how Events land on you) and so does **your Need** (the tile already on your board, read when the week closes). Demo and Reflect open with it and add adapt tokens. **Combos** (§18.1) open: two named triggers landing in the same week pay a small bonus on top of what they did alone. | + Workshop · Demo · Reflect |
| **Week 4** | **THE DEVELOPMENT (board 4b).** HOW YOU COVER / THE LEDGER READS THIS lift - the five skills were already on your sheet, this is just where Learn and Teach start to pay off - and the Flex and Overtime part of the Specimen card. | + nothing new |
| **Week 5** | **Nothing opens.** The table plays everything it has met. | + nothing new |

Weeks 5-8 are the whole game with nothing new opening, and by then the table has met
every rule *at the moment it mattered* rather than in a twenty-minute briefing.

**One idea per week, and each one is a sentence.** Week 1: a week is five days and you choose
them. Week 2: it was never only the project - it is also the team, who it listens to, and where each of you comes from.
Week 3: your plan was made in ignorance, and reality lands on it, and so does what each of you needs from the team to cope. Week 4:
and on how far each of you can reach, as the Zone starts paying off. From week 3: the things you
already do pay twice when you do them together.

**Name the new points when you flip the panel.** The playtest showed that points for building
the team mean nothing in week 1 - only feature progress is scoreable until The Team is
uncovered. So when week 2 starts, say out loud that there are now three more kinds (Trust,
Capability, Shared Practice) and a standing, and where each one is written on the board. When week 3
starts, say that there is now a pool of Adaptability tokens, and where it is written.

**Do not teach Teach or Reflect in week 1.** Neither does anything yet (Teach needs Trust,
Reflect needs Trust 3). Week 1 offers Work, Engagement, Learn and Celebrate. The 2026-09-25
table opened with Learn, Celebrate and Work instead, found Learn confusing, and spent the
first two weeks reading rather than deciding (v0.38 puts Learn and Celebrate back in week 1: watch for the same thing).

**Week 1 is deliberately almost trivial:** lay five cards, resolve them, close the
week. That's the entire lesson. A first-timer makes a real decision inside five minutes of
sitting down, which is the only onboarding that reliably works. **There is no step 7 in week 1:**
nothing counts Motivation yet.

#### Weeks 2, 3 and 4 are reveals, and they're staged as reveals
For a week the table has played cards and watched only the features move. Make the
consequence *shown* rather than announced. Keep every card played so far face-up in a pile, and
when you uncover each panel, run its catch-up:

> **Week 2 - the team and its standing.** Move Trust up **1 if the team played an Engagement in week 1**
> the team has played. Capital is not handed out here: **everyone's Capital starts at 0 and is
> earned only through play** (§5.1). Then nobody is Standing yet (the Standing coin sits on 0, all tied), and
> whoever first holds the most Capital becomes Standing (§5.1). The three tracks start where they always were, at
> **1**. Motivation starts counting: every character is on **3** and the grind takes 1 at the close of this week.
>
> **Week 3 - reality.** The pool starts with 2 tokens, Events are drawn for the first time, the Hero opens, and
> **your Need is read for the first time** (§5).
> Nothing to catch up on: tokens earned before this week were never counted.
>
> **Week 4 - how far you reach.** No catch-up to run - the Zone lift and the Flex/Overtime
> panel simply turn over.

Two small adjustments and one comparison, no hidden bookkeeping - and between them the
difference between being told these things matter and *seeing* that they were counting the
whole time.

Nothing has been lost by starting small. Everything sat at its starting value whether it was
visible or not. Week 2 doesn't *start* Trust; it starts you paying attention to it.

> **Playing with people who know the game?** Uncover everything at setup and deal the habitus
> as a draft (§3.1). The staged version costs about two weeks of depth; the full version costs
> about twenty minutes of teaching. Pick whichever the table can afford.

### 3.1 Build your habitus - this is how the game starts
Each player is **dealt five parts at random**, one from each row of
[the habitus deck](../components/cards-habitus-parts-01-15-44x36mm-A4-landscape.svg) (sheet 1 of 2;
Legs and Item are on [sheet 2](../components/cards-habitus-parts-16-25-44x36mm-A4-landscape.svg)) - Base, Legs,
Torso, Head, Item - and physically assembles them into their figure, bottom to top, before a
single project rule is explained.

**You are dealt your habitus, not asked to choose it.** That is the point, and it's the more
honest reading of the theory: nobody selects their upbringing, their schooling, or what they do
by instinct when the pressure comes on. You are handed a person and you play them. It also
removes five decisions per player from a table that doesn't yet know what any of the words
mean - the single biggest setup cost in the game.

You still do the building. That matters and it stays: assembling something that becomes visibly
*yours* is what gets a newcomer's hands on the game before their head is ready, and it takes
about ninety seconds.

1. **Base** - upbringing. Nothing attaches to it; it's the foundation.
2. **Legs** - instinct (your Pressure Response), attached to the Base.
3. **Torso** - values, attached to the Legs. (Arms are sculpted in, not swappable.)
4. **Head** - education & inclination, attached to the Torso.
5. **Item** - the skill you hold, into the Torso's hand.

Slot the five part-cards into your player board as you go. Nothing is written down. Then take
the matching [NEED and HERO tiles](../components/cards-need-hero-44x36mm-A4-landscape.svg) -
the one that names your Torso value, and the one that names your Legs - and slot those too.
(Your **Need** is your **Torso**, read a second way - it is *asked about* from the close of
week 1 (§3.0). Week 1 is about who you are and what you know, and the one thing you
*need* from the team; the tile that answers it has been on your board
the whole time.)

The build order - upbringing → education → values → instinct → skill - is on purpose: it mirrors
how a habitus actually forms, oldest layer first.

> **Variant, for players who know the game:** deal each player seven parts and let them keep
> five, one per row. You get the drafting decision back without the paralysis, because by then
> the words mean something.


### 3.2 Create the project
**Pick a Project card** (§20) - or deal one at random. Every project has the same six
feature slots, the same Work Costs, the same Complexity and the same dependencies; only the
names change. Nothing about the choice affects balance, so pick whichever one the table finds
funniest or most familiar.

What it *does* affect is whether the team can hold the project in its head. "We can't ship
self-service billing until the account API is done" is a sentence people reason with. "F
depends on C" is a lookup.

v0.1 prototype: 6 features, each with a Work Cost, a Complexity, and - for two of them - a
Dependency, meaning a feature that must be placed on the Tower first (§10).

   | Feature | Work Cost | Complexity | Depends on |
   |---|---|---|---|
   | A | 3 | Low | - |
   | B | 5 | Medium | - |
   | C | 5 | Medium | - |
   | D | 4 | High | B |
   | E | 3 | Low | - |
   | F | 2 | High | C |

   Total required work: **22**, against a budget of **35 days** (§6.0). Not every day produces
   direct work - that gap is the central strategic tension. **v0.37: the total went from 18 to 24** (simulator, 2026-10-22):
   at 18, balanced and invested play banked the last feature around week 6 and had two idle weeks; at 24 they finish in
   week 7 and optimal play in week 8. **v0.38 (2026-10-26): A3 and F2, so 22 Work.** Simulated at 22: failures fell from 4.7% to 2.8% (balanced) and from 9.8% to 5.5% (invested) and the last feature still lands in week 7; the upper score line (135 + 5 per character) kept.

   These numbers were derived for the old 18-Work table (balance check, 2026-10-07), when Shit Happens opened in week 2 and the team drew
   **12 Events**. **From v0.37 it opens in week 3 (§3.0): Events are drawn in weeks 3-8, the deadline week included, so twelve, and the Event
   figures below are not re-derived.** Uncancelled, those 12 cost about 9 days of removed or wasted
   cards and about 3 Work of rework. At a neutral Ledger (all three tracks at 2) a Work card makes **1** Work, so 18
   base Work plus ~3 rework needs about **21 Work days**, against 35 minus ~9 Event days minus
   4-5 Celebrate days = about 21-22. A team that invests nothing has roughly one day to spare;
   an invested one (Capability 4 and Shared Practice 4, three Work cards a week) makes ~2.7 per
   card and needs only 8-12. Investing is how the project gets finished while the team is kept
   alive, which is the point. **Not re-derived for a Ledger that starts at 1** (§3.3): until
   Capability reaches 2 the first Work card each week does nothing, which costs about one Work
   card a week.

   Only **6 of the 22 Work (27%)** sits behind a dependency gate. Gated features unlock once
   their prerequisite (B or C) is banked (§3.2), so front-loading the Work is what keeps the
   endgame winnable - see B5 in the
   [playability assessment](../docs/playability-assessment.md).

### 3.3 Starting values
1. Set every character's starting **Motivation to 3** (scale 0-5). It starts counting in week 2 (§3.0).
2. Set the three **Ledger** tracks (Trust, Capability, Shared Practice) to **1** (scale 0-5):
   the low band, where Teach and the first Work card of the week do nothing until the team
   earns its way out (§4). Plan also does nothing at 1 or less. In week 3, when the pool opens, put **2 tokens** in it.

## 4. Team State
Three **tracks**, each 0-5, and one shared **pool**, describing the team rather than any one
person.

| | Low | High |
|---|---|---|
| **Trust** (track) | People hesitate to challenge each other; sharing knowledge is harder; mistakes get hidden. | People challenge ideas; problems surface earlier; learning is faster. |
| **Capability** (track) | The team can't get much done together, no matter how skilled each person is. | Work is more efficient - this grows through learning, cross-training, experience, shared knowledge. |
| **Shared Practice** (track) | No common language, routines, or patterns. | Familiar work goes faster - shared language, routines, procedures, mental models. |
| **Adaptability** (pool) | The team cannot respond to Events; it takes whatever lands. | The team can cancel the worst Event in the deck. |

**These interact - don't just try to max them all:**
- High Trust + high Capability → team members can genuinely help each other.
- High Capability + high Shared Practice → very efficient, but only at *familiar* work.
- High Shared Practice + low Adaptability → **risk of becoming rigid.**
- Low Trust + strong individual experts → **knowledge gets stuck in individuals.**
- High Adaptability + low Shared Practice → can handle change, but may be inefficient.

**Every track has a live, always-on effect at the low end, and all but Trust have one at the high end.** These apply in ordinary play, not just when an
Event happens (the Adaptability pool has none - it only does something when you spend it):

| Track | At 4-5 | At 0-1 |
|---|---|---|
| **Trust** | Nothing extra on its own: reaching 4 turns over the **Psychological Safety** Habit (§18), which is the reward. | **Teach does nothing.** A square will not be handed on in a team that doesn't trust each other. |
| **Capability** | Work produces **+1**. | **The first Work card each week does nothing.** |
| **Shared Practice** | The **second and every later Work card** in a week produces **+1 extra**. The team has a routine for the thing it does most. | **At 1 or less, Plan does nothing.** No common routines, so planning together doesn't take - which keeps Plan dead in week 1, when every track starts at 1. |

Capability's bonus stacks with everything else on a Work card - there's no ceiling any more
(§7). A well-invested team is genuinely meant to run a different economy, not a marginally
faster one.

**At the high end, Shared Practice counts Work cards, and only Work cards.** Lay three Work
cards in a week and the *first* is always plain: the 2nd and 3rd are the ones the track
touches, at 4-5 **+1 each**. At 0-1 it does something else: it switches **Plan** off.
Everything in between does nothing.

Only Work, for an honest reason: the other tracks move **at most one step per week** (§18), so
a second Engagement or a second Reflect in the same week already achieves nothing. A general
"any repeated Activity" rule would have read as broad while only ever firing on Work. This
says what it does.

**This is West's team reflexivity, not accidentally.** There is only one Reflect card, so a team can
reflect at most once a week: reflexivity isn't about how many times a team looks at itself - it's
whether it paused and adjusted at all. One genuine Reflect a week is the whole mechanism;
playing it twice is volume, not insight.

There is no weekly output cap any more (§7), so a routine simply makes the team faster. The low
end switches off **one thing per track** - Teach, the first Work card, Plan - a **prohibition
of one Activity, not of the game**: the team can still play everything else and climb out.

**The Ledger starts in the low band.** All three tracks start at **1** (§3.3), so Teach, the
first Work card of the week and Plan all do nothing until the team earns its way out: Trust by
Engagement, Shared Practice by Reflect and by stacking a Zone square, Capability by filling a
Zone line. Events can push a track further down, to **0** (THE TEAM SPLITS and THE AUDIT:
Trust; REORGANISED: Shared Practice; SHAKY GROUND: Capability). A track never goes below 0. At
0 the effect is the same as at 1, but the track is two climbs from leaving the low band
instead of one, and it is one Team Score lower (§16).

**Adaptability is a shared currency, not a track.** It is a pile of **adapt tokens** -
one pile for the whole team, kept on the ADAPT panel of SHIT HAPPENS, **cap 6**, opening in week 3 with **3**. Nobody owns it and nothing
refreshes it: what you earn stays in the pile until the team spends it, and what the team
spends is gone. Phase 3 of the week (§6.1) is where it is spent. Nothing is spent by default,
so a team that never needs to react simply keeps what it has - and what it has left at the end
of the game still counts (§16).

What the pile does at a glance: **0-1 tokens** - you play the week you laid, whatever lands on
it. **4 or more tokens** - you can cancel most Events, even the worst in the deck.

**Why it starts at 2 (checked by simulation).** The pool and the Hero open in the same week as the first Events, so the
first Event week is answered with what the pool opens with: tokens earned earlier were never counted, and a Workshop
cannot be laid before week 3. Four Events fall in weeks 3-4, about 7 tokens to cancel them all. 2 buys roughly one of
them: a real choice in week 3 (cancel, or keep the tokens), without covering the lot.
A higher start would let a team ignore Workshop until late. At 2 the pool is a
cushion, not a plan. **The simulator agrees (Motivation 3): a pool of 2 gives fewer quits than 1, and a pool of 4 makes the Events nearly free.**

#### How the pool fills
Two Activities add to it. Unlike the Ledger tracks there is no one-step-a-week limit - it's a
currency - but tokens only arrive **when the week closes**
(§6.1), so the pile phase 3 sees is last week's. The pool never goes above 6.

| Play | Adds |
|---|---|
| **Reflect** | 1 token, if Trust is 3 or more (it also fills a Team Reflexivity well when last week gave evidence, §18) |
| **Workshop** | 3 tokens, **paid for in Motivation**: every character pays 1 (§7). One card, so at most one a week |

**You cannot buy it when you need it.** Whatever you add this week cannot help against this
week's Events - those are drawn and answered before the week closes - so a team that wants to
be able to react has to start paying in week 3, not week 6.

That's the trap the pool exists to set: spending a day on Reflect costs you Work now, against
a week that hasn't gone wrong yet. And because it is a currency and not a track, there is a
second decision after the first - when the pile is finally there, *spend it* on a bad week, or
*keep it* for the next week and the end score?

This is where §4's warning stops being prose: **Shared Practice pays you for repeating
yourself, and Adaptability pays you for not having to.** A team that pushes Shared Practice to
5 and leaves Adaptability at 1 is genuinely excellent at the work it already knows and
genuinely cannot change course - and it will have earned both.

These stack with any Habitus/Capital bonus (§5.1) on the same
action.

The best teams keep a healthy balance across all of them - not "max everything."

## 5. Motivation
Each character has their own pool of **Motivation tokens** (starts at 3, cap 5) instead of
just a number on a track. The physical count matters, because tokens move in three different
ways:
- **Gain** - Celebrate (§7), or a good Event/team condition, adds a token.
- **Lose** - an Event or team condition removes a token. Not the character's choice.
- **Spend** - the character's own choice: pay a token for a specific optional benefit (e.g.
  Overtime, §7 - which also puts you in debt a day). Spending should be worth it *sometimes* - that's the point.

That third mode is what makes Motivation the game's **second currency** (§6.0), not a health
bar. Days are shared, fixed and expire at the end of the week; Motivation is personal, bankable up to
5, and the only thing that buys a team more output than its calendar allows. Every Motivation
spend is therefore the Hero-Team path (§14) being offered to one player, one token at a time.

| Tokens | Effect |
|---|---|
| 4-5 | Highly engaged - no penalty. |
| 2-3 | Normal. |
| 1 | Reduced effectiveness. |
| **0** | **The character quits** - see §13. Not "at risk": zero tokens *is* the quit trigger. Quitting is checked **once a week, at step 7 of the week (Motivation)** (§6.1), after the net Motivation number is applied - that is the only meaning of "at the end of the week" for a quit. |

**The weekly grind.** When a week closes from week 2 on (§6.1), **every character loses 1 Motivation**. "The
grind" and "-1 a week" are one and the same thing: it is the -1 printed on
every person board. Six
weeks of grind (week 2 to week 7). The only thing that pushes back is **Celebrate** (§7) - a day spent
marking what the team got done. Starting at 3, a team that never celebrates, and never has a Need met, loses its
first character when week 4 closes.

> **Resolve the week's Motivation as one number.** Total each character's change - **−1** for
> the grind, **±1 per matching Event category this week, per their values** (§5, "Motivation
> depends on habitus" - check who was hit and who was immune before you total anything),
> **+1** if their Need was met (**from week 3**, §5.1) - apply it, and *then*
> check for zero. Don't run the grind as a separate step first: a character on 1 Motivation
> whose Need was satisfied has had a week that balanced out, and shouldn't quit on a
> sequencing technicality.

That's the standing drain, and it's why a bigger team is harder to sustain: the grind hits
every character, but a Celebrate still costs the same single day however many people it lifts.

Exact thresholds and penalties: playtest and tune.

### Motivation depends on habitus
An Event doesn't cost everyone the same. Each **Torso** has one Event category that gets to it,
and one it doesn't feel at all:

| Torso | −1 Motivation whenever this lands | Immune to Motivation loss from | Vindicated by |
|---|---|---|---|
| **Autonomy** | Management | Environment | Shared Repertoire |
| **Hierarchy** | Environment | Management | Who Knows What |
| **Community** | People | Customer | Psychological Safety |
| **Quality** | Customer | People | none - only Work added meets it |

**Recognition is the fifth Torso and sits outside this table on purpose** - no Event category
touches it, and none is immune to it either. It's the one that's purely about being *seen*,
not about how the four categories land, so it has no Habit to be vindicated by: its Need is
only ever won, week by week (**+1 Motivation**, as on its tile), and its own distinctive
payoff is the +1 Motivation it hands the teammate who witnessed its Capital gain (§5.1).

**The −1 is not conditional on the card costing Motivation.** Six Events in the deck take
Motivation from everybody; the rest cost Work, or days, or Trust, or a track (§11). But an Autonomy
character loses a point of Motivation *every time a Management Event lands*, whatever else the
card does - because that category of thing wears them down personally. That is the whole claim:
the same week is more tiring for some people than others, and not because the week was worse.

The **immunity** column does something on every card that takes Motivation from everybody, and
the Event cards print it there: BUDGET CUT, A FLAT WEEK,
THE TEAM SPLITS, THE AUDIT and EVERYONE IS EQUAL each show the Torso
that loses one extra and the Torso that is immune. LEADS FROM BEHIND and THE WOLF (no Torso reaction at all) are the exceptions. On every other card the immunity line would be an
exemption from a penalty that was never coming, so **the Event cards only print the immunity
line where it does something.** If a card shows one Torso line, that category costs somebody a
point and nobody is protected from anything.

Every category has exactly one Torso that suffers and one that shrugs, so no build is simply
better - a bad week for one character is a quiet week for another, at the same table, off the
same card. (Recognition, the fifth, sits outside this entirely - see above.)

**Vindication.** The last column is habitus reacting to **Habits** (§18). Autonomy, Hierarchy and
Community are each protected, eventually, by exactly one of them - the one that discounts the category it suffers
from. **When the team acquires that Habit, that character gains +1 Capital.** The thing you
always said mattered has become how the team works, and your standing rises accordingly.
That's Bourdieu's whole argument about legitimacy in one token.

### Need gives bonus Motivation
Your **Need is your Torso** - the same card you were dealt at setup, read a second way.
From week 3, when the week closes (§6.1), check whether the week satisfied it. If so, you
**gain 1 Motivation** (cap 5) - which, conveniently, is exactly enough to cancel the weekly
grind.

**Quality is the one Need that can cost you.** Craft needs something to be made: in any week
where **no Work was added to any feature**, a Quality character loses **3 Motivation** (on top of the
grind) instead of gaining 1. That hurts, and it is meant to: the team has to put Work into a feature
every week, or it risks losing its Quality character. A Demo does not stand in for it. It was added after the first full playtest, where a table spent
weeks 1-3 on everything but Work and nobody paid for it. Like every Need it is read from
week 3, so a table that skips Work in week 3 already pays for it. A Work card does not count
if it produced 0 - aimed at a blocked feature, or cancelled to nothing by a −1 Capability or
Tooling Outage - because the point is Work *delivered*, not a card laid down.

Week 3 asks the question, the week Events are first drawn. Autonomy is met unless both Events land, and Quality by any Work that delivers; Hierarchy needs a Teach, Learn or Workshop, Community an Engagement or Reflect and
Recognition a banked feature, a Hero or a Demo. That's the point: Events and the Need arrive together, and the
thing that answers them was on your board from the start.

| Torso (= Need) | Satisfied when, during that week... |
|---|---|
| Autonomy | **At most 1 Event landed on the team** this week - the other was cancelled in Adapt, or none was drawn - **or the team has Shared Repertoire** (§18). |
| Hierarchy | **The team played a Teach, Learn or Workshop card**, **or the team has Who Knows What** (§18). |
| Community | The team spent an Engagement or a Reflect, **or the team has Psychological Safety and no Management or People Event landed on the team this week** (§18). |
| Quality | **Work was added to a feature** this week (a Work card that really moved a feature's counter): **+1**. **No Work added to a feature: lose 3 Motivation instead.** |
| Recognition | **A feature was banked** this week, **you spent your Hero**, or **the team held a Demo**. |

Checking this once per week rather than once per day keeps it to one pass over four
characters at a natural stopping point - and it makes the Need question the right one:
*did we, across a whole week, pay any attention to what this person needs?*

**Habits meet Needs.** Autonomy, Hierarchy and Community each have one Habit that vindicates them (the
"Vindicated by" column above). **While the team has that Habit, your Need counts as met every
week** - the thing you needed has become how the team works, so it no longer has to be won week
by week. **Community is the exception: Psychological Safety only covers a week in which no Management or People Event landed on the team** (the Habit makes those Events cheap to cancel, it does not make them harmless). Quality and Recognition have no Habit; those Needs are only ever won, never inherited.

> **Autonomy is the one the team can take away.** Nobody has to override you for you to lose
> it: any week both Events land, the plan the team laid on Monday did not survive contact with
> the week, and a character who needs to be left alone to get on with it goes without - unless
> the team cancelled one of them, or has made its way of working so routine (Shared Repertoire) that it runs itself. The
> tension is deliberate - Adaptability is what buys a calm week, Shared Repertoire is what buys
> a calm team.

### 5.1 Capital (within the field)
In Bourdieu's terms, habitus only "pays off" when the field treats it as legitimate. **Here,
the field is the team itself** - small and temporary, but it still has its own emerging sense
of who's earned the right to take charge, be listened to, or be trusted with a judgment call.

Each character tracks **Capital** (0-5, next to Motivation on the character card): how much
the rest of the team currently trusts this character's standing. It's not the same as:
- **Item/Skill** - what they can actually do.
- **Habitus** (Base/Legs/Torso/Head) - how they tend to act.
- **Trust** - how much the team trusts each other in general.

Capital is about whether *this character's* actions land, specifically.

**Starting value:** 0 (scale 0-5) for everyone at setup - nobody's proven anything yet. It can't go below 0.

#### Capital is converted, never self-generated
Standing doesn't come from standing. It's **converted**, in public, out of something you
already hold - see the forms-of-capital model in
[../docs/habitus-model.md](../docs/habitus-model.md). Your **Knowledge and Skills** (built by
your Base and Head) are one form; the team's **Trust** is another. Capital is what those turn
into once the team recognises them.

**Gaining Capital.** Maximum **+1 per character per week**, however many of these fire:

| Trigger | What converts |
|---|---|
| You taught on a **Teach** card this week. | Knowledge → standing. You give the know-how away and get standing back. |
| You led a **Demo**. | A public success → standing. |
| A **habitus strength** of yours visibly worked in front of the team - an Own It call that landed, calling out Knowledge Hoarding. | Disposition → standing. |
| You played **Take One For The Team** (§7), which only a Dependable character can. | Personal sacrifice → standing. You spent 2 of your own Motivation so the team's Trust could rise; the team saw it cost you something. |

All four require the team to **witness** it - no exceptions. Private competence earns nothing -
recognition is what makes standing exist at all. **Recognition (the Torso) leans into this
instead of opting out of it**: **once a week, for the whole team**, when **someone gains Capital**, a Recognition character
**names a teammate** - that teammate gains **+1 Motivation**.
Being seen is relational: crediting a teammate back is the one thing none of the
other three triggers ask for, and Recognition is the one habitus built to do it anyway.

**Losing Capital.** No weekly cap:
- A habitus **tendency** of yours fired publicly against the team's wishes: **−1**.

*(Extension: `game/extensions/performance-review/` restores a second, individualized Capital-loss
trigger - being the subject of a Performance Review - plus a way for the team to convert it into
a shared −1 Trust instead. Cut from the base game, see that pack's README for why.)*

> **This is what finally gives KNOWLEDGE HOARDING teeth (§11).** Hoarding protects your
> scarcity - you stay the only one who can do the thing. But teaching is the main route to
> standing, so the hoarder stays permanently **needed** and never becomes **respected**. That
> trade-off is the whole event, and it only exists once teaching pays Capital.

#### Standing doesn't update itself
**Standing** (the fourth row on THE TEAM, printed on the board and read from week 2, §3.0) is not its own resource - it just
names whichever character currently holds the highest Capital, and it is **not live**: nobody
re-checks it every time a Capital box changes. It gets re-read at two points only - the week 2
reveal (its first reading), and whenever an Event explicitly says to (REORGANISED is the only
one that does, so far). Outside those two moments, the marker stays where it last landed even
if Capital has since moved past it - Standing is a snapshot of a moment, not a live mirror.

#### The habitus trigger pattern
Every habitus effect reads as: **when [X] happens, if a character's habitus is [Y], then [Z].**
Habitus shows up in four places, and between them they cover everything a character does:

| Part | Reacts to |
|---|---|
| **Head** | **Zone** - your education is your row on your SKILLS grid (§8) |
| **Torso** | **Events** (one category worse, one not at all) and **Habits** (+1 Capital when yours arrives) |
| **Legs** | **Pressure** - a strength and the tendency that comes with it |
| **Base** | **Motivation** - a strength and tendency on your own Learn/Teach/Overtime/Hero, never on Work (§5.2) |
| **Legs** | **The Hero move** - every part is one of your Pressure Response and Events name a Pressure Response you alone can cancel |

#### The Hero move
The Hero panel on the person board opens in **week 3** (§3.0), the same week as the first Events.

Every Event card names one of the five **Pressure Response** options (Own It / Analyze /
Support / Speak Up / Engage). A character whose **Legs** is that Pressure Response may, **once per game**, spend their
**Hero** to **cancel that Event outright** - no Adaptability paid, nothing resolved. They gain
**+2 Capital**, and **one other character of their choosing gains +1 Motivation**: somebody
saw it, and it mattered to them. **The one exception is a Competitive Base** (§5.2), whose Hero
is reusable: they may play it again every time an Event names their Pressure Response, but **every play after
the first costs them 2 Motivation (paid at once) and gives no Capital**; the other character still gains +1 Motivation.

> **You must have at least 3 Motivation to play your Hero - always, for everyone, including a
> Competitive character's every reuse.** The first play costs you nothing - it is a threshold, not a price (a reuse costs 2 Motivation, above).
> People who are running on empty do not step up; that is the whole observation. Check it at
> the moment you play it.

This is the rule that makes **Celebrate** strategic rather than merely survival. The weekly
grind drags everyone toward the floor, so a team that only Celebrates enough to keep people
from quitting will find, somewhere around week 5, that nobody at the table is capable of a
Hero any more. The Events that only *you* could have answered arrive, and you watch them
land.

It also gives the Hero's own +1 Motivation a second job: hand it to the character sitting on
2, and you have just made *them* able to step up later.

All Event cards carry a Hero route except a handful (FALSE START, THE AUDIT,
EVERYONE IS EQUAL and THE WOLF), and the rest are split across the five Legs options, so **most
characters can answer several Events, whatever Legs they were dealt**. The cards that name no
Pressure Response at all save nobody - and **THE WOLF is answered by stepping up, never by a
Hero** (§11).

This is the sharpest version of the whole thesis. Your habitus is not better or worse than
anyone else's; it is *tuned to a situation you did not choose*. When the field finally asks the
question you happen to be the answer to, you convert disposition straight into standing - and
someone else is moved by watching it. When it never asks, you carry a Hero you never spent.
Every habitus effect (see the design rule in
[../docs/habitus-model.md](../docs/habitus-model.md)) should read as: **when [Event X]
happens, if a character's habitus is [Y] and their Capital clears a threshold, then [Z].**
Capital decides whether the *same* habitus-driven action succeeds, or just costs the
tendency's price.

> **Elite Athlete, revisited:** when the team is under real pressure (X) and a character's
> Legs is Own It (Y):
> - If **Capital is at or above the team average**: they get +1 immediate Work output - the team accepts
>   the lead.
> - If **below average**: no Work bonus. The team hesitates or pushes back, and the **−1
>   Trust** tendency still applies if no Knowledge holder was consulted.
>
> The habitus doesn't change. Whether it works depends on how the field currently reads that
> character - that's Capital.

#### The Capital threshold is relative, not absolute
Capital isn't a substance you accumulate; it's a **position in a distribution**. What matters
is how much you hold compared to everyone else in this particular field - and the field here
is this team.

> **Demo requires Capital at or above the team's average Capital**, counting every character still on
> the team. Check it when the week is laid out (§6.1 phase 1).
>
> The same test replaces every other "Capital of 3 or more" in the game, including the Own It
> pattern above.

At setup everyone sits at 0, which *is* the average - so **everyone qualifies and nothing is
locked**. But the moment one character pulls ahead, they raise the average and start shutting
the others out. Nobody wrote that rule; it falls out of the threshold being relative.

That is the "face of the team" concentration this section used to only warn about. Demo grows
the Capital that Demo requires, so standing compounds into one character - the same Hero-team
risk flagged in §14, now an actual mechanism instead of a paragraph. Deliberately routing a
Demo to a lower-Capital character costs the team a safer success, but spreads standing to
where it's needed, especially after onboarding (§12). That's a real strategic choice, and now
it's a real rule.

> **Two readings of the same rule.** Bourdieu's is the one already cited above - capital as a
> position in a field, not a substance. But "compare against the average, not a fixed number"
> is also exactly Foucault's **normalization**: power doesn't need an external absolute
> standard, only a distribution to sit inside of. The two aren't competing explanations here -
> Bourdieu and Foucault were real intellectual neighbours arguing about this same phenomenon,
> and the rule holds up under both readings at once. **A third:** Elias's figurational
> sociology rejects the free-standing individual entirely - there is no Capital value that
> exists before or outside the team, only a position inside the *current* figuration. See
> [../docs/theoretical-sources.md](../docs/theoretical-sources.md).

> **Not yet in play - sponsorship.** A researched option, held back until a playtest shows
> Capital genuinely concentrating: *a character with Capital 4 or more may be named alongside the
> presenter to sponsor a lower-Capital character's Demo, which then ignores the threshold.
> Success gives the presenter +2 instead of +1; failure costs the **sponsor** −1 as well.* This is
> Bourdieu's **consecration** - the established lending legitimacy to a newcomer, and carrying
> some of the risk. See B4 in the [assessment](../docs/playability-assessment.md). Don't add
> it until the problem it solves has actually appeared at a table.

Other activities that might reasonably need Capital (e.g. representing the team in a
management-facing meeting): to be decided - playtest and tune.

### 5.2 Base - your Motivation, not your Work
Your Base never touches Work or a feature, and (with one exception, Dependable) never a Team State
track. It answers a narrower,
personal question: what costs *you* energy, and what gives it back? Like every other habitus
part it pairs a strength with a tendency (see the design rule in
[../docs/habitus-model.md](../docs/habitus-model.md)) - but both halves move only your own
**Motivation** (§5), never a feature, and never anyone else's day. That's
the point: a team can dodge a bad *feature* fit by working in parallel, but it can't dodge one
character's own Motivation for them.

| Base | Strength | Tendency |
|---|---|---|
| **Bookish** | **+2 Motivation** when you play Learn | **−1 Motivation** when you play Teach |
| **Hands-On** | **+2 Motivation** when you play Teach | **−1 Motivation** when you play Learn |
| **Sheltered** | The weekly grind (§5) doesn't affect your Motivation | **You never rise above 3 Motivation** - insulated from the highs as much as the lows |
| **Dependable** | **TAKE ONE FOR THE TEAM**, printed on the card: spend **2 Motivation** and the team gets **+1 Trust** and you gain **+1 Capital** (Trust still rises at most once a week, §7) | **The price is yours alone:** 2 Motivation. Nobody else can play this action |
| **Competitive** | **Your Hero is reusable** - every time an Event names your Pressure Response, you may play it again (still needs 3 Motivation, every time; **every play after the first costs 2 Motivation and gives no Capital**) | **ANOTHER PLAYS HERO:** whenever a *different* character plays their Hero, you lose **1 Motivation** - you needed that win |

Each **Legs/Pressure Response** pairs the same way, keyed to whichever Team State track (§4)
it reads as most under pressure - high, it lands as **+1 Motivation**; low, the same instinct
reads as overreach for **−1 Motivation**:

| Legs | Track | Strength (track 3 or more) | Tendency (track 1 or less) |
|---|---|---|---|
| **Own It** | Trust | **TAKE THE BLAME** for an uncancelled Event, at the cost of 1 Motivation: the team gains +1 Trust at once. It needs an Event to land, so it is not played every week; it counts as the week's one Trust step | **−1 Motivation at Trust 1 or less** - nobody trusts you with it, so it reads as overreach |
| **Analyze** | Capability | +1 Motivation - the question was worth asking | −1 Motivation - analysis paralysis |
| **Support** | Shared Practice | +1 Motivation - people leave the room feeling better | −1 Motivation - it reads as hollow |
| **Speak Up** | Trust, as a requirement only | **THE GIFT, once a game:** you give any teammate +1 Motivation - you said the thing everyone was quietly worried about, and it lifted them. It needs Trust over 2 (speaking up needs a team that is safe to speak in), it can be given whenever, and the receiver caps at 5 | none |
| **Engage** | The week, not a track | **+1 Motivation in weeks 1-3** - you throw yourself in while the project is new | **Nothing in week 4, then −1 Motivation in weeks 5 and 6** - the field has moved on and the same instinct reads as overreach; from week 7 it stops mattering |

**Speak Up** is the exception to the track rule: it has no track and no tendency. It is
**the gift** - once a game its holder gives any teammate **+1 Motivation**, free, as long as the team's **Trust is over 2**
(Edmondson 1999, 2003: people only speak up where it is safe to). It can be given at any time, up to the quit check at step 7 -
so it can pull a teammate back from 0 before they leave, or lift someone to 3 so they can play their Hero.
**Own It** keeps only the low half of the track rule (−1 Motivation at Trust 1 or less); its strength is **taking the blame**:
when an Event is not cancelled and lands, a character with Own It may take the blame for it at the cost of **1 Motivation**,
and the team gains **+1 Trust** at once. There is no limit on how often, but it needs an Event to land, so it is rarely
played. It shares Trust's one step a week with Engagement, Take One For The Team (§7) and itself.

> **Why Own It works this way.** Edmondson (1996) found that the teams that *reported* the most errors were the
> ones where it was safe to, not the ones that made the most; psychological safety (Edmondson 1999) is built when
> someone goes first and admits a mistake, and Nembhard & Edmondson (2006) show that a leader's visible fallibility
> invites the others to speak. Taking responsibility is also what repairs trust after a failure (Kim, Ferrin,
> Cooper & Dirks 2004), because it signals integrity and benevolence (Mayer, Davis & Schoorman 1995). The cost is the
> point: the admission is a real loss of face, which is why the character pays Motivation. It needs an Event to have
> landed, so it is not played often, and the weekly Trust ceiling keeps it from becoming a Trust machine.

Standing (the highest Capital in the team, §5.1) still drives Authorized Voice (§18). **Engage** reads the week number instead of a track: it pays early
and then costs for two weeks, then stops (Bourdieu's hysteresis - a disposition that outlives the field that rewarded it).

All five Base options are personal and apply only to your own Motivation pool, **except that
Dependable also moves Trust and your own Capital**. None of them
ever touch Work or a feature - which is also why none of them
need a Focus, a target feature, or any restriction on who works what: there's nothing left to
route around.

Legs reads a Team State track as its *trigger*, but the payoff is still only ever your own
Motivation - no Base or Legs option ever changes Work, a feature, or a track's value, except
Dependable (Base) and Own It (Legs), which each move Trust one step.

They all matter for the same downstream reason: Motivation is what decides whether you can
still play your **Hero** (§5.1) and whether you **quit** (§13). A Bookish character endlessly
assigned to Teach and never allowed to Learn is being quietly run into the ground, and it will
show up on their own track - nobody else's.

## 6. The Working Week

### 6.0 The two currencies
The team spends exactly two things, and nothing else.

**Days - the team's time.** A week is **five days**, and that is the *whole team's* week - not
five days each. Three players or six, the week is still five days. Each day is **one Activity
card** (§7), and it is **the team's card**: nobody plays it, nobody takes the day, and no
character's Skill, Knowledge, Habitus or Capital is applied to it.

> The project's budget is **7 weeks × 5 days = 35 days.** That is the number Work Costs get
> compared against, and it does not move.

**Why the team, not the person.** This game is about how a team spends its time, and that
shouldn't change because someone extra joined. Adding people gives you **more options, not
more actions** - a bigger team covers more Skills and holds more Knowledge, so you can pick a
better character for each day. It also gives you **more people to keep motivated**, and the
weekly grind (§5) hits every one of them while a Celebrate still costs the same single day.
Big
teams are more capable and harder to sustain. That's the trade, and it's the same trade real
teams make.

**Motivation - personal, and the only way to buy more.** Days are shared and fixed;
Motivation is per-character and genuinely spendable (§5). Spending it is the only way to push
a week past five days - see Overtime (§7).

### 6.1 The weekly turn
The game is **7 turns, one per week**. Each week runs in four phases.

**Four words, used the same way everywhere** (they were being mixed up at the table):

| Word | Means |
|---|---|
| **Shit Happens** | The *step* where Events are drawn (phase 2), and the *board* you do it on. Nothing else. |
| **Event** | One *card* drawn in Shit Happens. Never called "Shit Happens" or "the shit". |
| **Adapt** | The *step* after it (phase 3), where you respond to the Events. |
| **Cancel** | What you *do* to an Event in the Adapt step: discard it so it never happens. You cancel by paying its **Adaptability cost**, by playing a Hero, or with Authorized Voice. |

"Adaptability" is only ever the shared tokens, and an Event's **Adaptability cost** is the number
printed on it (the card's HOW TO ADAPT box lists its three ways to cancel it).

**1 - Plan the week.** Lay out **five Activity cards**, one on each weekday slot Monday to
Friday. Nobody is assigned to a card, now or later - Activity cards are the team's, not a person's.
A slot may instead take a **Flex marker**, flipped, giving back a day someone worked as Overtime (§7).
Then stop. Nothing has resolved.

**2 - Shit happens (from week 3; skip it before).** Draw **2 Events** and turn them face up beside the week. Read them
out. **Do not resolve them yet** - they are threats, not yet facts. They are aimed at the week
you have *already committed*, which is the point.

**3 - Adapt (from week 3).** The team may spend **adapt tokens** from the shared **Adaptability pool** (§4) to **cancel an
Event**. Each Event costs its printed **Adaptability cost**, in adapt tokens; pay it and the card is
discarded - it never happened. Cancelling is **all or nothing** - you cannot part-pay a cost of 3
with 2 and soften it. The week you laid stays exactly as you laid it: Adaptability buys you out
of an Event, never a different plan.

> **Why there is no "change a card" option any more.** v0.30 let you pay 1 token to swap a laid
> card for another Activity. It was removed after the first full playtest: nobody understood it
> as a second use of the same token, and it only existed to feed the Autonomy Need.

Two things cancel an Event **without costing Adaptability at all**:
- a character's **Hero** (§5.1), if the Event names their Pressure Response - once per game, needing 3 Motivation (a Competitive character may do it every time);
- **Authorized Voice** (§18), once a week, if the team has it, against a **Customer** Event only.

**Management Events cost Capital, not tokens.** Adapt tokens cannot cancel a Management Event, and neither can Authorized
Voice. One character pays from their **own Capital**, and it must be **the character with the most Capital** (any one of them if tied) - **1 Capital** if the card's Adaptability cost is 1, **2 Capital** if it is 2 or
more (a Habit takes 1 off the printed cost first, as below) - and the card is discarded. If the top character cannot afford it, nobody can. A **Hero** still cancels it for free, as
for any Event. Capital paid is gone; it is paid at once, at step 3. THE WOLF still cannot be cancelled, and THE DATE MOVES UP is unchanged.

And a **Habit** (§18) takes 1 off the Adaptability cost of its Event category, so a cost-1 Event of that
category is free. **THE DATE MOVES UP is the exception: it costs no tokens because tokens cannot buy it
off.** Someone has to say no - a **Speak Up** Hero or **Authorized Voice** - or the deadline moves.
**THE AUDIT and EVERYONE IS EQUAL** also cost **1 less while the plinth holds 1 feature or
none** - an audit needs something to audit - and this stacks with the Habit.

**One Event cannot be cancelled at all: THE WOLF** (§11). It prints no ADAPT number and no HERO
line, and tokens, a Hero and Authorized Voice all do nothing against it. The team answers it
at step 4 by deciding whether to step up.

**Worked example.** The pool holds **3 tokens** (a Demo or Workshop has filled it). You draw EQUIPMENT OUTAGE (cost 2) and A FLAT
WEEK (cost 1). You already hold **Who Knows What**, which discounts Environment Events, so
the Outage costs **1**, not 2. Now you choose:
- cancel both (1 + 1), keeping your last token; or
- cancel the Outage (1) and let A Flat Week land, keeping 2 tokens; or
- cancel neither, keep all 3 tokens for next week, and take both Events.

If someone at the table has the **Support** Legs and **3 or more Motivation**, they could
instead Hero the Outage for free, keeping all 3 tokens in the pool - and take +2 Capital for it.

**Then resolve whatever survived.** Events you did not cancel happen now, before the week runs.

#### Two ways out of an Event, and a Habit that changes the price
Every Event card prints the same **HOW TO ADAPT** block, Torso reaction (if any) printed just
above it. Two of its lines remove the Event, joined by an "or" - it prints a bare number and
unit (no repeated "ADAPT" label, since the box header already says it):

| Route | Costs | Limit |
|---|---|---|
| **n ADAPTABILITY** | n adapt tokens (the Adaptability cost) | Whatever the pool holds |
| **HERO** | Nothing. A named Pressure Response (§5.1) | Needs 3 Motivation. Once per game, per character - except Competitive, every time |

**The third line, HABIT, changes the price - and the card tells you what to.** Each Event
names the Habit matching its category. If the team has acquired it (§18), the card's own HABIT
line states the result: a card costing 2 reads *so it costs 1 instead*. **A Habit always
takes 1 off, minimum 0** - a cost-1 Event is **free** for a team that holds the matching Habit
(that card reads *so it is free*), and costs 2 and 3 become 1 and 2. No
one has to work out which, and neither board carries the rule: it is printed on the card in
front of you.

**Big Events cost more.** An Event's printed Adaptability cost is its size. **1** - a nuisance:
about one lost day, or a Motivation hit (BUDGET CUT, REQUIREMENTS CHANGE, PRIORITY CHANGES, FALSE
START, A FLAT WEEK, THE BIKESHED, LEADS FROM BEHIND, ALWAYS REACTING). **2** - a real hit: a lost
card plus something else, or rework (STATUS MEETING, NEGATIVE FEEDBACK, SCOPE CREEP, KNOWLEDGE
HOARDING, BURNOUT WARNING, EQUIPMENT OUTAGE, MORE HANDS, OLD FOUNDATIONS, THE TEAM SPLITS,
REORGANISED, THE AUDIT, EVERYONE IS EQUAL, THE FIXED PART). **3** - lasting or whole-week damage (EVERYTHING AT ONCE, THE DATE MOVES
UP, THE DASHBOARD, SHAKY GROUND). **THE WOLF** has no cost: it cannot be bought out. A token is a day of Workshop, so a cost-1 Event is
worth cancelling, a cost-3 one is worth planning for.

| Category | Habit that discounts it | Grown on |
|---|---|---|
| **People** | Psychological Safety | Trust |
| **Environment** | Who Knows What | Capability |
| **Management** | Shared Repertoire | Shared Practice |
| **Customer** | Team Reflexivity | Reflect (banked tokens) |
| **Management, Customer** | **Authorized Voice** - cancel one Customer Event a week outright (Management Events cost Capital, §6.1) | Standing |

This is the difference between a team that copes and a team that has changed. Adapt is
scrambling: it costs you the same every single time. A Habit costs nothing forever, because it
isn't a resource - it's who you now are. Wenger's shared repertoire is exactly this: the
practices a community builds until the thing that used to be a crisis is just Tuesday.

**4 - The week runs.** Resolve the five cards. **Order does not matter** - the week happened at
once, and every Activity is written so that it doesn't care what was resolved before it. Work
out the total, move the counters, done.

The weekdays are there so the week *reads* like a week, and so five slots are obviously five
days of a team's time. They are not a sequencing puzzle.

**Then close the week**, in this order:
1. **Bank** any feature whose Work counter reached its Work Cost (§10) - lift the lock tile off
   anything it unlocks.
2. **Walk the Ledger** coins, at most one step each, and flip any that reached its ring (§18).
   **Add this week's adapt tokens** to the pool (**from week 3**; Workshop, Demo, and Reflect if Trust is
   3 or more - cap 6; a Reflect also fills a Team Reflexivity well, §18).

**Last, count Motivation (step 7, the grind; from week 2).** It is its own step, after the Ledger, and it is
done **as a single net number per character:** −1 (the weekly grind), ±1 per matching Event
category this week per their Torso (§5, "Motivation depends on habitus" - check who was hit
and who was immune before totaling), +1 if their Need was met (§5; a **Quality** character
with no Work added to a feature this week takes −3 instead), −1 if they are **Competitive** and
somebody else played a Hero this week. Apply the net number, then any character at 0 quits -
this is the only moment a quit is checked. **Everyone still in the team then loses 1 Motivation for each character who quit.** Then **advance the week.**

Banking comes first because a banked feature lifts its lock and decides whether Celebrate had something to mark. **The
project ends when Week 7 closes.**

> **Why weeks and not days.** You commit all five days *before* you know what's coming. Plans
> get made in ignorance and reality lands on them - which is both the honest version of
> project work and the reason Adaptability is worth paying for.

Wherever an Event or rule says *"the team spends an Engagement/Plan/Reflect/Workshop day,"*
read it as **one of the week's five cards**, unless the card says otherwise.

#### The week at a glance
This is the order, every week, and it is printed down the side of **every person board** so
nobody has to ask. Tick it off aloud.

1. **PLAN** - lay five cards. Nothing resolves.
2. **SHIT HAPPENS** (from week 3) - draw 2 Events. Read them out. Nothing resolves.
3. **ADAPT** - cancel Events: pay an Event's Adaptability cost in adapt tokens, or play a Hero.
   Hero (needs 3 Motivation) and Authorized Voice are free of tokens.
4. **THE REST HAPPENS** - resolve every Event nobody cancelled.
5. **THE WEEK RUNS** - resolve the five cards in any order. They are the team's cards: no
   card belongs to one person.
6. **CLOSE** - bank features → walk the Ledger and add adapt tokens.
7. **MOTIVATION** (from week 2) - count it as one net number (the grind -1, values, Need from week 3) → anyone at 0
   quits → next week.

**When Motivation moves - the one rule to remember.** Motivation is counted **once a week, at step 7**. During
steps 1-6 you only *note* what is owed; you do not touch the tokens, except for the payments in the left column.

| Moves **at once**, when the card or power is played | Moves **at step 7**, in the one net number |
|---|---|
| Workshop (every character pays 1) · Take One For The Team (pays 2) · Own It (pays 1) · the gift of +1 Motivation | the grind (-1) · Event losses by values (the Event resolves at step 4, the tokens move at step 7) · your Need met (+1, from week 3) · Competitive when a Hero was played (-1) · Celebrate and Demo (+1) |

Quits are checked **only after** the step 7 number is applied (§13). A character who paid at once during the
week is already lower when step 7 starts.

## 7. Activities - one card, one of the week's five days

Every Activity has an exact effect. Nothing here is "may" or "improves" - if a number isn't
listed, nothing happens. **Nobody plays an Activity card - it is the team's.** There is no
assignment step, no executor and no character disc; the card does what it says for the whole
team. Where a card's Capital gain has no single teacher or
presenter named on it (a collective effort, not a paired one), the team nominates **one**
character to receive it.

| Activity | Exact effect |
|---|---|
| **Work** | **+1** to one feature's Work counter (§10). Modified by Capability (§4). **Minimum 0.** Can't target a feature whose Dependency is unbanked. |
| **Plan** | Choose **one** feature: **every Work card played on it this week produces +1 extra** - a plain Work card then delivers **2**, so Plan + 2 Work (4) beats 3 Work (3) (Low: no bonus). **The bonus lasts the week it was Planned; it no longer carries into the next week on a High feature (v0.37).** |
| **Engagement** | **+1 Trust.** The team card: everyone takes part and nobody is singled out. Wenger's *mutual engagement*, Edmondson's safe-to-ask, safe-to-admit-a-mistake. **At most one a week - there is only one Engagement card.** |
| **Learn** | **The whole team learns: every character** marks one **free square** (one with **no tile on the Zone yet**) on their own SPECIMEN (§8), **in their own row**, immediately **left or right** of one they already cover - **then the team puts a tile down on the Zone for each**. **Learn never flips a tile.** One card can add **up to five new squares**; a character with no free square beside one they cover marks nothing, and two characters cannot take the same square on one card. No teacher, no Capital - an instrument can be got hold of alone. |
| **Teach** | Let **up to two different characters**, each already covering a square, each let another character mark a square they don't yet cover **that someone already covers**, any row, immediately **up, down, left, right or diagonally** of one *the teacher* covers - **then flip that tile to its stacked face on the Zone** (Teach never puts a new tile down). **Both teachers +1 Capital.** **Does nothing while Trust is 1 or less.** |
| **Demo** | Needs **Capital at or above the team average** (§5.1). **The whole team takes part**; the team then names **one** character to receive **+1 Capital and +1 Motivation**, and **the team gains +1 Adaptability** (a token added at the close, like Workshop's; it was +2 from v0.39 to v0.41). |
| **Reflect** | **At most one a week - there is only one Reflect card.** Needs **Trust 3 or more**. **+1 Adaptability (from week 3).** Look back at **last week**: if it gave evidence - **◎** a feature was banked, **↝** the team adapted to 2 Events, or **↻** a Hero or a token was played, or an Event cost the team Trust, Capability or Shared Practice - also **+1 Shared Practice** and the team **also** fills the matching Team Reflexivity well (§18); the token still goes to the pool. The token arrives at the close like any other. |
| **Workshop** | **Every character pays 1 Motivation.** **+4 Adaptability** (it was +3 before v0.38). The meeting nobody wants and everybody sits through. One way only: Adaptability never turns back into Motivation. **Does nothing if any character is on 1 Motivation** - nobody can pay their way to a quit. **Open from week 3. There is one Workshop card, so at most one a week.** It counts for the Hierarchy Need (§5). It merges the old Align and Workshop (§9, v0.28). |
| **Onboarding** | **Only when a seat is empty** (someone quit or was fired, §13). **The team lays it to bring a replacement in, and it costs the day.** The new character joins at once with a fresh Habitus, Skills and Knowledge, **Motivation 3** and **Capital 0**. **There is one Onboarding card, so at most one replacement a week.** Every quitting rule is printed on the card. |
| **Celebrate** | **Open from week 1** (it has nothing to lift until the grind starts in week 2). **At most one a week - there is only one Celebrate card.** **+1 Motivation to every character on 3 or less** (nobody above 3 gains). **Only if there is something to celebrate:** a feature was banked this week, or every Event drawn this week was cancelled. Otherwise the day is spent and nothing happens. **A Celebrate also does nothing if the team celebrated last week.** |

There are **ten** Activities, and none of them is "rest" - resting isn't something a team does
at work. **Celebrate** is what is: you mark what you got done, in work time, together. It is
the only thing that pushes back against the weekly grind (§5).

### When a card's result arrives
Every card has a moment when its result lands, and the cards now say so:
- **Work** moves its feature's counter as the week runs; a feature that reaches its Work Cost is
  **banked at the close**.
- **Engagement, Learn, Teach and Reflect** move the **Ledger**. The Zone fills in at once, but a
  Ledger track only steps when the week **closes**, one step a week, so the new level works **from
  next week**.
- **Workshop**, **Demo** and **Reflect** (when its token goes to the pool) add **adapt tokens at the
  close**. A token is first **spendable in next week's Adapt step**: it cannot help against this
  week's Events.
- **Celebrate**'s Motivation lands at **step 7, together with the grind**.

### Why Workshop costs Motivation
**Workshop** is the meeting nobody wants and everybody sits through: the team agrees what it is
actually doing, and it is worn out by the end. Every character pays **1 Motivation** and the team
gets **+4 Adaptability**. It is the one place the two currencies meet, **and only in one
direction**: Motivation can buy Adaptability, never the other way round. A team that celebrates
well can afford a meeting; a team that is already on 1 Motivation cannot, which is why the card
does nothing while anyone is that low.

### Why Celebrate needs something to mark
A celebration with nothing behind it is not a celebration. Celebrate only lifts anyone when the team
has just *done* something: a feature was banked this week, or every Event drawn this week was
cancelled. Then it gives **+1 Motivation to every character on 3 or less** - it lifts the people who
are low, it does not float a team that is already fine. A week with nothing to mark, and a week
where a feature was banked but A FLAT WEEK took the mood out of it, still costs the day.

That builds the rhythm the game is really about: *deliver, then mark it*. It makes the
Feature Tower and the Event cancels emotionally load-bearing rather than decorative, and it rewards
timing rather than just spending.

It's also the honest version of how teams actually sustain themselves across a hard project.
They don't rest in the middle of it. They ship something and say so.

### Why Celebrate is small
In the balance runs the best play was a Celebrate every single week, whether or not anything had
happened: it gave every character Motivation and floated the whole team above 4. Now it needs a reason,
it gives +1, and it only lifts characters on 3 or less, so it cannot be the whole plan: Needs, Habits
and the Events you cancel have to carry the rest.

### Overtime, and the hours you owe
> **Overtime.** Any week, the team may play **one sixth card**, matching one character's
> Item - there is only one Overtime slot on the board. That character immediately **spends 1
> Motivation** and takes a **Flex marker** - a day the project now owes them. **The team
> holds at most one Flex marker at a time**, so Overtime is only open when none is owed.
>
> **Flexing back.** Place the **Flex marker into a weekday slot** instead of a card and **flip** it. That day
> produces nothing at all - it's the day being given back - and the marker goes back to the supply at the close.
>
> **At the end of the project, every Flex marker still held costs 2 Team Score** (§16). Hours
> nobody ever gave back.

**Overtime buys timing, not capacity.** Six days this week and four the next is still ten days - the extra card costs a Motivation and returns nothing net. What it buys is *when*: banking a
foundation a week early unlocks its gated feature a week early, and on the critical path that
can be worth more than the day itself.

The exception is the one everybody recognises. **In week 7 there is no "later" to flex back
into** - so crunching at the deadline genuinely does buy days, and the bill arrives as Team
Score instead. That's the whole Hero-Team path (§14) compressed into a single decision, made
at the exact moment real teams make it.

> **The week runs 4 to 6 days, and both ends cost you.** Under-fill and the project slips.
> Over-fill and you're borrowing from a week that hasn't happened yet.

### Take one for the team (Dependable only)
> **A Dependable character may pay 2 Motivation for the team's +1 Trust and their own +1 Capital** - a
> standing action printed on their card, not an Activity card, usable even in a week with no free slot for
> Engagement. **It has effect at once**: move the Trust coin up the moment the Motivation is paid, from
> week 2 on (when Motivation opens), not at the close of the week.
> Once per week. **Trust still rises at most once a week** (the shared ceiling below): if it already rose this
> week (Engagement, Own It, by anyone), the action still costs 2 Motivation and still gives the +1 Capital, but moves
> no Trust. **No other character can play it.**

It's the personal-cost mirror of Overtime: Overtime borrows against the *project's* clock
(a day now, a Flex marker owed later); this borrows against a *character's* Motivation instead,
for a track the team couldn't otherwise afford to move that week. It belongs to the Dependable
upbringing (§5.2) alone, so a team without one has Engagement as its only way to raise Trust.

**Two limits that apply to everything above:**
- Work output is never below **0**.
- Each Ledger track rises by at most **1 per week**, however many cards - or standing
  actions, like Take One For The Team - push at it.

### There is no weekly output ceiling any more
> **Removed on purpose.** Work used to cap out at *(Work cards played) + 2 + (1 per Habit)*.
> It doesn't any more. If Capability, Skill, Knowledge and Habitus all stack on one card, it
> produces all of it - that's what three or four weeks of deliberate investment is *for*.

The old cap existed to stop a maximally-stacked team running "a completely different economy"
from a badly-built one. **That's now the point, not the problem.** A team that invested in
Capability, taught its Skills around, and kept Knowledge current genuinely does run a different
economy - and the cost of getting there was real: three-plus weeks of Learn, Engagement and
Reflect days that weren't spent building. The consequence lives in the investment, not in a
ceiling on the payoff.

This removes the only mechanical grounding **Brooks's Law** had in this game (the per-feature
cap, just above, was the other one). Both are gone on purpose now - see
[Designer's Notes](../docs/04-designers-notes.md) for the honest accounting of what that costs
the theory, and log what an uncapped week actually does to the 18-Work / 35-day budget in
[../playtests/README.md](../playtests/README.md), because nobody has derived those numbers
against this version yet.

### Why Plan scales with Complexity, without letting one card finish the job
Every Work card gets the same **+1 extra** when Planned - the bonus itself never changes size,
so Planning can never let a single card outrun a feature's real Work Cost. What Complexity
changes is **whether it pays at all**: Low gets nothing, Medium and High get it for the week they were
Planned. **Until v0.37 High kept the bonus into the following week too; that carry-over was removed**, so a Plan
is always a one-week decision. High features still take a bigger rework hit from Events
(§10), so Planning a hard feature stays worth the day, but it is not a lump sum that could finish it outright.

Note that Plan buys nothing unless Work follows it *in the same week*: a Plan card played on a
feature nobody then works on is a wasted day. That's the real decision, and it doesn't need a
sequencing rule to be sharp.

Every non-Work activity above maps to a specific Wenger or Vygotsky mechanism, not generic
"team building" - see [../docs/team-learning-model.md](../docs/team-learning-model.md) for
why each one exists and what it's really doing, including why Trust stands in for
psychological safety in this game.

## 8. Knowledge & Learning - the Zone (board 4)
What a character can do is tracked **twice, and the two do different jobs.** Each character's own
**SKILLS** grid on their person board (the **SPECIMEN**) is the record of *what I cover*: a 5x5
grid, **Education** (row: your Head) by **Skill** (column: your Item), the same rows, columns,
hexagons and diamonds as the **Zone** board (board 4). A counter in a square means you can do that
row's work with that column's instrument. The **Zone** board is the team's picture of the same
squares: **25 two-sided tiles**, one per square. Everyone can read everyone's sheet, so nobody
has to remember who can do what; the Zone shows at a glance what *the team* can do.

> **Why it is split.** The first playtest (2026-09-25) tracked squares as tiles on one shared 5x5
> grid, five or six people at once, and found it close to impossible. A square is one
> character's fact, so the **sheet** is the record. The Zone tile is only ever updated at the
> moment somebody marks their sheet - never scanned for.

**The tile has two faces.** **One-person face:** exactly one character covers this square.
**Stacked face:** two or more characters cover it. A square nobody covers has no tile. The faces
are printed in the Ledger colours of what they feed: the one-person face in **Capability** green
(a full row or column of tiles pays Capability), the stacked face in **Shared Practice** amber
(the flip pays Shared Practice).

**Setup.** Each character marks **one** square on their SPECIMEN: where their **Head's** row
meets their **Item's** column. Use any small counter with two distinct faces - a coloured face for
"new this week" and a plain one. Then put a tile on the Zone for each marked square, **stacked
face up** if two characters started on the same square.

**Whenever someone covers a square (Learn or Teach), do two things, in this order:**
1. **Mark it on the SPECIMEN** of the character who learned.
2. **Cover it on the ZONE.** **Learn** always puts a tile down, one-person face up (the square has no tile yet). **Teach** always turns a tile to its **stacked** face (the square already has a tile; it stays stacked, a third character changes nothing).

There are two ways to cover a new square, and neither is a long leap - that's Vygotsky's
**Zone of Proximal Development** made physical, one step from what you can already do. **Learn**
(§7) covers a free square - one with no tile on the Zone yet - **left or right** of one you already cover, in your own row only,
alone, no teacher needed. **Every character learns on the same card**, so one Learn can put up to
five new tiles on the Zone. **Teach** (§7) lets **up to two different
characters**, each already covering a square, each let one other character mark a square on their
own SPECIMEN **up, down, left, right or diagonally** of one *the teacher* covers - in any row, but only a square somebody already covers: Teach flips a one-person tile to its stacked face and never puts a new tile down. **Both teachers gain +1 Capital.** One
card, one day, two pairs - a second teacher doesn't cost a second day; a training has to be
conferred by somebody who holds it, a skill can be picked up alone - that difference is the whole
reason the two are separate cards. Counters are never taken off, and tiles are never turned back.

The Ledger reads the Zone in **two** ways, and only at the moment a tile goes down or flips:
- **Capability +1** when a **whole row or a whole column of the Zone** now has a tile on every
  square (either face). Look only at the row and column of the square that just changed.
- **Shared Practice +1** for **every second tile that flips to its stacked face**: two flips make one step.
  Count the flips as the game goes. A flip means two of you now cover the same square.

And one read of a single sheet: **Cross-Trained** (**Capability +1** for the team, not Capital) the first time a character
has squares in a **2nd column** of their own SPECIMEN.

One step a week per track, as ever (§7). Nothing else on the Zone pays: no per-column card
bonuses, no partial credit. Only Learn puts new tiles on the Zone, so a full Zone column needs characters who start in every row, since Learn never leaves your own row.

### Teaching costs a day, and a day is the scarcest thing there is
**Learn and Teach happen as the card is played.** Each takes one of the week's five days and
that is its whole cost for Learn - no Motivation, no Capital, nothing owed afterwards. The
teacher on a Teach card is barred from
nothing; they simply spent a day on this instead of on the tower.

That day *is* the scaffolding cost. Five days a week for the whole team, against 22 Work and a
35-day budget (§3.2), means every day spent teaching is a day the tower does not rise.
Vygotsky's **more knowledgeable other** is priced here as **opportunity, not penalty**: nobody
is punished for teaching, they just cannot also have built something with that day.

Two harder versions were modelled and dropped. Charging **two** days outright - the literal
reading of "a specialist teaching someone is worth two person-days" - drops a well-played
invested game to ~16 Work against the 18 the project needs. Barring the teacher from Work for
the rest of the week landed at ~20, but it charged for teaching twice: once in the day, again
in the restriction, which made the best teacher the worst person to teach.

> **What this change is worth.** A team that plays four Learns across the project keeps roughly
> four Work days it used to forfeit - about **6 Work** at the bounded rate of ~1.4 per Work day
> (§3.2). That deliberately tilts the game toward the invested line, which is the thesis. It
> wants playtesting rather than further modelling.

### The zone - you can't teach what you only just learned
**A square you got this week cannot be taught this week.** Its counter goes on coloured side up;
flip it plain when the week closes.

This is the **zone of proximal development** made physical. Before this rule, a Knowledge could
cross the whole team in a single week - A teaches B on Monday, B teaches C on Tuesday - which
says that being told a thing and being able to teach it are the same state. They are not. The
gap between them is exactly what Vygotsky named.

One teacher may still hold a workshop instead: A can teach B *and* C **using two separate
Teach cards**, because A has held the Knowledge all along. That costs **two of the week's
five days** - a genuinely different choice from the two-teachers-one-card version above (one
teacher reaching two learners, instead of two teachers reaching one each).

> **Marx's overcome division of labour, played out square by square.** A character who starts
> narrow - one row, one column - and ends the project covering much of their grid isn't just more
> Capable; they're closer to Marx's "fully developed individual" (*The German Ideology*, 1846),
> able to do more than one kind of work instead of being fixed to a single fragment of it.
> **Knowledge Hoarding** (§5.1, §11) is the same idea from the other side: treating what you
> know as private property, withheld rather than made social, is exactly the alienation this
> mechanic punishes - which is why only teaching, never hoarding, ever converts to Capital.

## 9. Meetings (retired, v0.28)
Meet used to split into **Working Meeting** (builds shared understanding, may raise Trust) and
**Record Meeting** (a no-op that only satisfied Event demands for one). That split is gone -
the Activity is now **Workshop** (§7): +2 Adaptability, the richest in Motivation pays 1, no second mode.

> **Event: ANOTHER STATUS MEETING** - *"Just a quick 30-minute check-in."* Actually costs the
> team **one of its five days** this week. Effect: **−1 Motivation** (everyone). (The
> corporate name is deliberate here - this is an Event, the world imposing itself on the team;
> Workshop is the team choosing to spend a day on purpose instead.)

## 10. Feature System
Each feature has a Work Cost, Complexity, Dependencies, and a running
**Work counter** starting at 0. A Work card adds to that counter - usually +1;
Habitus/Capital effects can add more (§5.1), and Capability can add even more (§4).

**Dependencies gate Work.** A feature with an entry in the "Depends on" column (§3.2) can't
receive Work until its prerequisite feature is placed on the Feature Tower. Work spent on it
before that is wasted.

**And the blocks enforce it themselves.** **D and F have no flat bottom** - a cone and a wedge.
They cannot stand on the plinth, on the table, or on any other block. Each seats into a cradle
that exists on exactly one piece: D's cone into B's dish, F's keel into C's groove. So a
dependent feature is not merely *forbidden* before its prerequisite lands, it is physically
**unplaceable**, and the finished tower becomes a record of what got built on what.

**Nothing caps how many Work days a feature can absorb in a week.** If the team wants to put
all five days into one feature, they can - there's no rule stopping them, and no day is ever
wasted just for landing on a feature that already has Work on it this week.

**The consequence isn't a rule, it's an opportunity cost.** Five days is still five days -
every one spent on Work is an Engagement, Workshop, Learn, Reflect or Celebrate that didn't happen.
A team that never builds **Shared Practice** also never gets its payoff: at 0 **Plan does
nothing** (§4), and a team that never builds Capability loses its first Work card every week.
That's the brake now: a stalled Ledger, not a hard ceiling.

**Once a feature's Work counter reaches its Work Cost, the team gets to place that feature's
block on the Feature Tower** at the end of that week (§6.1). That placement is how
progress actually becomes visible - there's no partial stacking before that point, and
nothing to show for a half-finished feature except a counter quietly filling up.

Reaching the Work Cost doesn't guarantee the feature stays placed. Events and feedback (via
Demo) can add rework, extra requirements, defects, or new dependencies, which raise the
effective Work Cost or knock Work back off the counter - a feature can get pulled back off
the tower if that happens after it was placed. This is what keeps the game from being a plain
worker-placement puzzle.

**Complexity scales rework.** Event cards that print a rework number (NEGATIVE FEEDBACK's
−2, TECH DEBT SURFACES' +1 Work needed, §11) assume a Medium-complexity feature. Adjust by
the feature's real Complexity: Low is **−1** off the printed number, High is **+1** - a High
feature genuinely has more that can go wrong.

The **Feature Tower** is a display of **what's actually been delivered**, not
work-in-progress. Each placed block is a small, permanent-feeling win, and the growing gap
between placed and required features builds pressure as the deadline gets closer.

> **No block carries a name.** Nobody privately owns a feature, and Team Score belongs to the
> team, not to whoever last touched a given block - closer to a worker-owned cooperative than
> a factory floor. See [../docs/theoretical-sources.md](../docs/theoretical-sources.md) for
> why that's worth saying out loud rather than assuming.

## 11. Events
Drawn throughout the project; these represent the unpredictable stuff outside the team's
control.

### Rhythm: two Events per week, drawn *after* the plan is committed
**Draw 2 Event cards every week, in phase 2 of the weekly turn (§6.1)** - after the team
has laid out its five cards, and before any of them resolve. Twelve Events (weeks 3-8)
across the project.

This timing is the entire point, and it replaces v0.1's hidden-Event-day token. You commit
the week in ignorance; then reality lands on it. Events can:
- **take a day off the board** - remove one of the five cards; it never resolves;
- **invalidate what a card was pointed at** - e.g. REQUIREMENTS CHANGE takes Work back off the feature
  with the most Work left, and THE DATE MOVES UP moves the deadline one week closer;
- **raise a cost you had planned around.**

A team that invested in **Adaptability** (§4) can spend tokens in phase 3 to cancel an Event. A
team that didn't, eats the week exactly as it planned it. That's what Adaptability is *for* -
the price of not having to take what reality throws at you.

Categories:
- **Management** - micromanagement, status meetings, reorganisation, new reporting requirements.
- **Customer** - requirement changes, new priorities, feedback.
- **People** - conflict, burnout, new members, people leaving.
- **Environment** - technical problems, external dependencies, unexpected opportunities, crises.

> **House rule for anyone adding cards:** the rest of the game speaks plainly - see the design
> guide's three-voice system. **Corporate jargon and buzzwords live only in Management-category
> Events.** That's the one place the world is allowed to talk like that *at* the team; nowhere
> else earns it.

### The Event deck - the 26 printed cards
The printed cards are the authority. "Extra" means the Torso loses 1 more on top of the
Everyone-loses-1; "immune" means that Torso loses nothing. Adapt is the printed Adaptability cost
(a Habit takes 1 off, minimum 0, so a cost-1 Event is free, §6.1); Hero is the Pressure Response that cancels it.

| Card | Category | Adapt | Hero | What it does | Torso |
|---|---|---|---|---|---|
| STATUS MEETING | Management | 3 | Own It | Remove one of the week's five cards. Only Autonomy characters lose 1 Motivation. | Autonomy −1 |
| BUDGET CUT | Management | 2 | Own It | Everyone −1 Motivation. | Autonomy extra, Hierarchy immune |
| REORGANISED | Management | 2 | Engage | The team loses 1 Shared Practice. Only Autonomy characters lose 1 Motivation. | Autonomy −1 |
| THE AUDIT | Management | 2 (1 if the plinth holds 1 feature or none) | none | One card this week must be a Workshop, or the team loses a card, 1 Trust and 1 Motivation. | Autonomy extra, Hierarchy immune |
| THE BIKESHED | Management | 1 | Own It | The easiest unbanked feature gets +1 Work; the hardest gets nothing this week. | Quality −1 |
| LEADS FROM BEHIND | Management | 1 | Speak Up | Everyone −1 Motivation except whoever has the highest Capital. | none |
| EVERYONE IS EQUAL | Management | 2 (1 if the plinth holds 1 feature or none) | none | No Hero, no Authorized Voice, no Capital gained this week. Everyone −1 Motivation. | Autonomy extra, Hierarchy immune |
| THE WOLF | Management | cannot be cancelled | none | The Wolf is the boss, the manager. Management targets the shepherd, the character with the most Capital, who stays on the team: the team steps up to shield them, or their Capital is erased (goes to 0) (below). | none |
| REQUIREMENTS CHANGE | Customer | 2 | Own It | The unbanked feature with the most Work left loses 1 Work it already has. | Quality −1 |
| NEGATIVE FEEDBACK | Customer | 3 | Analyze | One banked feature loses 2 Work and comes off the tower. | Quality −1 |
| SCOPE CREEP | Customer | 3 | Analyze | The unbanked feature closest to done gains +2 Work Cost. | Quality −1 |
| PRIORITY CHANGES | Customer | 2 | Analyze | Remove one card this week. | Quality −1 |
| THE DATE MOVES UP | Customer | none - say no | Speak Up | The deadline moves one week closer: move the week marker one box down, for good. **It is not in play in the last week: if you draw it then, discard it and draw a new Event** (in the last week there is no deadline left to move). Only a Speak Up Hero or Authorized Voice cancels it; tokens and Habits cannot. | Quality −1 |
| THE DASHBOARD | Customer | 3 | Analyze | Work only counts this week on a Low feature; Medium and High Work changes nothing. | Quality −1 |
| ALWAYS REACTING | Customer | 1 | Speak Up | The Adaptability pool loses 1 token. | Quality −1 |
| KNOWLEDGE HOARDING | People | 2 | Support | Remove all Teach cards this week. | Community −1 |
| BURNOUT WARNING | People | 2 | Support | Anyone on 1 Motivation leaves next week unless the team plays a Celebrate. | Community −1 |
| MORE HANDS | People | 2 | Engage | The feature with the most Work this week has that Work halved (round down). | none |
| THE TEAM SPLITS | People | 2 | Speak Up | Two characters may not take the same feature; the team loses 1 Trust; everyone −1 Motivation. | Community extra, Quality immune |
| A FLAT WEEK | People | 1 | Speak Up | Everyone −1 Motivation; a feature banked this week is no reason to Celebrate. | Community extra, Quality immune |
| EQUIPMENT OUTAGE | Environment | 3 | Support | Remove one Work card. Only Hierarchy characters lose 1 Motivation. | Hierarchy −1 |
| OLD FOUNDATIONS | Environment | 2 | Engage | The feature with the most Work already banked gains +2 Work Cost. | Hierarchy −1 |
| FALSE START | Environment | 2 | none | The first Work card this week produces nothing. | Hierarchy −1 |
| EVERYTHING AT ONCE | Environment | 3 | Speak Up | No feature may take more than 1 Work this week. Only Hierarchy characters lose 1 Motivation. | Hierarchy −1 |
| THE FIXED PART | Environment | 2 | Analyze | No Work card makes more than 2 Work this week, however good Capability and Shared Practice are, and counting Plan's bonus. | Hierarchy −1 |
| SHAKY GROUND | Environment | 3 | Engage | The team loses 1 Capability (the Ledger coin moves down one, permanently). | Hierarchy −1 |

**Counts:** 4 cost 1, 13 cost 2, 7 cost 3, and THE WOLF and THE DATE MOVES UP have no cost (average 2.1 over the 24 that
can be bought out). 22 cards have a Hero route and 4 do not (FALSE START, THE AUDIT,
EVERYONE IS EQUAL, THE WOLF). THE BIKESHED is a Management card that hits Quality, as
printed.

### Draft Event text (superseded - not the printed deck)
> The two drafts below were written before the deck was printed. **They are not the deck.** The
> table above is. Only EVERYONE IS EQUAL and THE WOLF in the second draft are current.

### Example event cards
> **ANOTHER STATUS MEETING** - remove one of this week's five cards. Everyone: −1
> Motivation, except Legs = **Engage**: −2 instead. (Forced synchronous social time costs
> more when your instinct is to solve things alone.)

> **BOSS MICROMANAGES** - everyone: −1 Motivation, except Torso = **Autonomy**: −2 instead
> (this goes against what they value), and Torso = **Hierarchy**: no Motivation loss
> (deferring to authority feels natural to them). If Trust is low: −1 additional Trust.

> **CUSTOMER CHANGES PRIORITY** - move the highest-priority feature; the team must spend an
> extra day aligning. If the Adaptability pool holds 4 or more tokens: skip the extra cost.

> **HERO MOMENT** - the team may take **Overtime** (§7) this week even though a Flex marker is
> already owed. The character still spends the Motivation, but the team never holds more than one
> marker, so the debt stays at one day. If this becomes a habit, the team is running on one
> person's unpaid hours.

> **KNOWLEDGE HOARDING** - a specialist won't share critical Knowledge; nobody else can use
> it. If Trust is 4 or more, the team may call this out.

> **RETIRED: NEW TEAM MEMBER.** Onboarding is no longer triggered by drawing a card - see
> §13's Replacement rule. This card slot now carries **REINFORCEMENTS ARRIVE** (Brooks's Law).

> **KEY SPECIALIST LEAVES** - remove one character. Any Knowledge only they knew is lost. If
> it had already been shared, nothing is lost.

### More draft Event text (superseded, except EVERYONE IS EQUAL and THE WOLF)

**Management**
> **REORGANISATION** - Roles get reshuffled. Treat two characters (players' choice) as newly
> re-onboarding (§12) - they haven't left, but they're now working under a different
> structure.

> **NEW REPORTING REQUIREMENT** - the team must spend a Workshop this week, or take −1
> Motivation (everyone) at the end of the week.

> **EXECUTIVE VISIT** - a Demo is expected within 2 days. If it doesn't happen: −1
> Motivation (everyone).

> **BUDGET CUT** - −1 Motivation (everyone), once. If Trust is 4 or more, the team may spend a
> Engagement day to turn this into no effect instead.

> **MANAGEMENT PRAISE** - if a feature was completed this week: +1 Motivation (everyone).
> Otherwise, nothing happens.

> **CORPORATE BUZZWORD BINGO** - leadership announces a new "strategic initiative" that
> changes nothing about the actual work. Everyone: −1 Motivation. If the team already banked
> a feature this week, ignore this card entirely - shipped work is the one thing a buzzword
> can't argue with.

> **A NEW AI INITIATIVE** - leadership wants "AI in the roadmap" by Friday. Spend a Plan day
> proving there is nothing sensible to automate yet, or take −1 Motivation (everyone) and add
> a new feature (Work Cost 2, Low complexity) nobody asked for.

> **MANDATORY FUN (OFFSITE)** - the team spends one of this week's five days at a "culture"
> offsite. Remove that card - nothing gets built on it - but everyone still gets **+1
> Motivation**; free catering and a day off the treadmill counts for something, even when it
> isn't real work.

> **PERFORMANCE REVIEW SEASON** - the team's next Reflect this week produces no Adaptability
> and no Shared Practice - the day goes to self-assessment forms instead of an actual
> after-action review. If no Reflect is played this week, ignore this card.

> **THE BARNUM EFFECT** - management circulates a "team personality profile," vague enough
> to fit anyone: **+1 Motivation** (everyone) - it feels personally true. It does **not**
> raise Trust, Capability, or Shared Practice: nobody actually learned anything about anybody,
> and feeling seen is not the same as being known.

> **SURPRISE AUDIT** - see `game/extensions/feature-quality-uncertainty/` (requires the
> feature Quality/Unclear extension - not in the base Event deck).

> **EVERYONE IS EQUAL** - *"No titles. No one to ask, so nobody does."* This week nobody may
> play a **Hero** or use **Authorized Voice** (not even against this card), and **nobody gains
> Capital**. Everyone: −1 Motivation, except Torso = **Autonomy**: −2 instead, and Torso =
> **Hierarchy**: no loss. Adaptability cost 2. *(Flattening everyone to the same level leaves no
> one who can speak for the team: the wolf's first move, and the priest's, is to tell the flock
> it is all sheep.)*

> **THE WOLF** - Management targets **the
> shepherd**: the character with the **most Capital** (a tie: the team names which of the tied).
> The shepherd is the target, and the only one it touches. **Nobody leaves
> the team: the shepherd stays. It is their Capital that is at stake.**
> **It cannot be cancelled** - no Adaptability, no Hero, no Authorized Voice, no Habit. At step 4
> the team chooses:
> - **Step up.** The team shields that character: they gain **+1 Capital** (max 5), and **every
>   character loses 1
>   Motivation** - they included. It is **not a Hero play**: no Hero tile, no Pressure Response,
>   no 3-Motivation gate. The one who resists is carried by everybody else, and everybody pays.
> - **Do not.** That character stays on the team but their **Capital is erased: it goes to 0** -
>   they cannot resist Management alone.
> If nobody has more than 0 Capital, nobody is worth taking: discard the card. *(The shepherd
> is the one who watches over the flock; the wolf's best move is to make the flock stop
> noticing it needs one. Whoever steps up is spending the team's Motivation to keep its
> shepherd - and so the team feels what that is worth.)*

**Customer**
> **UNCLEAR REQUIREMENT** - see `game/extensions/feature-quality-uncertainty/` (requires the
> feature Quality/Unclear extension - not in the base Event deck).

> **NEGATIVE FEEDBACK** - pick a completed feature: it loses 2 progress (rework).

> **SCOPE CREEP** - add a new feature to the project (Work Cost 2, Low complexity).

> **EARLY DELIVERY REQUEST** - name one incomplete feature. If it's finished 3+ days before
> Day 35: +1 Motivation (everyone). No penalty if not.

> **CUSTOMER CHAMPION LEAVES** - the team's best point of contact is gone. Workshop actions
> cost +1 day until the team spends a Reflect to rebuild the relationship.

> **ALWAYS REACTING** - the team stops planning ahead and only reacts; deadlines slip
> sideways: the team **loses 1 Adaptability token** from the pool. Quality: also
> lose 1 Motivation. *(Closes the gap where Adaptability had no way down at all.)*

**Team**
> **CONFLICT** - name two characters with clashing Values (Torso): −1 Trust each, unless the
> team spends an Engagement day this week.

> **BURNOUT WARNING** - a character at Motivation 1 quits at the end of next week unless the
> team plays a Celebrate.

> **OUT SICK** - one character is unavailable for 2 working days (still on the team, no
> actions, no Motivation change).

> **SOMETHING TO MARK** - the next Celebrate this week also gives **+1 Trust**. Marking a win
> together is how a team learns it is one.

> **MENTORSHIP OPPORTUNITY** - any Learn actions this week also count as Engagement (+Trust
> on top of the normal Learn effect).

**Environment**
> **TECH DEBT SURFACES** - pick a completed feature: it needs 1 more Work to actually be done.

> **TOOLING OUTAGE** - every Work card played this week produces 1 less output.

> **EXTERNAL DEPENDENCY DELAYED** - pick a feature: it can't progress until the team spends
> a Plan or Workshop day resolving the dependency.

> **UNEXPECTED OPPORTUNITY** - if the team already laid a Plan card this week, gain +1
> free Work on any one feature.

> **INDUSTRY CRISIS** - if the Adaptability pool holds fewer than 3 tokens: lose progress equal to 1 day's Work (the team's
> distracted). If it holds 3 or more: no effect.

> **SHAKY GROUND** - a demo crashed in front of the customer: the team **loses 1 Capability**
> (move the Ledger coin down one, permanent, not a one-week penalty). Hierarchy: also lose 1
> Motivation. *(Closes the gap where Capability had no way down at all.)*

The printed deck is 26 cards. New cards come from playtesting; prioritize People and Customer
cards, since those interact most directly with Habitus and Capital (§5.1).

## 12. Onboarding
A new character brings new Skills, Knowledge, Habitus, and Motivation - but doesn't
automatically understand how the team works. The team has to spend time onboarding them:
explaining context, teaching procedures, sharing knowledge, pairing them with someone,
building relationships.

**No onboarding penalty.** The Onboarding card costs the day, and the quit already cost Team
Score and Motivation (§13). The new character joins at once, works like anyone else, and starts at
Capital 0 like everyone. Engagement is a team card: only Demo has individual effects and rules.

## 13. Leaving the Team
- **Quit** - happens when a character's Motivation tokens hit 0 (§5), checked once a week at
  step 7 of the week, Motivation (§6.1). *(Extension: `game/extensions/saboteur/` - the character turns
  Saboteur and stays at the table instead of leaving.)*
- **Fired** - under real organisational pressure, management may remove the character with
  the lowest current contribution, if the project is far enough behind schedule. This should
  be a **dangerous** mechanism - it can start a negative spiral.

### Replacement - deliberately expensive
No like-for-like swap. Whenever a character quits or is fired:
- **The team pays:** Team Score −40, and **everyone still in the team loses 1 Motivation** (§6.1, §16).
- **The seat sits empty until the team lays the Onboarding card** (§7). Nobody plays an empty
  seat, so the plan runs one character short.
- **Onboarding costs a day.** When the team lays it, a new character joins at once with a fresh
  Habitus, Skills, Knowledge and **Motivation 3**. No shortcut, no buy-out. One card, so one replacement a week.
- **All of this is printed on the Onboarding card**, so a table never has to look it up.

This is now the **only** way Onboarding gets triggered - the old **NEW TEAM MEMBER** Event
card is retired. It used to depend on a random draw, which meant a whole subsystem could go
unseen in a short game (see [playability-assessment.md](../docs/playability-assessment.md),
M7). Now it's guaranteed, and it costs more than it used to: a day on top of the usual
onboarding tax, because losing someone should hurt more than the Motivation math alone says
it does. See [Designer's Notes](../docs/04-designers-notes.md) - this is also where **Brooks's
Law** gets a mechanic back, via the Event that took NEW TEAM MEMBER's card slot.

## 14. Sustainable Performance - two paths
- **Path A - Hero Team:** work extremely hard, invest almost nothing in learning,
  reflection, rest, or coordination. Short-term: great output. Long-term: Motivation falls,
  Trust falls, the team gets fragile, people may leave.
- **Path B - Sustainable High Performance:** invest in capability, shared practice, trust,
  adaptability, motivation. Short-term: less direct output. Long-term: higher, more
  sustainable productivity.

## 15. Resilience
The key hidden question: *what happens when something goes wrong?* A resilient team survives
someone leaving, changing requirements, unexpected problems, pressure, or failure. A fragile
team falls apart when its key person or process gets disrupted.

## 16. End of Project & Victory Conditions
At the end of Week 7 / Day 35, first check whether the project was delivered, then work out
a **Team Score** to see *how* the team got there. **Count the Tower, then turn THE PROJECT over: its
reverse is the final tally** (the same face you set up with), with every term below and the four
results printed on it:

**Team Score** = (features placed on the Tower × 12) + (sum of the three Ledger tracks plus the
adapt tokens still in the Adaptability pool,
max 21) + (sum of every remaining character's Motivation tokens) + (**12 × Habits the team holds**, max 5) − (40 × characters who quit
or were fired) − (2 × **unrepaid Flex markers**, §7) − (5 × **Ledger tracks that finish in the low band**, a switched-off Activity the team never fixed).

**If any required feature is not delivered, the Team Score is 0. The Team Score is never below 0**, however many quit.

> **Note for player counts other than 5:** the Motivation term scales with the number of
> characters, so the two thresholds below have to as well. Use **(5 × number of starting
> characters) + 75** and **(5 × number of starting characters) + 135** - which is 95 and 155 at four
> players, 100 and 160 at five. Everything else in the game is player-count
> independent (§6.0); this is the one place it isn't, and it needs a playtest before it's
> trusted.

- **Project Failure** - not enough features delivered (the Tower is short of what was
  required). The team loses, no matter the Team Score (which is 0).
- **Heroic Success** - all required features delivered, but Team Score **under the lower
  threshold** (5 × characters + 75). The project succeeded; the team didn't.
- **Sustainable Performance** - all required features delivered and Team Score **from the lower
  threshold up to just under the upper one**.
- **Sustainable High Performance** *(the ideal outcome)* - all required features delivered
  **and** Team Score **at or above the upper threshold** (5 × characters + 135).

Both thresholds are set by hand from the latest balance runs. The lower line (100 at five players) is a score a team that holds together reaches most of the time, so Heroic Success means a team that shipped but did not look after itself; the upper line (160 at five players) is a little under what the best-play (simulator-searched) games that finish reach. Balanced and invested play finish about half of the time. Habits are worth
10 each, so a team that holds all five scores 50 more than one that holds none. Playtest and
adjust once real scores come in - in particular, check that −2 per unrepaid Flex marker is *just*
worse than the day it bought. If teams routinely crunch week 7 and never look back, raise it.

## 17. Replayability
Variety should come from: the Project card chosen (§20), different Habitus builds, different
Skills, different Knowledge, Event draws, player decisions, staff changes, and different paths
the team takes as it develops. No game should have one obvious best sequence of moves.

## 18. Habits
A **Habit** is something the team has become, not something it currently has. Each one requires
deliberately investing in a Team State track - spending real days on the Activity that grows it,
not just stumbling into it - and each pays off exactly when **shit happens**: it makes a whole
category of Event permanently less painful, for good, even if the track later drops back down.

### One coin, two jobs
Each of the three Ledger tracks has **one coin**. Walk it along the six wells as the track moves. When
it reaches the ringed well, **turn it over** - the reverse face is the Habit. **Team Reflexivity
is the exception:** Adaptability is a pool of tokens, not a track, so it has no row on THE TEAM and
its coin is not walked. It sits in the HABIT lane beside the pool on SHIT HAPPENS, with three token
wells (small boxes, one per symbol, each holding one token), and is earned by Reflect (the table below).

The coin can walk back down afterwards. **It never turns back over.** That single physical act
carries the whole rule: the track is what you have *now*, the face is what you have *become*,
and becoming is permanent. A team that pushed hard early and acquired Psychological Safety
keeps it for the rest of the game even if Trust falls back to 2 - the investment already
changed them.

That's also why they're called Habits rather than achievements or bonuses. In Bourdieu's terms
a habitus is a *durable acquired disposition* - it doesn't evaporate because you had a bad
week. See [../docs/habitus-model.md](../docs/habitus-model.md).

Starting with 5, and all of them are **team** habits, not individual ones. Each is acquired by
the group's investment, even when the trigger is one character crossing a threshold, and each
benefit is available to the whole team.

Each Habit is a **named construct from the literature**, not a badge invented for the game. The
board prints the source under the name, because the whole point is that these are findings.

| Habit | Source | Acquired at | Permanent effect on Events |
|---|---|---|---|
| **Psychological Safety** | Edmondson 1999 | Trust reaches 4 (through deliberate Engagement spending). | Every **People**-category Event costs **1 less** Adaptability to cancel (minimum 0: a cost-1 Event is free). |
| **Who Knows What** | Wegner 1986; Lewis 2003 - *transactive memory* | Capability reaches 4 (through deliberate Learn spending). | Every **Environment**-category Event costs **1 less** Adaptability (minimum 0: a cost-1 Event is free). |
| **Shared Repertoire** | Lave & Wenger 1991; Wenger 1998 | Shared Practice reaches 4 (through deliberate Reflect/Engagement spending). | Every **Management**-category Event costs **1 less** Adaptability (minimum 0: a cost-1 Event is free). |
| **Team Reflexivity** | West 1996 | **Three wells filled, one per object of reflection.** When a Reflect resolves, **if last week gave it evidence for a well the team fills that HABIT well, and the token still goes to the pool**: **◎ OBJECTIVES** (the target on the well) - a feature was banked; **↝ STRATEGY** (the route) - the team adapted to 2 Events; **↻ PROCESS** (the cycle) - an Event cost the team Trust, Capability or Shared Practice, or a Hero or an Adaptability token was played. The team also **names one thing it will do differently next week** (a card it will lay, a rule it will follow). A well takes one token. When all three are filled the coin turns over, once, and the tokens go back to the supply. | Every **Customer**-category Event costs **1 less** Adaptability (minimum 0: a cost-1 Event is free). |
| **Authorized Voice** | Bourdieu 1991, *Language and Symbolic Power* | Standing reaches 4 - any one character's Capital (§5.1). | Once per week, any one character may **cancel one Customer Event completely** (People, Environment and Management Events are not covered; Management costs Capital, §6.1). *(Extension: `game/extensions/performance-review/` restores a second use, Collective Bargaining, as an alternative.)* |

**Why these names.** *Who Knows What* is Wegner's transactive memory: a group that knows who
holds which expertise, which is exactly what a Knowledge reaching three holders produces. It
replaces "Full Capability," which was consultancy vocabulary describing nothing. *Team
Reflexivity* is West's finding that teams which overtly reflect on their objectives and
processes, and change them, outperform teams that don't - which is what a Reflect with real
evidence does, and why the Habit is paid for in Reflect tokens that never reach the pool. It
replaces "Battle-Tested," which was folklore. *Authorized Voice*
is Bourdieu's authorized speaker: an utterance carries force because of the position of the
person making it, not its content - which is why the Demo gate is relative to the team average.

v0.1 ships 5. Add more once these are playtested and clearly working - record which ones got
acquired, and when, in the session's [playtest log entry](../playtests/README.md).

## 18.1 Combos (from week 3)
Combos open in week 3: pairs that were always available individually, now worth more
together. A pair only becomes possible once both halves are open (Celebrate and Engagement from week 1; the Need, Demo, Reflect, the Workshop and the Hero from week 3), so every pair below is a week 3 pair.

**A Combo is two named triggers landing in the same week.** Check for Combos at close-the-week,
alongside Motivation (§6.1 step 7). **Maximum one Combo per team per week** - if more than one
pair is satisfied, the team names which one counts. No stacking, no hidden bookkeeping.

| Combo | Trigger (same week) | Reward |
|---|---|---|
| **Demo + Celebrate** | Both played | +1 Trust |
| **Engagement + Workshop** | Both played | +1 Capital to one named character |
| **Hero + Celebrate** | A character spends their Hero to cancel an Event, and the team plays Celebrate | +1 Motivation to everyone |
| **Cancel an Event with Adaptability + Workshop** | Both happen | +1 Adaptability |
| **Need met + Celebrate** | A character's Need is satisfied (§5, from week 3) and the team plays Celebrate | +1 Motivation to that character, on top of the normal Need bonus |

**Why not a Habit-flip combo too.** The moment a Habit is acquired already pays +1 Capital via
Vindication (§ "Motivation depends on habitus") - a Combo reward on the same trigger would pay
the same event twice. Combos reward *pairing* two things that are each already worthwhile; they
don't duplicate a payout that already exists.

Nothing here needs a new component - check the pairs at close-the-week the same way you already
check Motivation and the Ledger.

## 19. Prototype scope (v0.1)
3-6 players · 6 features · 22 total Work · 7 weeks × 5 team-days = **35 days** · 3 Ledger
tracks + an Adaptability pool · Motivation starts at 3 · 5-part Habitus build · ~30 Event cards · ~8-10 skills · a
simple individual/shared Knowledge system · 6 Project cards (§20). Keep components ugly at
first (index cards, cubes, sticky notes) - see
[../components/README.md](../components/README.md).

## 20. Project cards
**Every project uses the identical slot structure below** - same Work Costs, same Complexity,
same dependencies - so no project is harder than another and none of them need balancing. Only
the names change.

| Slot | Work Cost | Complexity | Depends on | Narrative role |
|---|---|---|---|---|
| **A** | 3 | Low | - | Independent side piece |
| **B** | 5 | Medium | - | Foundation |
| **C** | 5 | Medium | - | Foundation |
| **D** | 4 | High | **B** | Built on top of B |
| **E** | 3 | Low | - | The bit nobody wants to do |
| **F** | 2 | High | **C** | Built on top of C |

**22 Work in total**, of which 6 sits behind a gate (§3.2).

Six sectors are printed on sheet 9. The dependency in each is **causal, not arbitrary** - a
team should be able to say *why* D can't start, without looking anything up. Healthcare,
Finance, Retail, Construction and Events are played straight; **Software is the
tongue-in-cheek one** - the classic software engagement, where the customer hands over a
spreadsheet and cannot explain what it does.

### I - Patient Portal (Healthcare)
> A: Appointment reminders *(3, Low)* · **B: Patient login** *(5, Med)* · **C: Medical records
> API** *(5, Med)* · D: Referral network SSO *(4, High, needs B)* · E: Consent form capture
> *(3, Low)* · F: Billing history *(2, High, needs C)*
>
> **Why the gates hold:** you cannot federate identity out to a referring practice before you
> own identity yourself. And billing history is a *view over* the records API - without it
> there is literally nothing to bill against.

### II - Loan Platform (Finance)
> A: Branch locator *(3, Low)* · **B: Account ledger** *(5, Med)* · **C: Application intake**
> *(5, Med)* · D: Real-time balance sync *(4, High, needs B)* · E: Statement PDFs *(3, Low)* ·
> F: Credit scoring *(2, High, needs C)*
>
> **Why the gates hold:** sync compares live activity against the ledger - with no ledger there
> is nothing to reconcile against. And a credit score is computed *from* the application data,
> so until applications arrive there is nothing to score.

### III - The Excel Workflow (Software - played for the joke)
> A: Turn the screenshot into a spec *(3, Low)* · **B: Reverse-engineer the macros** *(5, Med)*
> · **C: Guess the data model** *(5, Med)* · D: Automate "the button that fixes it" *(4, High,
> needs B)* · E: Rename all the tabs *(3, Low)* · F: Reconcile three "final" sheets *(2, High,
> needs C)*
>
> **Why the gates hold:** you cannot automate a button whose behaviour nobody has reverse-
> engineered yet - least of all the customer, who only knows it "fixes it." And reconciling the
> final, final-v2, and final-v2-ACTUALLY-final sheets needs a data model to reconcile them
> *against* - one the customer never wrote down, because in their head there was only ever one
> version. **The customer isn't being difficult. They genuinely do not know what they're
> asking for**, and the whole project is downstream of that.

### IV - The Mobile App (Retail)
> A: App store listing *(3, Low)* · **B: Offline sync engine** *(5, Med)* · **C: Push
> notification service** *(5, Med)* · D: Sync conflict resolution *(4, High, needs B)* ·
> E: Accessibility pass *(3, Low)* · F: Rich notification actions *(2, High, needs C)*
>
> **Why the gates hold:** you can't resolve a conflict in data that doesn't sync offline yet -
> conflict resolution needs the sync engine to exist first. And a rich notification is still
> just a notification: there's no delivery service to decorate until it exists.

### V - Home Renovation (Construction)
> A: Permit application *(3, Low)* · **B: Framing and foundation** *(5, Med)* · **C: Plumbing
> and electrical rough-in** *(5, Med)* · D: Drywall and interior finishing *(4, High, needs B)*
> · E: Landscaping *(3, Low)* · F: Fixture installation *(2, High, needs C)*
>
> **Why the gates hold:** you can't hang drywall on a frame that doesn't exist yet - the finish
> work needs the frame to attach to. And you can't install a sink or a light switch before the
> pipe or wire behind that wall has actually been roughed in.

### VI - The Wedding (Events)
> A: Guest list and invitations *(3, Low)* · **B: Venue booking** *(5, Med)* · **C: Catering
> contract** *(5, Med)* · D: Seating chart and table layout *(4, High, needs B)* · E: Music
> playlist *(3, Low)* · F: Final headcount and catering order *(2, High, needs C)*
>
> **Why the gates hold:** you can't lay out tables for a floor plan you don't have yet - the
> seating chart needs the venue. And the final catering order is a number derived from the
> signed contract; there's nothing to finalize until the contract exists.

### Why this isn't just decoration
It has no mechanical effect and it shouldn't have one - that's what keeps the projects
swappable and unbalanceable. But it does three things that matter:

1. **Dependencies stop being a lookup.** *"We can't do the backfill until the schema lands"* is
   a sentence a team reasons with. *"D depends on B"* is a table you check.
2. **Events land as stories.** REQUIREMENTS CHANGE on *the reporting module* is a moment.
   REQUIREMENTS CHANGE on *Feature C* is admin.
3. **It gives Knowledge something to be about.** §8's individual Knowledge is currently
   abstract - *"Anna knows customer requirement pattern A."* With a project on the table it
   becomes *"Anna has worked with this payment provider before,"* which the team can actually
   reason about when deciding whether to spend one of five precious days teaching it to
   someone else.

Write the chosen project's feature names straight onto the six feature cards. Everything else
in the rules keeps referring to A - F.

## Appendix
The thinking behind the game - Bourdieu, Vygotsky, Wenger & Lave, Edmondson, Brooks, West,
Foucault, Elias, Marx, and where each one does and doesn't land on these mechanics - moved to
its own document: **[Designer's Notes](../docs/04-designers-notes.md)** (Level 4 of the
[reading order](../README.md#reading-order)). Nothing in it changes a rule.

