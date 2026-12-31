# rt3engine-lab

Games of *Railroad Tycoon 3* that a computer player won, to watch for yourself, and the results of the experiments behind them.

The player is the bot of [rt3engine](https://github.com/diegoami/rt3engine), an open engine that plays *Railroad Tycoon 3* from your own copy of the game. The bot is an ordinary program, not a language model. It plays mostly by what a person sees in the window: the goals, prices, towns, industries and its own books. A check of 27 December found two things it reads that the window does not show a person: how many travellers want to go to each town, with their fares, before a line leads there; and the exact minutes and fuel of every locomotive over a line that is not laid yet. It also knows some numbers of the rules, such as how long passengers wait. What these are worth is being measured.

**Today's bot (version 11) has won a medal in 30 of the 41 scenarios in rt3engine: 18 gold, 8 silver, 4 bronze.** Earlier versions won gold in seven scenarios where this one has silver or bronze, four of these in a way that the original does not allow. [The table](#all-41-scenarios) has every scenario, with a recording of each win.

> **What this does not say:** that the bot plays as well in the original game. rt3engine is a rebuilt game, and these wins are wins *in it*. In the original, a script that follows the bot's plan has won gold on two scenarios, *Crossing the Alps* and *Britain*, in a few starts ([how sure that is](#a-win-in-the-original-game)); every other scenario is unchecked there. The bot itself has played two whole games in the original so far; both were lost, and neither counts, since the program that carries its orders there had faults. A test of that is being built, in our fork [OpenRT3_Lab](https://github.com/diegoami/OpenRT3_Lab): the same bot, the same kind of start, many games in each, judged by conditions written down before the first is played ([rt3engine#737](https://github.com/diegoami/rt3engine/issues/737)). Until then read every win and rate here as "in rt3engine".

## Watch a win

You need your own *Railroad Tycoon 3* with patch 1.05, and [Rust](https://rustup.rs/) to build the engine. **This repository holds nothing of the original game**: a recording is the scenario's name, the bot's orders, and why it gave them.

```sh
git clone https://github.com/diegoami/rt3engine.git
git clone https://github.com/diegoami/rt3engine-lab.git
cd rt3engine
cargo build --release -p rt3play
target/release/rt3play --watch ../rt3engine-lab/medals-version-11/russia --path "/path/to/Railroad Tycoon 3" --size 1024x768
```

On Windows, in PowerShell, the last line is:

```powershell
.\target\release\rt3play.exe --watch ..\rt3engine-lab\medals-version-11\russia --path "C:\Games\Railroad Tycoon 3" --size 1024x768
```

A bar over the map says what the bot does and why. You can pause, go slower and faster, look at every list, and **take over**: the game goes on as your own, and the recording stays as it is.

The game's data has to be the same as what the bot played on (English 1.05, as sold by GOG, is what it was tried with). The engine says so if it is not.

**Without typing:** on Windows, drop a recording's folder on `tools\play.cmd` of rt3engine. Or put this whole folder beside your saved games, `%APPDATA%\rt3engine\saves\rt3engine-lab`: *Recorded* on the start screen then lists every win.

## All 41 scenarios

Made on 30 December 2026 with version 11 of the bot, the one that rt3engine plays now, at level *Normal*, with the rivals that the map itself brings. **Best medal** is the best of the games that were played, and of equal medals the earliest. **In four games** counts gold / silver / bronze in four fresh starts, the same numbers 421 to 424 for every scenario; the best can be from another number. Four games are few: read them as a hint, not as a rate.

| Scenario | Best medal | Won in | Game no. | In four games | Gold by an earlier bot |
| --- | --- | --- | ---: | --- | --- |
| Alternate USA | none |  |  | 0 / 0 / 0 of 4 |  |
| [Argentina Opens Up](medals-version-11/argentina-opens-up) | **gold** | February 1901 | 422 | 2 / 2 / 0 of 4 | [gold, June 1899](wins/argentina-opens-up), game 102 |
| [Britain](medals-version-11/britain) | bronze | December 1865 | 422 | 0 / 0 / 4 of 4 | [gold, October 1843](wins/britain), game 45 |
| [British Isles](medals-version-11/british-isles) | **gold** | December 1846 | 422 | 2 / 1 / 0 of 4 | [gold, December 1844](wins/british-isles), game 52 |
| [California Island](medals-version-11/california-island) | silver | December 2080 | 422 | 0 / 1 / 3 of 4 |  |
| [Central Pacific](medals-version-11/central-pacific) | **gold** | October 1874 | 424 | 1 / 2 / 0 of 4 | [gold, January 1870](wins/central-pacific), game 50 † |
| [Chicago to New York](medals-version-11/chicago-to-new-york) | silver | December 1930 | 424 | 0 / 3 / 0 of 4 | [gold, June 1927](wins/chicago-to-new-york), game 45 † |
| [Coast to Coast](medals-version-11/coast-to-coast) | **gold** | April 1909 | 326 | 2 / 0 / 0 of 4 |  |
| [Crossing the Alps](medals-version-11/crossing-the-alps) | silver | December 1910 | 424 | 0 / 4 / 0 of 4 | [gold, November 1900](wins/crossing-the-alps), game 108 † |
| [Dutchlantis](medals-version-11/dutchlantis) | silver | December 2050 | 424 | 0 / 1 / 3 of 4 | [gold, December 2049](wins/dutchlantis), game 105 † |
| [East Coast, USA](medals-version-11/east-coast-usa) | **gold** | October 1848 | 424 | 3 / 0 / 1 of 4 | [gold, July 1841](wins/east-coast-usa), game 50 |
| [East of Mississippi](medals-version-11/east-of-mississippi) | bronze | December 2015 | 424 | 0 / 0 / 1 of 4 |  |
| [Eastern Canada](medals-version-11/eastern-canada) | **gold** | January 1913 | 422 | 1 / 0 / 2 of 4 | [gold, February 1910](wins/eastern-canada), game 104 |
| [Eastern China](medals-version-11/eastern-china) | **gold** | February 1980 | 326 | 1 / 0 / 0 of 4 | [gold, July 1979](wins/eastern-china), game 109 |
| France | none |  |  | 0 / 0 / 0 of 4 |  |
| [Germantown](medals-version-11/germantown) | **gold** | December 1873 | 424 | 2 / 0 / 1 of 4 | [gold, December 1872](wins/germantown), game 53 |
| [Germany](medals-version-11/germany) | silver | December 1902 | 424 | 0 / 1 / 3 of 4 |  |
| Go West! | the bot cannot play it |  |  |  |  |
| Greenland Growing | none |  |  | 0 / 0 / 0 of 4 |  |
| [Ireland](medals-version-11/ireland) | **gold** | December 1890 | 423 | 4 / 0 / 0 of 4 | [gold, December 1890](wins/ireland), game 10 |
| [Italy](medals-version-11/italy) | **gold** | January 1965 | 421 | 3 / 1 / 0 of 4 | [gold, November 1965](wins/italy), game 110 |
| [Japan Trembles](medals-version-11/japan-trembles) | bronze | December 1985 | 301 | 0 / 0 / 0 of 4 |  |
| [Louisiana](medals-version-11/louisiana) | **gold** | March 1894 | 421 | 2 / 0 / 0 of 4 | [gold, December 1894](wins/louisiana), game 103 |
| Mexico | none |  |  | 0 / 0 / 0 of 4 |  |
| [Mississippi Valley](medals-version-11/mississippi-valley) | silver | December 1925 | 423 | 0 / 2 / 1 of 4 | [gold, July 1923](wins/mississippi-valley), game 7 |
| [New Beginnings](medals-version-11/new-beginnings) | **gold** | November 2019 | 423 | 3 / 1 / 0 of 4 | [gold, September 2018](wins/new-beginnings), game 109 |
| Orient Express | none |  |  | 0 / 0 / 0 of 4 |  |
| [Pacific Coastal](medals-version-11/pacific-coastal) | **gold** | September 1981 | 423 | 3 / 0 / 1 of 4 |  |
| Pacific NW | none |  |  | 0 / 0 / 0 of 4 |  |
| Poland | none |  |  | 0 / 0 / 0 of 4 |  |
| [Rhodes Unfinished](medals-version-11/rhodes-unfinished) | silver | July 1929 | 422 | 0 / 1 / 0 of 4 | [gold, October 1926](wins/rhodes-unfinished), game 108 † |
| [Russia](medals-version-11/russia) | **gold** | September 1876 | 421 | 1 / 3 / 0 of 4 | [gold, May 1875](wins/russia), game 49 |
| [South East Australia](medals-version-11/south-east-australia) | silver | December 1975 | 424 | 0 / 2 / 1 of 4 | [gold, December 1971](wins/south-east-australia), game 107 |
| [South East USA](medals-version-11/south-east-usa) | **gold** | November 1846 | 301 | 2 / 2 / 0 of 4 | [gold, August 1845](wins/south-east-usa), game 11 |
| Southern Pacific | none |  |  | 0 / 0 / 0 of 4 |  |
| [Spanish Mainline](medals-version-11/spanish-mainline) | **gold** | December 1901 | 422 | 1 / 0 / 0 of 4 | [gold, December 1894](wins/spanish-mainline), game 105 |
| State of Germany | none |  |  | 0 / 0 / 0 of 4 |  |
| [Tex-Mex](medals-version-11/tex-mex) | bronze | December 2018 | 422 | 0 / 0 / 4 of 4 |  |
| [Texas Tea](medals-version-11/texas-tea) | **gold** | November 1915 | 422 | 1 / 0 / 0 of 4 | [gold, December 1917](wins/texas-tea), game 45 |
| [Third Republic](medals-version-11/third-republic) | **gold** | July 1884 | 421 | 4 / 0 / 0 of 4 | [gold, February 1883](wins/third-republic), game 105 |
| War Effort | the bot cannot play it |  |  |  |  |

† The original does not allow this win as it was played, [see below](#earlier-wins).

- **No medal yet:** Alternate USA, France, Greenland Growing, Mexico, Orient Express, Pacific NW, Poland, Southern Pacific, State of Germany. In *Alternate USA* only gold can be won at all, by a fault of the map itself.
- **The bot cannot play** *Go West!*, which has rules of its own, and *War Effort*, where nothing can be built.
- **Fewer golds than the list of 27 December had** does not say that the bot got worse, nor that it did not: new games go by other rules since. They begin as the original's do, no track can be laid over buildings, and rivals grow as the original's. The two lists cannot be compared.
- **Recorded again on 31 December 2026,** all thirty, with every medal and date as before: an older recording of *Pacific Coastal* parted on Windows, whose sines end in another last digit than Linux's ([rt3engine#757](https://github.com/diegoami/rt3engine/issues/757)). These reckon the same on every machine, and need rt3engine of 31 December or later. The older ones in `wins/` go by the platform's sines; on a Windows PC all 23 came to the same end.
- Every recording was played again from its orders and came to the same end.

**What version 11 does better than version 10:** it leaves its own track half way to a new town instead of laying a second line beside it. In the same four games of each scenario it won 38 golds, version 10 had 31. In five scenarios its best medal is a better one: *California Island*, *Dutchlantis* and *Germany* silver for bronze, *Eastern China* and *South East USA* gold for silver. The 30 recordings of version 10 are in this repository's history, at [`517a7857`](https://github.com/diegoami/rt3engine-lab/tree/517a7857/medals-version-10).

The same as a table for programs, with the bot's version and the end state of each game: [`results/scoreboard.tsv`](results/scoreboard.tsv).

## Earlier wins

The 23 recordings in [`wins/`](wins) are golds of the bot's versions of 27 December, under the rules that new games had then. They still open, and come to the same end.

**Is a win here a win in the original?** Not always. **Five of these earlier wins could not be had in the original as they were played:** *Central Pacific*, *Chicago to New York*, *Crossing the Alps*, *Dutchlantis* and *Rhodes Unfinished*. There every new track and station has to join the company's own once it has any, and this engine did not refuse a station that stands apart, so the bot built two stations first and the line between them. Found on 27 December 2026 in the running original; the rule and the bot's way of building are right since, and the bot has played the five again: version 11 won *Central Pacific* in gold, the other four in silver. For the others: the first three years of the *Crossing the Alps* win were laid by hand in the original, and the money came out alike. With twelve games of the original no difference is shown any more on the short line between near towns that once seemed 41 % richer here. Playing a whole win in the original is being worked on.

## A win in the original game

**[Crossing the Alps, year by year](guides/crossing-the-alps.md)**: how the bot's plan won gold in the original *Railroad Tycoon 3* 1.05, in one go, from January 1875 to June 1896, and how to follow it yourself. A script gave the orders and adapted them, since farms and houses stand elsewhere in each new game. The guide says what is the bot's and what is ours. ***Britain* was won there too,** in February 1851, though not in one clean run. **[Can the bot's wins be shown in the original game?](docs/walkthrough-in-the-original.md)** tells every way that was tried, what works, and why the exact orders do not.

**How sure is it?** The script of the guide won one of three fresh starts; in the other two the shareholders dismissed the chairman. A mended script then won all three of its fresh starts: April 1901, October 1907 and May 1910, the last of them continued by hand from its own saves without any order but closing a window. Six starts are few, so this is no rate.

## What is in a recording

| File | What it holds |
| --- | --- |
| `session.json` | the scenario, the game number, the versions of the rules, and a fingerprint of the end |
| `orders.jsonl` | every order the bot gave, and when |
| `decisions.json` | what it wrote down as it played |
| `result.json` | how it ended, and the goals |

## Results

`results/scoreboard.tsv` is the table above. `results/campaigns` has every game of the campaigns of 27 December (the 32 scenarios of that time, ten starts each). `results/trials` has games played without and with a new rule for the bot, from the same starts. What each trial asked and what came of it is in [the list of trials](https://github.com/diegoami/rt3engine/blob/main/docs/experiments-trials.md).

*Railroad Tycoon 3* belongs to its owners. This project is not connected with them.
