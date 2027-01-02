# Lookout

**A coach for Dota 2 that stays small.** It tells you what to buy, what to level, where to stand and what is about to happen, while you play. After the match it tells you what cost you most. Free, in beta.

### [Download for Windows](https://github.com/onezoft/lookout-downloads/releases/latest/download/Lookout.exe)

64-bit Windows 10 or 11. One file, nothing to install.

Website: [onezoft.github.io/lookout-downloads](https://onezoft.github.io/lookout-downloads/)

![Four of Lookout's cards: an item with the reason for it, the next skill point, a farm check at 10 minutes, and where to stand in a fight](cards.png)

## What it does

- **Before the match:** which hero to pick, if you let it read the picks from your screen, then starting items and the first skill points for your hero.
- **While you play:** the next item and why, the next skill point and talent, neutral items, rune and Roshan timers, and calls such as when to push or to back off.
- **Before a fight:** what to use first, on whom, and where to stand.
- **When you die:** what went wrong and what to do about it.
- **After the match:** what cost you most, how you compare with other players of your rank, whether you are getting better, and one habit to work on.
- **If you like:** ask a question by voice or by typing. Lookout itself answers about timers, items, skills and enemies. With your own key from Anthropic, who bill you for what you use, Claude answers the rest.

You choose how much of this you see, and every part can be turned off.

## Get started

1. Download `Lookout.exe` and run it.
2. Windows warns you, because the app isn't signed with a bought certificate. Choose **More info**, then **Run anyway**.
3. Follow the steps in its window to connect it to Dota 2: one launch option in Steam, and Borderless Window in Dota's video settings.

To see it first, press **Play the demo**.

**To update:** right-click Lookout's icon next to the clock and choose **Check for updates**. Your settings, recordings and summaries stay.

## What it touches

- What it knows about the match comes from Valve's official feed, Game State Integration. It never reads the game's memory and never sends the game any input. Nobody outside Valve can guarantee how Valve treats any app.
- It looks at your screen only if you ask it to. There are three switches, all off at first and all only for the pick phase: one reads your position, one reads the picked heroes, and one saves pictures on your PC.
- Your matches stay on your PC. It goes online for item pictures and the list of patches from Valve, for updates from this page, and for the voices or Claude if you turn those on.

This page only holds the finished app. Lookout isn't made or endorsed by Valve. Dota 2 is a trademark of Valve Corporation.
