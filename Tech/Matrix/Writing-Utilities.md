---
title: "Writing Utilities — Player Handout"
type: guide
visibility: player-safe
status: active
canon_status: sr3-canon-summary
confidence: high
updated: 2026-11-30
reviewed_by: openai/gpt-6.1-sol (editorial and citation pass, 2026-11-30)
aliases:
  - writing utilities
  - program writing
  - programming rules
  - Computer (Programming)
  - program plan
  - programming suite
  - mainframe programming
  - program size
  - design size
  - program options
  - bugs optional rule
  - glitch table
  - command set
  - source code
  - object code
  - OCC
  - buying programs
  - self-coder
tags: [matrix, decking, sr3, rules, player-handout, programming, utilities]
sources:
  - "The Matrix, FanPro 7909, Programming section pp. 76-82 (test, ratings, size, plan, tools, task period, teams, finished code, upgrading, bugs), Options pp. 83, 87, Utilities p. 68, Time p. 55, worms pp. 92-94, Buying Programs / Verifying Software Contents p. 94."
  - "Shadowrun, Third Edition (core rulebook), Technical Skills p. 88 (Computer, Programming specialization), Dice Pool Table p. 44 (Hacking Pool)."
  - "GM direction, Cindy GM Interaction Thread 3, 2026-11-30 (sister handout to the MSP/speeds page, commissioned for deckers and casual cyberterminal users)."
generated_by: dgx-spark/local-inference-lab/Qwen3.8-Flash-Next-NVFP4
generated_at: 2026-11-30
---

*What this is:* the rules for having your character **write** Matrix software — a utility for your deck, a program for a cyberterminal, or the small script you leave running on a host. Everything here is SR3. The mechanics are from the Programming chapter of **The Matrix** (FanPro 7909), cited by printed page, with skill definitions from the core rulebook. Bugs and options are explicitly optional rules in the book and need GM approval; the last section lists what the table still has to decide. This is the sister handout to [Matrix Service Providers and Matrix Speeds](MSPs-and-Matrix-Speeds.md) — start there if you do not yet know what an MSP, a jackpoint, or a "tortoise" is.

## The short version

- Writing code is one roll with a lot of preparation: **Computer (Programming)** against a target number equal to the program's **base rating**. Plans, memory, tools and rented time all exist to make that roll survivable; the successes you score then decide how long the job takes. (*The Matrix* p. 79)
- You cannot write above your head: no unmodified rating higher than your **Computer (Programming)** skill. Cyberterminal and cyberdeck **persona programs** top out at skill × 1.5, rounded down. (p. 76)
- Program **size** = rating² × the program's **size multiplier**, measured in **megapulses (Mp)**. **Base time to write it = its Mp size in days.** A rating-8 attack-S utility (multiplier 4) is 256 Mp, so 256 days of work before you get clever about it. (pp. 76, 78)
- When the task period is finished you hold the **source code**. What you load and run is **object code**, usually cooked onto a chip. No source, no copying, no upgrading, no modifying. (pp. 80-81)
- Buying is usually the smarter play: a program's price keys off its base rating and design size, and if you buy from a stranger you should assume somebody wrote something into it. (pp. 83, 94)

## Step by step: writing a utility

**1. Pick what you are writing.** Every utility entry in the book carries a **size multiplier** and a list of the **options** it can take — those two fields drive everything else. (p. 68)

**2. Set the rating.** Your rating ceiling is your Computer (Programming) skill. Options that add to the *design* rating do not count against that ceiling, and they do not raise the target number either: a slow-4 utility carrying an area-4 option is still programmed at target number 4. Options that themselves have ratings cap out at the program's base rating — a slow-4 can carry no more than area-4, however good you are. (pp. 76, 83)

**3. Compute design size.** Design rating² × multiplier = size in Mp. The book pre-calculates ratings 1-14 against multipliers up to 10 on the **Program Size Table** (p. 78). If modifiers push an effective rating below 1, still use rating 1 for time and memory. Under the standard rules a program has one size; once options are in play it has two — the **actual size** it occupies on the machine, and the **design size** used to work out programming time. Apply rating changes from options first, then percentage size changes, one after the other: a 180 Mp program with two 50 % reductions goes to 90, then to 45. (pp. 76, 78, 83)

**4. Write a program plan (almost always worth it).** This uses a **Program Design Knowledge skill** — Combat Utility Design, Operational Utility Design, Cyberterminal Code Design and the rest (p. 25) — against target number 4, modified by the Program Planning Table (p. 79). **Every success is −1 on your Programming Test.** A plan costs hours equal to (rating + 1 per option) × the size multiplier, and it occupies Mp equal to program size ÷ 10, rounded down. (p. 78)

**5. Get the machine right.** You need a computer whose **active and storage memory** both meet or exceed the program's size. Any machine qualifies — deck, desktop, whatever — and if it has **double** the required memory you take **−2** on the Test. Memory used by a running programming suite still counts as available for that double-memory check, which is a free trick worth remembering. (p. 78)

**6. Add tools.** A **programming suite** supplies complementary dice equal to its rating, capped at your own Computer (Programming) skill; suites have a multiplier of 15, sizes for ratings 1-10 are on the Programming Suite Table (p. 79), and you cannot program a suite with a rating higher than your own skill. A **mainframe programming environment** is a suite built for a mainframe host and has no rating of its own — the host's **Security Value** stands in, so you get complementary dice equal to the Security Value, the target number drops by **−1 blue / −2 green / −3 orange / −4 red**, and the spare memory brings a **−2**. You cannot use an environment whose effective rating exceeds twice your Computer (Programming) skill. (pp. 78-79)

**7. Make the Computer (Programming) Test.** Target number = the program's **unmodified rating**, adjusted by plan successes and memory. Complementary dice come from the suite **or** the environment. **Hacking Pool dice cannot be spent on this roll**; a character with a task pool may use it. If you fail, the gamemaster rolls 2D6 and divides the base time by the result, rounded up — that is how many days you burn before discovering the design is irretrievably flawed and you must begin again. Two things that follow: you do not know your task period in advance, and the GM may roll the whole thing behind the screen. (p. 79)

**8. Count the days.** Task period = base time ÷ successes, in days, where a day is 8 uninterrupted hours. Overtime gives diminishing progress: each hour past 8 counts as half an hour, and each hour past 15 counts as fifteen minutes. Moderate wounds halve your output; Serious wounds halve it *and* cap you at 2 hours before an equal rest. (pp. 55, 79)

**9. Deliver the code.** When the task period is done you hold a copy of the **source code**. What actually loads and runs is **object code**, usually cooked onto an optical code chip by a Cook Test. You need the source to copy, upgrade, or modify the program — which is why a discounted object-only purchase is not the same product as a full-price one. (pp. 55, 80-81)

## A worked example, straight from the book

Jeff wants the best attack utility he can make. Computer 6, so his ceiling is rating 6. He adds the **targeting** option, which raises the design rating by 2 to 8; attack-S utilities have a multiplier of 4, so the design size is **256 Mp** and the base time is **256 days**. (pp. 79-80)

His plan comes from Combat Utility Design 4 against a target number of 3 once the program's rating is factored in, and he scores 3 successes — **−3** on the Programming Test. The plan takes 28 hours ((rating 6 + 1 option) × multiplier 4) and occupies 25 Mp (256 ÷ 10). (p. 79)

For the Test he needs 256 Mp of free memory; his machine has 1,000 Mp active and storage, so double — another **−2**. His Rating 5 suite adds 5 complementary dice. He makes the test with six skill dice and five complementary dice, against a target number reduced from 6 to the table minimum, and scores 8 successes: **256 ÷ 8 = 32 days**. A month of Jeff's life for one good attack program. (pp. 79-80)

Take the example as tone-setting: a competent programmer who wanted a rating-6 program still paid a month for it.

## Upgrading, and what a program is worth

Increasing a rating, adding or removing options, or dialing a rating back down are all "upgrading," and all need a Programming Test. The base time is the difference between writing the new version and the current one, with a floor of **25 %** of the scratch-writing time; if the upgrade does not change the program's size, use that floor. (p. 81)

Buying is the comparison. A program's price is set by its base rating and design size on the Program Prices Table; option *ratings* do not change the price. The book's own worked example: an attack-6M at 108 Mp has a street price of 108 × 200¥ = **21,600¥**, and the same program with a stealth-4 option at 300 Mp costs **60,000¥**. Listed prices cover object code **and** a source copy; object-only is 25 % cheaper, and code already burned onto an OCC adds 10 %. Agent, construct and IC programs double Availability. (pp. 83, 94)

Never trust a stranger's code. Verifying it means **Analyze Icon** in the Matrix, or offline: a computer with enough memory to hold the program and a Computer (Programming) Test at target number 4, which confirms what the program is and its size. A real inspection costs **5 minutes per Mp**, and it is what catches unwanted options or an infestation. Crashworms force a glitch roll when you activate a utility unless it carries the **crashguard** option, whose rating modifies that roll. Dataworms log every jackpoint, host, account, passcode, file and utility you touch and quietly try to report it home. A deathworm adds a target number modifier equal to its rating + 2 (rounded down) to every test the persona makes, cybercombat included. (pp. 92-94)

## Getting it done while you are out running

- **Teams.** Team size is capped at half the best member's Computer (Programming) skill, rounded down; the team's rating ceiling is that best skill. One Test for the whole team, using the average skill rounded down (task pools added before averaging). The period is divided by (members + 1), rounded up, for the minimum number of days each person must personally put in — and everyone needs a machine that meets the memory requirement. (p. 80)
- **Self-coder.** A programming suite can carry the **self-coder** option: the suite gains a Computer skill equal to the option's rating and works as a team member under the team rules. The catch: if the self-coder writes more than half the programming days, the finished program functions one rating lower than advertised. (p. 87)
- **Rented time.** Mainframe programming time costs **Security Value × 100¥ per day**. Mainstream hosts want SIN and signed waivers; some watch their customers, either to catch people writing illegal code or to steal the code they write. Stealing time means decking in and hacking an account, then using it until security notices. (p. 79)
- **Command sets instead of programs.** If what you want is a timed sequence of system operations left running on a host, that is a **command set**, not a utility, and it carries no utilities with it. Up to Computer (Programming) ÷ 2 operations, rounded down, can be composed on the fly at one Complex Action each; bigger sets must be written in advance (design size 1D6 × 5 Mp, rating equal to the number of operations, maximum operations = your skill). Activation is a Null Operation, and a failure means the host finds the set before it does anything. Pre-roll every operation it will perform at **+1** target number with no Hacking Pool, and keep a tally of the **host's** successes: when that tally reaches your Null Operation's net successes, the host finds and shuts down the set. Analyze Subsystem on Control detects a planted set, Crash Application kills it, and a host reboot wipes it. (p. 87)

## Bugs, if the GM uses the optional rules

The book flags this whole section as optional. (pp. 81-83)

- When a character programs software, the GM makes an **Open Test** using their Computer (Programming) skill (for a team, the average skill). The result is the program's **Occurrence factor**: every (Occurrence) uses, the GM rolls on the **Glitch Table**, 2D6 added together, with the Rule of Six applying to both dice.
- You can code slowly on purpose: sacrifice Programming Test successes instead of using them to cut the task period, and each sacrificed success adds **+3** to that Occurrence roll. Other modifiers come from the Bug Test Table.
- **Programming language** matters here: each language is governed by an equivalent Language skill and carries its own bug modifiers, and a program written in one language can only be upgraded in that same language.
- **Debugging** is its own session and requires access to the program's **source code**. Base time is the program's size in *hours*; the test is Computer (Programming) against the program's rating, with **+2** if you are not one of the original authors. Each success raises the Occurrence factor by 1, or can be spent dividing into the base time instead.
- When a program is good enough to stop tracking glitches is the GM's call; the book suggests Occurrence 12+ as the point to stop.

## What this looks like at the table

Programming is a downtime project with a number attached: you tell the GM what you are building and commit the downtime without knowing the exact completion date, and you come back with the program or with the reason you did not. The reason deckers hoard spare memory, keep their own machines, and know one person with a big suite is that a month of coding is a month of not being on a run.

Two character-flavored angles that play well (color, not forensic rules):

- **Source code is an asset and a liability.** People steal it, people pay for it, and the copy you wrote for someone else can be upgraded by them without you. What you will sell and what you will never hand over is a roleplay decision, not a rules one.
- **Code carries habits.** Programming language, style and the shape of a routine can look like whoever wrote it. A clever program used on the wrong host may end up being studied in itself, not just for what it did.

## The late-90s bridge

Presenter's framing for roleplay, not a printed rule. Writing your own utilities is the **shareware and BBS scene**: one person in a bedroom writes the thing everybody uses, you register it by mailing a check, and the CD you bought at the newsstand is somebody else's build of it. Renting mainframe time is paying a sysop for access to a big box nobody else gets to touch — and the sysop can read your directory. The source-code economy is the **scene**: warez, cracked copies with something living inside them, and the moment you realize the archive you grabbed at 2 a.m. had a trojan in it because checking the file never seemed worth ten minutes.

## Table decisions this page does not make

Marked so nobody reads a suggestion as a ruling:

- **Are Bugs on?** Occurrence factors, the Glitch Table and programming-language rules are optional (*The Matrix* pp. 81-83). They are off until the GM says so.
- **Are Options on at all?** The book recommends learning the standard Matrix rules first, since options "dramatically increase the complexity" (p. 83). Whether Mevin carries targeted, area or stealth options is a GM call.
- **Which Program Design Knowledge skills Mevin has**, and whether they can be learned or skillsofted, is not settled here.
- **Who sells programming time in Nashville**, at what Security Value and security code, and whether any of them ask for SIN — a Nashville infrastructure call, not a printed rule.
- **Task pools** are referenced by *The Matrix* p. 79 but do not appear in the SR3 core rulebook text available to us; whether this table uses them is a table decision.
- **Prices and Availability in Nashville** — the printed formulas above are the baseline; local markup, street contacts and legality are separate.

## Related

- [Matrix Service Providers and Matrix Speeds](MSPs-and-Matrix-Speeds.md) — who you buy your Net access from, and how fast the chain is.
- [Matrix Hosts](README.md) — Nashville hosts, IC mix and task target numbers.
- [Matrix Searches](Matrix-Searches.md) and [Buying New Items](Buying-New-Items.md) — the downtime workflows a programming project usually hangs off.
