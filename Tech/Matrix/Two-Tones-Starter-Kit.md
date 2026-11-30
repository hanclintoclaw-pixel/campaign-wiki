---
title: "Two-Tone's Starter Kit — A Work-Along Story"
type: tech-note
visibility: player-safe
status: active
canon_status: rules-derived exemplar
confidence: high
parent_page: Tech/Matrix/README.md
updated: 2026-11-30
reviewed_by: openai/gpt-6.1-sol (two-pass rules, arithmetic and editorial review, 2026-11-30)
aliases:
  - two-tone
  - tommy two-tone
  - pikachew
  - starter kit
  - work along story
  - utility writing story
  - writing utilities example
  - decker apprentice story
tags: [matrix, decking, sr3, fiction, player-handout, programming, utilities]
sources:
  - "The Matrix, FanPro 7909: utility entries and multipliers pp. 70-71; Programming pp. 76-81 (test, ratings, size, plan, tools, task period, source/object code); Program Planning, Programming Suite and Programming Modifiers tables p. 79; Buying Programs / Verifying Software Contents p. 94; worms pp. 92-94; trace IC location cycle pp. 104-106; low-end cyberterminal and Program Prices tables pp. 167-168."
  - "Shadowrun, Third Edition (core rulebook): Hacking Pool p. 44; Complementary Skills p. 97; Active/Storage Memory, stock cyberdecks and Hacking Pool p. 207; cyberterminal (tortoise) rules pp. 207-208; Utilities and utility varieties p. 220; Program Size Table p. 223."
  - "GM direction, Cindy GM Interaction Thread 3, 2026-11-30 (work-along fiction commissioned to show players what writing utilities looks like, with the player's rolls and choices shown alongside the narrative)."
generated_by: dgx-spark/local-inference-lab/Qwen3.8-Flash-Next-NVFP4
generated_at: 2026-11-30
---

*What this is:* a work-along story. Tommy Two-Tone is a working decker who writes software; Pikachew is a kid who wants to be one. The characters, the shop and everything that happens are invented for this handout — the rules are not. Every multiplier, formula, price and target number below comes from a printed SR3 page, cited in the brackets after each paragraph; the *dice results* are illustrative outcomes, not printed evidence. Those brackets are what the players at the table would be writing down: the choices they'd make, the pools they'd build, the rolls they'd actually get.

Two sister pages do the deep work if you want the whole system: [Writing Utilities](Writing-Utilities.md) (the step-by-step rules) and [Matrix Service Providers and Matrix Speeds](MSPs-and-Matrix-Speeds.md) (jackpoints, MSPs, and why your connection is the slowest link).

## Two-Tone's Starter Kit

The kid showed up at two in the morning carrying a box like it might be full of eggs. CMT Comet, low end: MPCP-2, 100 Mp of active memory, 200 Mp of storage, I/O speed 50, two thousand nuyen, and a cold ASIST interface. Everything about it said *first*. (*The Matrix* p. 167, low-end cyberterminals.)

Tommy did not look up from his third screen. "What's your MPCP."

"Two."

"What are you running it through."

"My aunt's telecom."

"And what's the job."

The kid thought about that for a long ten seconds, which Tommy counted as the first good thing about him. "I don't know yet," Pikachew said. "That's kind of the problem."

"Then that's what we're buying." Tommy pulled a paper across the bench and a stylus out of a mug. A cyberterminal is what deckers call a tortoise, and a tortoise takes a rating off every program you run on it, because it has no finesse. It also can't take Response Increase and its MPCP tops out at 4 — and it will not kill you at the keyboard, which is the only reason shell-users live long enough to become deckers. So Tommy wrote every rating one number higher than the number the kid would actually get, and said so out loud while he did it. (Core pp. 207-208: programs on a cyberterminal have their ratings reduced by 1, MPCP caps at 4, no Response Increase, immune to black IC and dumpshock. Writing ceiling, *The Matrix* p. 76.)

"Six utilities," he said. "Ninety-four megapulses. Your active memory is a hundred, so you can have the whole rack up at once and still have six megapulses of headroom — and everything you own lives in your storage too, loaded or not, which leaves you about a hundred and six for tonight's loot. Transfers run at your I/O speed, fifty megapulses a combat turn, and if the jackpoint is slower than you are, it's the jackpoint, not you." (*The Matrix* p. 76 for size; core p. 207 for active memory limiting the megapulses of utilities you can run, storage holding all of them, and I/O speed in Mp per combat turn; the slowest-link rule, *The Matrix* p. 35.)

"Six of those cost what?" the kid asked.

"Nine thousand four hundred, if you trust the guy selling them. Ratings one through three go for size times a hundred nuyen." Tommy tapped the paper. "You can shave a quarter off that for object code with no source — and then you can never copy it, upgrade it, or modify it. You can still verify it before you run it: basic verification requires Computer (Programming) against target number 4 on a machine big enough to hold it, and detailed analysis also requires a TN 4 test, with a base time of five minutes a megapulse. That's the test that finds the option somebody else left in there, or the dataworm phoning home." The kid did the arithmetic on a tortoise that eats a rating, and stopped asking about price. (*The Matrix* p. 168 for the price table, p. 94 for buying and verifying, pp. 92-94 for worms.)

## What he wrote, and what it cost him

Tommy's own build set the ceiling on every line on that paper: Computer (Programming) 5, so nothing could be written above rating 5 unmodified, and no suite could hand him more complementary dice than his own skill. He had Operational Utility Design 5 for plans, Data Brokerage 4, and a Rating-4 programming suite of his own devising — which is itself a program, 240 Mp at multiplier 15, and it sits in memory while you work. His shop box had 500 Mp active and storage, comfortably double anything on the list. (Program ratings and suite caps, *The Matrix* pp. 76, 78-79. The Data Brokerage is not decoration: a character who writes his own evaluate utility cannot write it at a rating higher than his Data Brokerage skill, p. 71.)

One thing about the dice before the story gets rolling. The suite does not just add dice to your roll. Complementary dice are their own roll, against the same target number, and **every two successes on them count as one extra success** on the main test — and if the main test scores nothing, the complement's successes are worth nothing at all. So every bracket below gives you both halves. (Core p. 97. *The Matrix* p. 79's example says the programmer "rolls 6 dice plus 5 complementary dice," which some tables read as one pool; check which way your GM runs it.)

He started with the cheap one to warm up, because the smallest job in the system still charges you a day.

**browse-2.** Four megapulses, base time four days. He skipped the plan on it, and told the kid why. (Browse is multiplier 1 — core p. 220 — so 2² × 1 = 4 Mp, and the base time equals the size in days, *The Matrix* pp. 76-78. Skipping a plan costs **+2** on the test; his machine's double memory is **−2**; the two cancel, leaving the rating itself, target number 2. Five Programming dice → 3 successes. Four suite dice at the same target number → 2 successes = +1. **Four successes**, 4 ÷ 4 = exactly **one day**. A browse plan would take two hours and 0 Mp, but could not lower this test below its existing target number of 2, so Tommy skipped it. Knowing when *not* to plan is part of the work.)

Then the ones that mattered, every one written a rating high to beat the tortoise's tax.

**encrypt-3.** Nine megapulses, base time nine days, and the first real plan of the job. (Encrypt is multiplier 1, *The Matrix* p. 70: 3² × 1 = 9 Mp. Plan: Operational Utility Design 5 against target number 4 — the Program Planning Table gives **+0** at rating 1-4, and no options means no +1 — three successes, so **−3** on the programming test. The plan cost three hours, (rating 3, no options) × multiplier 1, and rounded down to **0 Mp** of memory, since a plan occupies size ÷ 10 (p. 78). Test: 3 − 3 − 2 = −2, and target numbers bottom out at **2** (p. 79). Five Programming dice → 3 successes; four suite dice → 2 successes = +1; **four successes**, 9 ÷ 4 = **2.25 days**.)

"Heat goes up," Tommy told the kid, sliding a chip across the bench, "and you're holding something somebody wants. Encrypt the file and encrypt the account you opened to get it. Two different target numbers, and your encrypt runs at rating two on that tortoise, so two points off both of them." (Encrypt covers Encrypt Access, Encrypt File and Encrypt Slave, *The Matrix* p. 70; the tortoise's −1, core p. 208.)

**deception-3.** Eighteen megapulses, base time eighteen days, and the line the kid would use more than anything else on the paper. (Deception is multiplier 2 — core p. 220 — so 3² × 2 = 18 Mp. Plan: two successes, −2, so the test sits at 3 − 2 − 2 = −1, raised to the minimum of 2. The plan took six hours and 1 Mp. Five Programming dice → 4 successes; suite → 2 = +1; **five successes**, 18 ÷ 5 = **3.6 days**.)

"Every door you walk through is a Logon," Tommy said. "Host, grid, both. Every time you sit still doing nothing while your ground team opens a physical door, that's a Null Operation and the host is rolling against you while you wait. Deception isn't a luxury. It's the difference between a run and a headline." (Deception covers Logon to LTG/RTG/Host, Graceful Logoff and Null Operation, core p. 220.)

**evaluate-3.** Eighteen megapulses, base time eighteen days, and the reason Tommy's Data Brokerage had to be at least 3. (Evaluate is multiplier 2, *The Matrix* p. 70: 3² × 2 = 18 Mp. Evaluate is the one utility with a second ceiling on top of the usual one: its written rating cannot exceed either Computer (Programming) or Data Brokerage — p. 71. Plan: two successes, six hours, 1 Mp. Test at 3 − 2 − 2 = −1, raised to 2: five Programming dice → 3 successes; suite → 2 = +1; **four successes**, 18 ÷ 4 = **4.5 days**.)

"That one rots," Tommy said. "Once a month, or after every run, the gamemaster rolls one-d-six plus two against it and knocks that much rating off, because what was worth finding last month isn't worth finding this month. Which is why you're getting the source. You keep your ear to the street and rewrite the parameters yourself — and that upkeep roll uses Data Brokerage instead of Programming, so get it, or get somebody who has it. Some GMs will let you burn a karma point per rating instead." (Degradation, the Data Brokerage upkeep substitution and the karma option, *The Matrix* p. 70; source versus object code pp. 80-81, core p. 220.)

**purge-3.** Eighteen megapulses, and the one job that took his pride. (Purge is multiplier 2, *The Matrix* p. 71: 3² × 2 = 18 Mp. First attempt: the plan came back with three successes, so both halves of the test ran at the floor target number of 2 — and the Programming test came up **empty**. The suite rolled three successes on its own and every one of them was worthless, because complementary successes only count if the main test scored at least one (core p. 97). Then the failure rule, the cruel one: the gamemaster rolls 2D6 and divides the base time by the result to get how many days you burn before you discover the design is flawed and has to be remade — 18 ÷ 7 = 2.57, rounded up, **three days gone**. Three days into the first attempt, Tommy discovered the design was flawed and started again; the book keeps the programmer in the dark until that interval burns (p. 79). Second attempt: new plan, two successes; three Programming successes plus two suite successes for +1 = **four successes**, 18 ÷ 4 = **4.5 days**. One worm-killer, **7.5 days**, three of them pure loss.)

"Dataworms log every jackpoint, host, account, passcode and file you touch, and then they quietly call home with the list," Tommy said. "Crashworms sit in a utility waiting for you to switch it on. Unless you're running crashguard — which is an optional rule, so that's your GM's call — you want the tool that drops the target number when you're ripping them out of your MPCP." (Worms and what purge does, *The Matrix* pp. 92-94 and p. 71; options p. 83.)

**cam0-3.** Twenty-seven megapulses, base time twenty-seven days, and the last line on the paper. (Cam0 is multiplier 3, *The Matrix* p. 70: 3² × 3 = 27 Mp. Plan: two successes, nine hours — rating 3 × multiplier 3 — and 2 Mp. Test at 3 − 2 − 2 = −1, raised to 2: four Programming successes plus two suite successes for +1 = **five successes**, 27 ÷ 5 = **5.4 days**.)

"And before you ask what it *does*." Tommy finally turned around. "Trace ice has two cycles. Hunt, then location. Location is ten, plus your jackpoint's trace modifier, plus your cam0 rating, divided by the net successes the trace got on the attack that locked you, rounded down, in full combat turns. On your aunt's telecom, legal hook, that's minus two. Your cam0 runs at effective two on that box. So against a trace that locked you with three net successes: ten turns divided by three. **Three turns.** It buys time. Don't spend it sightseeing." (Trace IC location cycle, *The Matrix* pp. 104-106, including the book's own worked example with a cam0-4; jackpoint trace modifiers pp. 32-34.)

Twenty-four and a quarter days of coding, on top of thirty-six hours of planning — four and a half eight-hour days, which the book bills separately and never folds into the task period. Plan time is (rating + 1 per option) × the size multiplier. Rounding the task period up to whole days is not printed; the only place the book explicitly rounds that division up is the failure roll. Ask your GM which way the table counts, and expect the answer to move your calendar by a few days. (*The Matrix* pp. 78-79.)

## The night it paid for itself

The kid's first real run was Tommy's job, on a legal line, on a host with a trace program in it, because Tommy was not sentimental about training wheels. Pikachew's Hacking Pool was two dice — Intelligence 4 plus the tortoise's MPCP 2, six, divided by three — and he'd already learned the two things about those dice that keep a beginner honest: they go on System Tests, maneuvers, attacks and defenses, and they do **not** go on the programming test, which is its own rule with its own dice. (Core p. 44 and p. 207 for the formula and the general use; *The Matrix* p. 79 for programming specifically — where a task pool may be used, if your GM runs task pools at all.)

He found the paydata, thinned out by an evaluate utility three weeks past its parameters, which was honest work and about four hundred nuyen's worth of maintenance schedules and a name. He tripped the trace on the way out. The location cycle came up at three turns, he wasted one of them re-rolling a logon he botched, and he logged off with two turns to spare and his brain intact — the tortoise protected him from black IC and dumpshock, though never from being traced.

Tommy's price was fifteen hundred nuyen and six weeks of honest work in the shop, less than a sixth of what the same rack would have cost on a shelf. The blank 100 Mp optical chip was 500¥ of that, at five nuyen a megapulse; his software, his labor and the cooking arrangement were his own deal, not a printed package price. (Program Prices Table, *The Matrix* p. 168 — ratings 1-3 run size × 100¥, and that price already includes source; object-only is 25 percent off, and code burned onto an OCC adds 10 percent, p. 94; optical memory chips at 5¥ per Mp, p. 168; the cook is a Cook Test, pp. 80-81.)

"This is the part where I tell you the deck thing," Tommy said. "Your MPCP is two. Nothing runs on it above rating two, no matter what the chip in the box says, and that ceiling plus the tortoise tax is why everything except browse is written at three; browse is written at two. The first real number in your life is fourteen thousand, which is an Allegiance Sigma — MPCP-3, 200 Mp active, hardening 1, I/O 100. Until you've got it you're a tourist, and being a tourist is *safe*. A deck is a gun you wear into somebody else's building. When you buy one, the first thing you'll want is masking, and masking is restricted gear — usually illegal, Legality 2-4 on the shelf — and it's the thing that separates a decker from a keypuncher. Decide who you're being before you buy it, not after." (*The Matrix* pp. 58-59 for the MPCP cap and p. 21 for masking; core p. 207 for the deck table; core pp. 207-208 for the tortoise's immunity.)

The kid was at the door when he asked the last question. "Why two-tone?"

Tommy looked at the suit — charcoal one side of the lapel, tan the other, a story he'd told four hundred times and never once honestly. He looked at his deck instead, with two utilities loaded and a whole rack of free megapulses above them.

"Because two is what I run," he said. "Never three. Keeps room for whatever the night turns into." He paused. "There's no rule that says two. The only real limit is your active memory. That's the point of the habit." (Core p. 207: active memory caps the megapulses of utilities you can run at once. Two is a habit, not a rule — worth saying out loud, because new deckers keep inventing limits the books never printed.)

## What Pikachew walked out with

| Utility | Written at | Multiplier | Size (Mp) | Base time | Runs on the Comet at | Tommy's coding | Street price (object + source) | What it's for |
|---|---|---|---|---|---|---|---|---|
| browse | 2 | 1 | 4 | 4 days | rating 1 | 1 day | 400¥ | Locate File, Locate Access Node, Locate Slave (core p. 220) |
| encrypt | 3 | 1 | 9 | 9 days | rating 2 | 2.25 days | 900¥ | Encrypt Access / File / Slave (*The Matrix* p. 70) |
| deception | 3 | 2 | 18 | 18 days | rating 2 | 3.6 days | 1,800¥ | Logon to LTG/RTG/Host, Graceful Logoff, Null Operation (core p. 220) |
| evaluate | 3 | 2 | 18 | 18 days | rating 2 | 4.5 days | 1,800¥ | Locate Paydata; rots without source-code upkeep (*The Matrix* p. 70) |
| purge | 3 | 2 | 18 | 18 days | rating 2 | 3 days lost + 4.5 days | 1,800¥ | Disinfect; worms off files, programs and MPCPs (*The Matrix* p. 71) |
| cam0 | 3 | 3 | 27 | 27 days | rating 2 | 5.4 days | 2,700¥ | Delays trace IC's location cycle (*The Matrix* pp. 70, 104-106) |
| **Kit total** | | | **94 Mp** | **94 days** | all useful | **24.25 days** | **9,400¥** | 94 of the kid's 100 active Mp; about 106 Mp of storage left for loot |

Every size is rating² × multiplier and every base time is that size in days (*The Matrix* pp. 76-78). Every coding figure is base time ÷ total successes on the Programming Test, where total = main-test successes + one per two suite successes (p. 79; core p. 97). Every price is size × 100¥, the rating 1-3 row of the Program Prices Table (p. 168), source included. Add 36 hours of plan time and the 500¥ chip.

The "runs on the Comet at" column is the whole lesson: on a machine with no finesse, you write one rating higher than the number you need.

## Running this at your own table

The recipe, in the order a player actually uses it:

1. **Pick a utility and a rating.** Multiplier comes from the utility's entry; your rating ceiling is your Computer (Programming) skill, and evaluate's written rating cannot exceed either Computer (Programming) or Data Brokerage. On a cyberterminal, write one higher than the rating you intend to use. (*The Matrix* pp. 71, 76-78; core p. 208.)
2. **Do the two sums.** Size = rating² × multiplier; base time = that many days. (pp. 76-78, or read them off the Program Size Table, p. 78 / core p. 223.)
3. **Decide about the plan.** Plan time is (rating + 1 per option) × the multiplier; plan memory = floor(size ÷ 10) Mp. Each success is −1 on the test; skipping it is +2. Check whether a plan can lower your modified target number before spending the time. (pp. 78-79.)
4. **Choose your machine.** You need active **and** storage memory at least equal to the program size, and double that earns a flat −2 — and the suite running the job counts as available memory for that check. (p. 78.)
5. **Roll the programming test.** Apply planning and equipment modifiers to the program's unmodified rating, then floor the target number at 2. Computer (Programming) rolls against that; the suite is a separate complementary roll at the same target number, worth one extra success per two successes, and those suite successes contribute only if the main test succeeds. No Hacking Pool. (p. 79; core p. 97.)
6. **Take the answer.** Task period = base time ÷ total successes. On failure, wasted days = ceil(base days ÷ the GM's secret 2D6 result). You never get to know which it was in advance. (p. 79.)
7. **Ask for the source.** Object code runs; source is what lets you copy, upgrade and modify. Buying from a stranger means verifying first: Computer (Programming) at target number 4, and for the full story the same TN 4 test with a base time of five minutes per megapulse. (pp. 80-81, 94.)
8. **Compare against the shop before you spend weeks.** Ratings 1-3 are size × 100¥, 4-6 size × 200¥, 7-9 size × 500¥, 10+ size × 1,000¥ (p. 168). If writing is cheaper in days than buying is in nuyen, write it — otherwise go make money.

## What is printed, what is invented, what the table owns

**Printed SR3, cited above:** every multiplier, size, base time, target number, dice rule, price, memory figure, deck spec and the trace-cycle arithmetic.

**Invented for the handout:** Tommy Two-Tone and Pikachew, the shop, the two-in-the-morning framing, the shop talk, the shop box and its memory, the aunt's telecom, and every dice result. Nothing here is campaign canon; nobody at the table has met either of them. If the GM wants them real, say so and they become real.

**Tommy's build** is an illustrative character sheet, not a published stat block and not a recommended build: Computer (Programming) 5, Operational Utility Design 5, Data Brokerage 4, a Rating-4 programming suite, and a shop machine with double the memory every job needed.

**The table still owns:**

- **Complementary dice.** This handout resolves the programming suite the generic way: separate roll, same target number, one extra success per two successes, and nothing counts if the main test fails (core p. 97). *The Matrix* p. 79's worked example can be read as one combined pool. Pick one and keep it for every programming project.
- **Hacking Pool on the programming test.** Core p. 44 lists "programming" among the Matrix tests that may take Hacking Pool dice; core p. 207 lists System Tests, attack/defense, maneuvers and Attribute Tests without naming programming; *The Matrix* p. 79 says flatly that Hacking Pool may not be used for the Programming Test, though a task pool may. This handout follows *The Matrix* p. 79 as the specific rule. Your call, GM — and settle it once, because players hit it on their first project.
- **Task pools.** *The Matrix* p. 79 lets a character with a task pool spend it on the Programming Test; the core rulebook text available to us never defines one.
- **Rounding the task period.** Whole days or fractions? Only the failure roll is printed with an explicit round-up (p. 79). Tommy's 24.25 days becomes 27 if the table rounds each job up.
- **Options.** crashguard, optimization, squeeze and the rest are optional rules (*The Matrix* p. 83). The crashguard line above is conditional on the GM switching Options on.
- **Who sells programming time and who sells code in this city,** at what price and what risk. Printed numbers are the baseline; the local market is GM material.
- **A table-vs-rule wrinkle worth a ruling:** the low-end cyberterminal table (*The Matrix* p. 167) prints default Bod/Sensor ratings above the MPCP for two MPCP-2 models, while pp. 58-59 say no persona program may exceed the device's MPCP. Ask before you build a tortoise around either reading.

## Related

- [Writing Utilities](Writing-Utilities.md) — the full rules behind this story: teams, self-coders, command sets, bugs and the glitch table.
- [Matrix Service Providers and Matrix Speeds](MSPs-and-Matrix-Speeds.md) — jackpoints, MSPs, and the chain rule that decides how fast any of it runs.
- [Matrix Hosts](README.md) — the hosts a starter kit gets carried into, and what's waiting inside them.
