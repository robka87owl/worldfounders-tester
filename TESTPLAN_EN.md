# Worldfounders · Full test from A to Z

*Deutsche Fassung: [TESTPLAN.md](TESTPLAN.md)*

This guide takes you through the whole game once: from installation, the first landing, economy, research, politics,
diplomacy and war to the end of a campaign in 1950, multiplayer and uninstalling. You don't have to do it all in one
day. Tick off what you've done and pick up where you left off.

<!-- Maintenance: check with every new game version (list "Neue Version" in docs/architektur.md, section 9, in the game repo). -->
Current state: **version 0.13** (world crises).

The game is developed in German; the English texts are the reference translation. Please report translation
mistakes too. The download page and installation steps are in the [README](README.md) (German); the short version:
download the newest build from [Releases](https://github.com/robka87owl/worldfounders-tester/releases/latest),
run the setup on Windows (SmartScreen: "More info" → "Run anyway") or `./install.sh` on Linux.

## How to report

- **Right away with F8** whenever you notice something: bugs, crashes, unclear controls, odd numbers, graphics
  glitches, translation errors, but also praise and ideas. One report per issue beats one long collection.
  In the game, "Report on GitHub" opens a pre-filled issue; drag the saved ZIP file into the description.
- For bugs always: *What did you do? What happened? What did you expect?* If it happens again, describe how to
  trigger it.
- **At the end** fill in the [test report](https://github.com/robka87owl/worldfounders-tester/issues/new?template=testbericht.yml)
  once: your overall impression per area. Without a GitHub account, email ptest@robkas-playable.com or post in
  #bugs-und-feedback on Discord (https://discord.gg/cDWyt3rHGZ).
- Nothing is too small. "I didn't know where to click" is just as valuable as a crash.

## Time needed

| Part | Stages | Duration (roughly) |
|---|---|---|
| First round | A to F | 1 to 2 hours |
| Game systems | G to M | 3 to 5 hours |
| Long campaign to 1950 | N | several evenings |
| Multiplayer (two players) | O | 1 hour |
| Edge cases, update, wrap-up | P to S | 1 hour |

Before you start, note your system (Windows or Linux, graphics card, screen resolution) and the version shown at the
bottom right in the game. You'll need it for the test report.

---

## A · Installation and first start

- [ ] Download and install the newest test build (Windows: setup, Linux: `install.sh`).
- [ ] Start the game from the Start menu or application menu.
- [ ] Go through the intro screens, terms of use and the question about the player count.

Watch for: warnings that unsettle you, cut-off texts, long black screens, a start that takes more than a minute.

## B · Main menu and settings

- [ ] Open every main menu button once: New Game, Load Game, Multiplayer, Settings, About, Credits, What's New.
- [ ] Settings: resolution, window/fullscreen, volume of music, sounds and ambience, display options
      ("Life on the map"), game options (review every ten years).
- [ ] Switch the language, restart, look around, switch back.
- [ ] About › Check for updates.

Watch for: settings that are lost after a restart, texts that are untranslated or too long.

## C · New game and world

- [ ] Enter a seed, try "Random" and "Preview", look at all three world sizes.
- [ ] Read the starting conditions (difficulty, settling pace, epidemics, world crises, warlikeness, game end, NPC states).
      For your first game: **Normal**, **Medium**, game end **1950**, 3 to 4 NPC states.
- [ ] Start the game and watch the loading screen.

Watch for: Is it clear what each option does? How long does world generation take? Does the bar get stuck?

## D · Landing

- [ ] Name your state and first settlement, design your coat of arms.
- [ ] Pick a landing site yourself (or press Enter for the suggestion).

Watch for: Do you know what to do without help? Is a landing site unexpectedly blocked?

## E · Map and controls

- [ ] Rotate and zoom the globe (mouse, wheel, Q/E) down to the map view, transition globe ↔ map.
- [ ] Map modes 1 to 4, day and night with **L**, screenshot with **F10**.
- [ ] Speed with **+/−**, pause with **Space**, let speed 4 run for a while.
- [ ] Click regions, settlements and foreign states and read the info panels.
- [ ] Zoom in close: town images, roads, animals, wagons and ships.

Watch for: stutter (especially at speed 4), overlapping icons, clicks that hit the wrong thing.

## F · The first years

- [ ] Let 10 to 20 game years run without much intervention: How does the colony grow, where do settlers go?
- [ ] Direct where settlers should go.
- [ ] Read the top bar (population, treasury, supply, research …) and its tooltips.
- [ ] Open the event window (scroll icon in the top bar or **N**) and read the messages.

Watch for: Do you understand why things happen? Are there phases where you have nothing to do or get bored?
Does the colony starve without warning?

## G · Economy ("Economy" window)

- [ ] Look at the budget and taxes and change them once.
- [ ] Look at storage and automatic trade, deliberately cause a shortage.
- [ ] Build something, appoint a governor, upgrade.
- [ ] Build and upgrade roads, a bridge or ferry if possible.
- [ ] Read the trade report. Find hidden deposits.

Watch for: Does what you build pay off? Are the numbers understandable? Debt that spirals out of control?

## H · Research ("Research" window)

- [ ] Browse the research tree, pick a goal, read the effect tooltips.
- [ ] Experience the move into the Manufactory Age, Steam Age and (around 1920) Electric Age.
- [ ] Try the switch that hides discoveries of earlier ages.

Watch for: Is it too fast or too slow? Can you feel in the game what a discovery does?

## I · State and society ("State" window)

- [ ] Look at population and statistics, estates and their demands; fulfil one demand and reject another.
- [ ] Change laws, adopt a constitution as soon as you can.
- [ ] Set up sub-states, watch the administration limit.
- [ ] Health and epidemics: What happens in an epidemic, what helps?
- [ ] Answer situations ("Situations & Projects" tab), pick a state project, follow the races.
- [ ] Look at the head of state and the ministers in the "Government" tab, dismiss a minister.
- [ ] Live through several successions; choose the second child in a monarchy and let the people vote in a republic.
- [ ] Check in the "Crises" tab how well prepared you are, and do something to improve it.
- [ ] Live through a world crisis (from about 1715 to 1740 at the earliest): read the omens, choose a crisis course, look at the verdict at the end.

Watch for: Are the consequences of an answer clear? Is one answer always best? Do situations come too often or
too rarely? Do you notice who is in power? Is a crisis noticeable but survivable, and does preparing pay off?

## J · Diplomacy ("Diplomacy" window)

- [ ] Make contact with other states, look at relations.
- [ ] Answer requests from NPC states.
- [ ] Sign a trade agreement or another treaty, join or found a league.

Watch for: Do NPC states act understandably? Are you flooded with requests?

## K · Army and war ("Army" window)

- [ ] Set the military constitution, raise an army.
- [ ] Give it a target with the **right mouse button** (hold own region, occupy enemy region).
- [ ] Declare war or have war declared on you, occupy regions, negotiate peace.
- [ ] Build a shipyard on the open sea (or let the governor build it) and change the naval policy.
- [ ] Click a fleet and send it out to sea with the **right mouse button**, then back to port.
- [ ] In war, blockade the enemy's ports or send an army across the sea.
- [ ] Look at the ranking.

Watch for: Is it clear who wins and why? Can a war run forever? Are the peace terms fair?

## L · Fame ("Fame" window)

- [ ] Start a great work and follow the race against other states.
- [ ] Discover a natural wonder.
- [ ] Look at the chronicle, history and achievements; read the review after a decade.
- [ ] Pick a situation answer with an aftermath and wait for the event chain.

Watch for: Does it make you want more? Is a great work too expensive or too cheap?

## M · Saving and loading

- [ ] Quicksave with **F5**, quickload with **F9**.
- [ ] Save under your own name in the game menu (Esc), go to the main menu, load again.
- [ ] Quit the game completely, restart, use "Continue".

Watch for: Is anything missing after loading (armies, situations, buildings, settings)? Does saving take
noticeably long?

## N · Long campaign to 1950

- [ ] Play a campaign with game end 1950 to the end, over several evenings if you like.
- [ ] Switch to speed 4 now and then.
- [ ] At the end, look at the final standings and score.

Watch for: stutter or growing memory use in late years, phases without a goal, one state steamrolling everyone,
an ending that doesn't feel like an ending. Note the year in which you noticed something.

## O · Multiplayer (two or more players)

- [ ] One player hosts a new game (main menu › Multiplayer), the other joins with address and password.
      On the same network it works right away; over the internet the host needs port forwarding (UDP 24650)
      or a virtual LAN tool.
- [ ] The second player lands with their own state or takes over a state without a player.
- [ ] Chat (Enter), ask for a pause (Space), a treaty or trade between the two of you.
- [ ] Deliberately disconnect (close the second player's game), rejoin with the same name.
- [ ] Host a saved game; open a running single-player game with "Invite players".

Watch for: Do your games drift apart? Does the game hang? A clear error message when the connection fails?

## P · Edge cases

- [ ] Resize the window, switch between window and fullscreen, Alt+Tab.
- [ ] Small resolution (e.g. 1280×720) and ultrawide if you have it.
- [ ] A game on **Hard**, warlikeness **Warlike** and 6 NPC states.
- [ ] A game on a **Large** world and one without NPC states.
- [ ] A whole game in another language.

## Q · Update

- [ ] If a new version comes out during your test: accept the update offer and check that settings are kept and
      your save loads (unless "What's New" says otherwise).

## R · Uninstall

- [ ] Optional: uninstall the game and check that your saves are kept (folders in the
      [README](README.md#wo-liegen-meine-dateien)), then reinstall.

## S · Wrap-up

- [ ] Fill in the [test report](https://github.com/robka87owl/worldfounders-tester/issues/new?template=testbericht.yml).
- [ ] Name the three things you liked most and the three that bothered you most.

**Thank you!** Every complete run helps enormously.
