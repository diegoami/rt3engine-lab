# Can the bot's wins be shown in the original game?

**Yes, for the two wins that were tried: the bot's plan wins gold in the original program. Its exact orders do not work there.** The original starts differently every time, so a script follows what each order meant, not its exact place and day. On *Crossing the Alps* it won with four of six fresh starts. *Britain* was won once, with repairs to the script on the way. Three fresh starts without repairs gave one silver and two losses.

This was tried on 27 December 2026 with the original program, English 1.05, and the community's 1.06, under Wine on Linux. Nothing was tried on Windows. Of the 23 recorded wins, two were tried: *Crossing the Alps* and *Britain*.

## The results

*Crossing the Alps*, version 1.05, middle difficulty, no rivals, each game from January 1875:

| Start | Script | Result |
| --- | --- | --- |
| 3 | third | Gold, June 1896 |
| 4 | third | Lost: the chairman was fired after 1880 |
| 5 | third | Lost: the chairman was fired after 1880 |
| 6 | fourth | Gold, October 1907 |
| 7 | fourth | Gold, April 1901 |
| 8 | fourth | Gold, May 1910, with help from us at one window |

The script was not changed between the games of one version, and nobody had looked at these starts before. In start 8 the game asked in May 1907 which engines to upgrade. The script could not answer, so it stopped, and we went on from its last save with "Cancel". All lines and trains stood by then. The game had also been cut once by our own time limit and went on from its save. Six games are few. They show that the script can win unaided and that it can fail, not how often.

Starts 1 and 2 are not in the table, because the script was tuned on them. Among them were a gold in November 1895, played in three pieces with the script mended in between, a silver at the end of 1910, and a game in which the chairman was fired. In rt3engine, the recorded game won in November 1900.

## Why the exact orders do not work

**The start is drawn by chance.** Two new games of *Crossing the Alps* were compared: of 383 buildings, one stood in the same place in both. The bot buys a dairy farm at a certain spot, and in your game no dairy farm is there. Its spot for the station at Bergamo was taken by a house in one of our starts.

**A fixed start is possible, but it is not the recording's.** With the program's chance and clock set to the same values, the original gave the same list of buildings twice. rt3engine draws its own start in its own way.

**Houses stand in the way.** The original stops track at a building. rt3engine lets the bot's track run through the houses that a new game draws. Two of the bot's lines in *Britain* were laid along its own way points: both were stopped, and at both places houses stood in the way.

**So the lines cost something else.** Another course costs another sum. The original asked $1,895,000 and $3,002,000 for Bolzano–Innsbruck in two games, where the bot paid $1,231,000. The orders are timed to the recording's money, so they come too early or too late.

**The rule about connected track is missing in rt3engine on this map.** On *Crossing the Alps* the original says that new track must connect to track you own. The recording lays Trieste–Portogruaro apart from Bergamo–Milan, which the original refuses. *(The rule is being added to rt3engine, and so is that track goes round buildings.)*

**The two versions of the original are not the obstacle.** Two games, one in 1.05 and one in 1.06, ran alike until 1877, and saves from one version loaded in the other.

## The four ways

| Way | Verdict |
| --- | --- |
| A. Give the orders to the original program directly | **Works.** All results above were won this way |
| A. The same in OpenRT3 | **Not here.** It builds with a free compiler, but crashes at the start |
| B. Steer the mouse and keys | Not tried. It would need the same adapting plan, and be slower |
| C. A saved game | **Works.** The original saves the railways of way A, and they load from the game's own menu, under Load Campaign. Writing a save from rt3engine's own state was not tried |
| D. A guide for a person | **Written**, for *Crossing the Alps*. Nobody has followed it by hand yet |

### A. Orders given to the original

A small helper is loaded into the running game. It stops the clock between two pictures and calls the game's own routines: place a station, lay track, buy a train. The game keeps its own prices, ground and trains. A script reads the recording and follows its meaning:

- For a farm the bot bought, it buys one of the same kind with similar earnings.
- For a station, it looks for free ground near the bot's spot.
- For a line, it tries several courses in a second copy of the game, and lays the cheapest in the first.
- It builds when the money is there, not on the recorded day.

The routine that lays track does not check the cash, so the script does.

### C. What this means for watching it on your own PC

The saves are the simplest way. They need no program beside the game. A save from the month of the gold ran to the medal by itself, in 1.05 and in 1.06, without an order from us. The saves and a film of the building are private, because they hold the original's data and pictures.

The saves do not build by themselves. Watching the bot build on Windows would need the helper there, and a second copy of the game for the planning. That has not been made.

### OpenRT3

OpenRT3 replaces the original's routines one by one inside the original program, so way A should work there too. That is untested. The version built here used another compiler than the project's, and it crashes at the start. The likely reason is that the original and the rewritten parts hand values to each other in a way that depends on Microsoft's compiler, which could not be fetched here. OpenRT3 has no licence, so nothing of it is copied or published here.

## What is the bot's, and what is ours

Counted in the win of start 3:

- **Lines:** 17 recorded, 12 laid as recorded. One was replaced: Zurich is reached from Rottweil. Four were left out, because the goal does not need them.
- **Works:** 45 recorded, 30 bought, 5 had nothing alike for sale. The rest were not reached before the gold.
- **Trains:** 122 recorded, 104 bought. The rest were not reached.
- **Bonds:** all 10, four of them earlier than recorded.
- **Not given:** second tracks, and in this version share purchases.
- **Added by us:** four trains that carry only Weapons to Munich, and wooden bridges.

The fourth script also gives the bot's share purchases. It has a smaller safety margin, buys works earlier when a line is far off, and has the chairman buy extra shares after a bad year. These are our changes, not the bot's.

## How games are lost

**The shareholders can end the game.** In starts 4 and 5 the script held about $900,000 for a year or more, while the next line cost only a little more. The company stopped growing, and the chairman was fired.

**Waiting is what costs the game.** In starts 4 and 5 the line waited for was Bergamo–Verona. In start 2 an earlier script waited three years for Verona–Venice, with the same end. In start 1 the wait of 21 months for Bergamo–Verona left too little time for the weapons: all four cities were joined, and it became silver.

## Britain

*Britain* was won in gold in February 1851, in version 1.05. The bot won in rt3engine in October 1843. The goal is to join London and Edinburgh by the end of 1865, run trains at 12 miles per hour on average, and be the only railway left.

**This was not one clean run.** The game was stopped several times, the script was repaired, and the game went on from a save. The repairs were to the script only; no save was changed. In one branch the company was lost and the game was taken up again from an earlier save.

**The beginning is close to the recording.** The first four lines were laid in the months the bot recorded. Later the script fell behind: the last line between London and Edinburgh came in August 1844.

**The rivals decide the rest.** Shareholders vote on every offer, and chance has a part in it:

| Offer | A share | Worth | Answer |
| --- | ---: | ---: | --- |
| February 1841, the bot's own | $75 | $71 | Refused |
| March 1844 | $75 | $57 | Refused |
| March 1845 | $98 | $61 | Accepted: Birmingham & Northampton |
| May 1847 | $52 | $40 | Refused |
| January 1850 | $71 | $44 | Refused |
| January 1851 | $76 | $40 | Accepted: the last rival |

The first offer is the bot's. The others are ours, raised after each refusal. The rivals also change from start to start: the second one was Liverpool & Manchester in two starts, and Leeds & Kingston upon Hull in this game.

**The branch that was lost** shows the danger of waiting again. There the script did not bid for the second rival, held about $5,000,000 for ten years, and the chairman was fired after 1854.

**Three fresh starts, script unchanged, version 1.05: no gold.**

| Start | Result | Why |
| --- | --- | --- |
| 2 | Lost: the chairman was fired at the end of 1863 | Both rivals were bought by May 1850, but London and Edinburgh were never joined |
| 3 | Silver, at the end of 1865 | The cities were joined in August 1844 and one rival was bought. The other refused three offers, and then our script's next bid was more than the company could pay |
| 4 | Lost: the chairman was fired at the end of 1850 | Four times the script found no way to lay Preston–Dumfries, the last piece between London and Edinburgh |

In start 2 the bot's plan itself had a hole. The recording counts on the railway of Birmingham & Northampton, which the bot bought. In this start other rivals had opened, so the stretch between Birmingham and Manchester was missing. The script ticked off all its lines and did not notice. In start 3 the copy of the game used for planning hung twice, and the game went on from its own saves. So one offer that had been refused in August 1841 was not made again that month, and the rival sold in August 1843 for the bot's own price of $75.

So the script for *Britain* is not reliable. The one for *Crossing the Alps* is much further.

## What this means for the other wins

- **The method carries over, but each scenario needs work.** *Britain* needed new parts in the script: lines that begin anywhere, and offers to buy a rival.
- **The rule about connected track** also holds on *Alternate USA*, *California Island*, *Central Pacific*, *Chicago to New York*, *Dutchlantis*, *Go West!*, *Rhodes Unfinished*, *Southern Pacific*, *State of Germany* and *War Effort*. Of the recorded wins it touches *Central Pacific*, *Chicago to New York*, *Dutchlantis* and *Rhodes Unfinished* besides the Alps.
- **The other 21 wins were not tried.**
