# rt3engine-lab

Games of *Railroad Tycoon 3* that a computer player won, to watch for yourself, and the results of the experiments behind them.

The player is the bot of [rt3engine](https://github.com/diegoami/rt3engine), an open engine that plays *Railroad Tycoon 3* from your own copy of the game. The bot is an ordinary program, not a language model. It plays mostly by what a person sees in the window: the goals, prices, towns, industries and its own books. A check of 27 December found two things it reads that the window does not show a person: how many travellers want to go to each town, with their fares, before a line leads there; and the exact minutes and fuel of every locomotive over a line that is not laid yet. It also knows some numbers of the rules, such as how long passengers wait. What these are worth is being measured.

**23 of the 32 scenarios are won in gold in rt3engine**, five of them in a way that the original does not allow ([below](#the-wins)).

> **What this does not say:** that the bot plays as well in the original game. rt3engine is a rebuilt game, and these wins are wins *in it*. In the original, a script that follows the bot's plan has won gold on two scenarios, *Crossing the Alps* and *Britain*, in a few starts ([how sure that is](#a-win-in-the-original-game)); the other 21 are unchecked there. The bot itself has not yet played the original. A test of that is being built, in our fork [OpenRT3_Lab](https://github.com/diegoami/OpenRT3_Lab): the same bot, the same kind of start, many games in each, judged by conditions written down before the first is played ([rt3engine#737](https://github.com/diegoami/rt3engine/issues/737)). Until then read every win and rate here as "in rt3engine".

## Watch a win

You need your own *Railroad Tycoon 3* with patch 1.05, and [Rust](https://rustup.rs/) to build the engine. **This repository holds nothing of the original game**: a recording is the scenario's name, the bot's orders, and why it gave them.

```sh
git clone https://github.com/diegoami/rt3engine.git
git clone https://github.com/diegoami/rt3engine-lab.git
cd rt3engine
cargo build --release -p rt3play
target/release/rt3play --watch ../rt3engine-lab/wins/britain --path "/path/to/Railroad Tycoon 3" --size 1024x768
```

On Windows, in PowerShell, the last line is:

```powershell
.\target\release\rt3play.exe --watch ..\rt3engine-lab\wins\britain --path "C:\Games\Railroad Tycoon 3" --size 1024x768
```

A bar over the map says what the bot does and why. You can pause, go slower and faster, look at every list, and **take over**: the game goes on as your own, and the recording stays as it is.

The game's data has to be the same as what the bot played on (English 1.05, as sold by GOG, is what it was tried with). The engine says so if it is not. It has not been tried on native Windows yet.

## The wins

The earliest recorded gold of each scenario. The last column says how often the bot of 27 December 2026 won it in gold in rt3engine, of ten fresh starts.

| Scenario | Won in | Game number | Orders | Bot's version | Golds in 10 |
| --- | --- | ---: | ---: | --- | ---: |
| [Argentina Opens Up](wins/argentina-opens-up) | June 1899 | 102 | 1,511 | `81b6df21` | 7 |
| [Britain](wins/britain) | October 1843 | 45 | 273 | `bd15790a` | 0 |
| [British Isles](wins/british-isles) | December 1844 | 52 | 1,095 | `6410d4b8` | 5 |
| [Central Pacific](wins/central-pacific) | January 1870 | 50 | 696 | `6410d4b8` | 7 |
| [Chicago to New York](wins/chicago-to-new-york) | June 1927 | 45 | 1,537 | `bd15790a` | 3 |
| [Crossing the Alps](wins/crossing-the-alps) | November 1900 | 108 | 750 | `81b6df21` | 9 |
| [Dutchlantis](wins/dutchlantis) | December 2049 | 105 | 1,260 | `81b6df21` | 1 |
| [East Coast, USA](wins/east-coast-usa) | July 1841 | 50 | 715 | `bd15790a` | 10 |
| [Eastern Canada](wins/eastern-canada) | February 1910 | 104 | 903 | `81b6df21` | 10 |
| [Eastern China](wins/eastern-china) | July 1979 | 109 | 1,763 | `81b6df21` | 2 |
| [Germantown](wins/germantown) | December 1872 | 53 | 1,691 | `6410d4b8` | 1 |
| [Ireland](wins/ireland) | December 1890 | 10 | 1,275 | `024a7a67` | 10 |
| [Italy](wins/italy) | November 1965 | 110 | 1,149 | `81b6df21` | 9 |
| [Louisiana](wins/louisiana) | December 1894 | 103 | 2,014 | `81b6df21` | 9 |
| [Mississippi Valley](wins/mississippi-valley) | July 1923 | 7 | 1,520 | `024a7a67` | 7 |
| [New Beginnings](wins/new-beginnings) | September 2018 | 109 | 1,002 | `81b6df21` | 6 |
| [Rhodes Unfinished](wins/rhodes-unfinished) | October 1926 | 108 | 1,324 | `81b6df21` | 1 |
| [Russia](wins/russia) | May 1875 | 49 | 1,652 | `6410d4b8` | 2 |
| [South East Australia](wins/south-east-australia) | December 1971 | 107 | 1,354 | `81b6df21` | 2 |
| [South East USA](wins/south-east-usa) | August 1845 | 11 | 859 | `024a7a67` | 8 |
| [Spanish Mainline](wins/spanish-mainline) | December 1894 | 105 | 1,709 | `81b6df21` | 5 |
| [Texas Tea](wins/texas-tea) | December 1917 | 45 | 1,717 | `bd15790a` | 1 |
| [Third Republic](wins/third-republic) | February 1883 | 105 | 780 | `81b6df21` | 10 |

Every one was played again with a later engine (a2c775a, 27 December 2026) and came to the very same state.

**Not won in gold by this bot:** California Island, Coast to Coast, East of Mississippi, Germany, Japan Trembles, Orient Express, Pacific NW, Poland, Tex-Mex. The list is kept up to date in [an issue of rt3engine](https://github.com/diegoami/rt3engine/issues/657).

**Is a win here a win in the original?** Not always. **Five of these wins could not be had in the original as they were played:** *Central Pacific*, *Chicago to New York*, *Crossing the Alps*, *Dutchlantis* and *Rhodes Unfinished*. There every new track and station has to join the company's own once it has any, and this engine did not refuse a station that stands apart, so the bot built two stations first and the line between them. Found on 27 December 2026 in the running original; the rule and the bot's way of building are being put right, and the five will be played again. For the others: the first three years of the *Crossing the Alps* win were laid by hand in the original, and the money came out alike. With twelve games of the original no difference is shown any more on the short line between near towns that once seemed 41 % richer here. Playing a whole win in the original is being worked on.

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

`results/campaigns` has every game of the campaigns (all 32 scenarios, ten starts each). `results/trials` has games played without and with a new rule for the bot, from the same starts. What each trial asked and what came of it is in [the list of trials](https://github.com/diegoami/rt3engine/blob/main/docs/experiments-trials.md).

*Railroad Tycoon 3* belongs to its owners. This project is not connected with them.
