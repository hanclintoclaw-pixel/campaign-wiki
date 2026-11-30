---
title: "Matrix Service Providers and Matrix Speeds — Player Handout"
type: guide
visibility: player-safe
status: active
canon_status: sr3-canon-summary
confidence: high
updated: 2026-11-30
aliases:
  - MSP
  - MSPs
  - Matrix Service Provider
  - matrix speed
  - I/O speed
  - jackpoint
  - tortoise
  - cyberterminal speeds
  - datatrail
  - commcode
  - boosting
  - high-speed line
tags: [matrix, decking, sr3, rules, player-handout, msp, speeds]
sources:
  - "Shadowrun, Third Edition (core rulebook), Matrix chapter, printed pp. 200, 207-208, 287."
  - "The Matrix, FanPro 7909, pp. 11, 17, 32-38 (jackpoint and wireless link values pp. 32-35; folio lines garbled on those pages, TOC and internal cross-references corroborate)."
  - "GM direction, Cindy GM Interaction Thread 3, 2026-11-30 (handout commissioned to help players play deckers and casual Matrix users)."
generated_by: dgx-spark/local-inference-lab/Qwen3.8-Flash-Next-NVFP4
generated_at: 2026-11-30
---

# Matrix Service Providers and Matrix Speeds

*What this is:* a player handout for playing at the Matrix — deckers and casual cyberterminal users alike. Numbers come from the SR3 core rulebook Matrix chapter and *The Matrix* (FanPro 7909), cited by printed page. The late-90s framing at the end is presenter's flavor for roleplay, labeled as such; the books themselves make the modem comparison. Where something is a table decision rather than a printed rule, the last section says so.

## The short version

- You do not buy "the Net." You buy an **account** from a company: a **Matrix Service Provider (MSP)**. The account carries your commcode, a little persona storage, and a bill. (*The Matrix* p. 17)
- You get on through a **jackpoint** — wall jack, public dataterm, boosted line, junction-box tap, vending machine, satellite dish. Every jackpoint has four numbers: Access modifier, Trace modifier, **I/O Speed**, and Base Bandwidth. (*The Matrix* pp. 32-34)
- **Your connection is only as fast as the slowest thing in the chain.** A million-yen deck on a vending-machine tap still crawls, and every link in the chain adds its own trace risk. (*The Matrix* p. 35)
- Anyone who is not carrying a deck is on a **tortoise** (cyberterminal): slower, programs degraded, but black IC cannot kill you. (Core p. 207)

## Who your provider is

The Matrix (p. 17) makes getting online three things: a cyberterminal, a jackpoint, and **an account with an MSP**. The MSP is a company with a billing department. The main provider in any area is usually the telco that owns the local grid (LTG) — most people literally log into the phone company. Big national MSPs like **UCAS Online** run their own private grids (PLTGs); smaller outfits resell rented space on someone else's host and call it customer service (pp. 17, 40-41).

What the account gets you (*The Matrix* p. 36):

- **A commcode** — in the book's own words, "essentially a phone number and an email address rolled up into one." Your universal handle in the machine.
- **Persona storage** — a small room on their system where your persona lives. Personal pages and chat rooms are what web sites evolved into (p. 11).
- **A passport.** Hosts and grids want an account login the same way your MSP does; a working account is what lets a normal person move through the Matrix at all.
- **Registration on file** — SIN, bank account for auto-billing, and the serial number of every jackpoint you own. Some accounts can be locked to your terminal's MPCP signature, so the login only rides your hardware.

Roleplay cue: when a casual user says "my provider," "my account," or "the phone company," they mean the MSP. When they say "the Matrix," "the grid," or "the 'Net," they mean where the account points. Normal people have a provider the way normal people have an electric company — a thing that sends a bill and cuts you off.

## The bill (The Matrix p. 35)

| Service | Legal | Boosted (no SIN) |
|---|---|---|
| Basic Matrix service | 30¥/month | 100¥ |
| Premium Matrix service | 60¥/month | 200¥ |
| High-speed Matrix line | 100¥/month | 300¥ |

Ten percent late fees, service cut off after a week of delinquency, and reconnection costs triple the original fee. This is a roleplay lever: a stressed runner who lets the account lapse has a **deadline with a logo on it**, and getting back online means either groveling at the MSP or boosting.

**Boosting** (p. 36) means breaking into the MSP's own database, opening a bogus account, and editing the billing records every month so the service doesn't drop. Most MSP hosts run Orange-Average with heavy Probe IC watching the customer files. It is cable theft with a body count if the IC tags you.

## Where you jack in: jackpoint values

From *The Matrix* pp. 32-34. Access modifier helps (negative) or hurts (positive) your Access Tests on the system the jackpoint touches. Trace modifier makes you easier (+) or harder (-) to pin down. I/O Speed is data rate; Base Bandwidth only matters if the GM runs the Icon Bandwidth optional rules (p. 107).

| Jackpoint | Access | Trace | I/O | Base BW |
|---|---|---|---|---|
| Hardwired console | see text | -6 | Unlimited | Unlimited |
| High-speed Matrix (leased subscriber line) | -2 | -2 | 500 | 50 |
| Legal access (wall jack, telecom, public dataterm) | -2 | -2 | 300 | 20 |
| Maser power-grid connection | 0 | -2 | 400 | 25 |
| Illegal access (boosted standard line) | +10 | 0 | 300 | 20 |
| Illegal high-speed line (boosted) | 0 | 0 | 500 | 50 |
| Illegal junction-box tap | 0 | 0 | tap rating × 50 | tap rating × 5 |
| Remote-device tap (vending machine, security terminal) | +4 | +4 | 100 | 10 |

Reading the table like a decker: the legal jack opens the front door for you but paints a target; the boosted high-speed line is the everyday ride; the remote-device tap slips past grid defenses at crawling speed; the console is the crown jewel that needs a ground team and a living room full of guards.

## Going wireless (The Matrix pp. 33-35)

| Wireless link | Access | Trace | I/O | Base BW |
|---|---|---|---|---|
| High-speed cellular | +3 | -3 | 100 | 5 |
| Radio link | +2 | -2 | 200 | 2 × rating |
| Microwave | -2 | -2 | 200 | 10 |
| Laser | -2 | -2 | 300 | 20 |
| Satellite uplink | +2 | 0 | 500 | 50 |

- **Cellular** rides the cell company's host; a trace learns your commcode and serial number but **not your body** — pinning a cell user needs a separate Triangulate operation (p. 101). And remember the core rulebook's warning (p. 287): ordinary cellphones cannot carry a deck at all — "Decking cannot be done over cellular frequencies" — and a powered-on phone triangulates you to within five meters. Full-sim cell decking takes dedicated cellular interface hardware; a tortoise in cell mode is the exception that proves the rule.
- **Laser** needs line of sight and a clean beam; heavy rain, fog, or smoke degrades it into lags, glitches, and de-rezzing icons. Microwave shrugs off weather and jamming; radio and cellular have Flux and can be jammed (SR3 pp. 137-138).
- **Satellite** is the fast-but-laggy option: lock-on takes about a minute of setup, and signal lag costs you **-2 Matrix Reaction** the whole session.
- Every wireless link still passes through somebody's host — the telco's, the radio company's, the constellation's — and those tend to be Orange-Average to Orange-Hard.

## Speed, decks, and the slowest link wins

Deck I/O Speed is measured in **Mp per combat turn**, and every upload or download runs at full I/O (core p. 207). Stock decks, core p. 207:

| Deck | MPCP | Active | Storage | I/O | Cost |
|---|---|---|---|---|---|
| Allegiance Sigma | 3 | 200 | 500 | 100 | 14,000¥ |
| Sony CTY-360-D | 5 | 300 | 600 | 200 | 70,000¥ |
| Novatech Hyperdeck-6 | 6 | 500 | 1,000 | 240 | 125,000¥ |
| CMT Avatar | 7 | 700 | 1,400 | 300 | 250,000¥ |
| Renraku Kraftwerk-8 | 8 | 1,000 | 2,000 | 360 | 400,000¥ |
| Transys Highlander | 9 | 1,500 | 2,500 | 400 | 600,000¥ |
| Novatech Slimcase-10 | 10 | 2,000 | 2,500 | 480 | 960,000¥ |
| Fairlight Excalibur | 12 | 3,000 | 5,000 | 600 | 1,500,000¥ |

The chain rule (*The Matrix* p. 35): on a daisy-chained connection your effective I/O and bandwidth is **the lowest single link in the chain**, while trace modifiers **all stack**. Mevin on a 360-I/O deck through a legal wall jack (300) is deck-bound; Mevin through a vending-machine tap (100) is tap-bound and paying the +4/+4 for the privilege.

So the first decker question is never "how fast is my deck" — it is **"what am I going to be touching tonight, and where do I plug in to touch it?"**

What speed actually gates (core pp. 207-208): file uploads and downloads, program swaps, Matrix combat, and fights with IC. Plain movement is not one of them — "data is transmitted at megabaud rates (that's fast, folks)" — you zoom until something demands your attention. Matrix time is also subjective: a search that feels like an hour down a book-lined hallway may be seconds on the table clock (p. 208).

**Response Increase** is the other kind of fast (core p. 207): Matrix wired reflexes, +2 persona Reaction and +1D6 Initiative per point, maximum 3, and the deck's MPCP must support it (rating / 4). When the table says "go fast," ask which kind of fast.

## Tortoise etiquette: the casual majority

Most everyone in the Matrix is on a **cyberterminal** — deckers call them **tortoises** for the speed and the shell (core p. 207). Tortoise rules:

- MPCP caps at 4, no Response Increase, and every program runs one rating lower.
- **No black IC damage and no dumpshock** — a tortoise user cannot be killed at the keyboard. That immunity is why hitchers and shell-users live longer than deckers.
- About **one-tenth the price** of an equivalent deck, which is why the corps hand them out to every keypuncher.

Where tortoises live: the home telecom (tridphone) with its subscriptions, the office workstation, the public dataterm, the wrist unit. Telecoms are jackpoints in their own right (core p. 287).

What casual users say: "the wall jack," "the dataterm," "my provider," "high-speed line," "the phone company," "off-line," "roaming." They do **not** say jackpoint, persona, security tally, or datatrail — that is decker vocabulary. If your character uses decker slang at a coffee shop, they are telling everyone what they are.

## The late-90s mirror (presenter's framing, not printed rules)

The books make the comparison themselves. Core p. 207, straight-faced: "The input and output of a deck is analogous to the old modems that connected terminals and computers back in the dark ages of computing," and the Active Memory section quotes "having 64 megs of memory" as old-timer talk. Our extension of that spirit, offered as play flavor:

- **MSP = AOL / Prodigy / CompuServe.** You subscribe to a company for an account, a handle, and a little room of your own.
- **Wall-jack speed tiers = dial-up tiers.** The high-speed subscriber line is the commercial line the ads promised.
- **Datatrail = the phone-company log.** Every legitimate login leaves a paper trail — the legal version of tapped calls.
- **Boosting = cable theft** with a SIN registry on top.
- **High-speed cellular = the WAP phone.** Always on, barely usable, and it knows where you are.
- **Satellite = the big uplink.** Fast once it locks, miserable latency, costs extra.
- **The tortoise = the family desktop.** Slow, shared, degraded — and nobody dies reading email on it.

Play it that way at the table: the Matrix is the late-90s internet with a SIN, a bill, a phone line that can burn you, and IC that shoots back.

## Rules, flavor, and open table calls

- **SR3 canon (printed, cited above):** all prices, jackpoint and wireless values, deck table, tortoise rules, chain rule.
- **Presenter's framing:** the late-90s mirror, the "passport" language for accounts, and the roleplay cues. Use them; they are not rules text.
- **Open table calls for the GM:** (1) Base Bandwidth numbers only bite if the Icon Bandwidth optional rules (*The Matrix* p. 107) are running — GM to confirm. (2) Whether the campaign names a local Nashville MSP; UCAS Online is printed canon and usable as-is, and no campaign-local provider has been established. (3) Whether datatrails are rolled formally or narrated at the table.

## Related

- [Matrix Searches](Matrix-Searches.md) — the research workflow, including shadowland legwork.
- [Quick Resolution Decking](Quick-Resolution-Decking.md) — the GM's optional shortcut when the chain rule is not the fun part.
- [Example Home Telecom Host](Example-Home-Telecom-Host.md) and [Example Public Dataterm Host](Example-Public-Dataterm-Host.md) — where tortoises actually live.
- [Buying New Items](Buying-New-Items.md) — decks, dataline taps, and interface hardware procurement.
- [Hosts index](README.md) — the Nashville-area host library.
- [Mevin Kitnick](../../PCs/Mevin-Kitnick.md) — our resident decker, chief beneficiary of the chain rule.

## Sources

- *Shadowrun, Third Edition*, "The Matrix" chapter: jackpoints and icons p. 200 (folio-verified); deck table, I/O Speed, Active/Storage Memory, Response Increase, Detection Factor, hacking pool, tortoise rules p. 207 (folio-verified); movement and megabaud rates, subjective time p. 208 (folio-verified); telecoms and cellular rules p. 287 (folio-verified).
- *The Matrix* (FanPro 7909): personal pages/chat rooms as evolved web sites p. 11; access requirements and MSPs p. 17; jackpoint and wireless link values pp. 32-35 (folio line garbled on these pages; table of contents and internal cross-references corroborate); subscription prices and boosting p. 35-36 (folio "Matrix 35"/"Matrix 36" read); account rules p. 36 (folio-verified); reseller and PLTG note pp. 40-41; Triangulate operation p. 101; Icon Bandwidth optional rules p. 107.
