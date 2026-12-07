# Jodi's Skin - Water on Jodi 1.0

**Water on Jodi in *The Killing Antidote*: wet, glossy skin, beads that form and run, streams down her body, drops that hang and fall from her chin and fingertips, wet hair and clothes. Make her as wet as you like on any map, or let the rain of Jodi's Sky soak her. All set from AltUI.**

> **Jodi's Skin works on its own** (Wetness on demand, on every map) **or together with [Jodi's Sky](https://github.com/BenenG47/JodisSky)** (the rain soaks her, the wind sways the drips).

Water used to be part of Jodi's Sky. Since Jodi's Sky 5.0 it is its own mod, so you can have a wet Jodi without any weather mod - after a shower, a fight, a workout, or just because.

![Jodi in the desert sun, shielding her eyes, her skin glistening with sweat beads and drops - no rain needed](images/desert.png)

---

## What it does

- **Wetness on demand (0-100 %)**, on every map: she gets wet slowly up to fully soaked, and dries slowly when you lower it again. Wetness wets her **skin**; her hair and clothes get wet only in the rain.
- **Sweat feed:** how much that wetness also forms beads, drops and threads, the way rain does (100 % = like full rain, 0 % = only a wet sheen, streams and a few drops).
- **With Jodi's Sky:** out in the rain she gets soaked, with rings where the drops hit, water on her clothes and in her hair; the wind sways the drips and snaps their threads. Whichever is wetter wins: the rain or your Wetness.
- **Snow:** Jodi's Sky's snow doesn't make her wet: the flakes settle in her hair and melt away.
- **The look:** wet, glossy skin; beads that grow, slide and leave a trail; streams that run down her body; **drips** that hang, swing and fall from her chin, nose, nipples, elbows, knees, toes and fingertips (you pick the spots), with thin water threads; **drips from her hair tips**, remembered per hairstyle; **wet hair**, darker and glossier.
- **Rain washes blood & dirt** off her skin (with Jodi's Sky's rain), down to a level and at a speed you choose. A new wound still bleeds.
- **Keep wetness between maps:** she arrives as wet as she left, and stays wet in the main menu and the loading screen.
- **Quick wheel:** **Soak** (Wetness 100 %) and **Dry off** (Wetness 0, she dries visibly), with icons, in AltUI's *Actions* list.

---

## Requirements

1. **[Blueprint Loader](https://www.nexusmods.com/thekillingantidote/mods/994)**: starts the mod in the game.
2. **[AltUI](https://www.nexusmods.com/thekillingantidote/mods/988) 3.0 or newer**: the settings page and the quick wheel.
   Without AltUI the mod still applies your last saved settings; you just can't change them.

No UE4SS needed. **Optional:** [Jodi's Sky](https://github.com/BenenG47/JodisSky) for the rain (and the weather, day and night, the street...).

---

## Installation

Copy `JodisSkin.pak` into the game's `TheKillingAntidote\Mods\` folder (the game must be closed).

**Coming from Jodi's Sky 4.2?** Update Jodi's Sky to the latest version and add Jodi's Skin. The first time both run, your 4.2 water settings move over to Jodi's Skin by themselves (once). The hair drip spots per hairstyle don't: place them again once.

**Uninstall:** delete `JodisSkin.pak`. Its settings live in `%LOCALAPPDATA%\TheKillingAntidote\Saved\SaveGames\JodisSkin.sav` and can be deleted too.

---

## The settings page

Open AltUI's **Mods** tab, then **Jodi's Skin**. The **Now** line at the top says what the mod is doing. Every tab ends with **Reset this tab's sliders** and **Reset this tab (sliders and switches)**, and the first tab with **Reset ALL tabs**; with AltUI's "+" you can save any combination as your own preset tile.

**Settings guide (PDF):** every tab explained, group by group - [JodisSkin_1.0_Settings_Guide.pdf](JodisSkin_1.0_Settings_Guide.pdf).

### Water on Jodi

- **General:** **Wetness (%)** and **Sweat feed**; **Water on clothes** and **Water on hair** (off = no water on them at all, even in the rain); *Wet skin*; *Keep wetness between maps*; **Water strength** (all the water on her: beads, streams, rings, shine and drips - 0 % = none at all); *Getting wet* and *Drying time*; *Skin gloss in rain*.
- **Rings** (where raindrops hit), **Beads**, **Streams**, **Clothes water**, **Hair water**, **Wet hair** (darker, glossier).
- **Rain washes blood & dirt:** *Washes down to* and *Washing speed*.
- **Drips:** on / off, *Drips only up close* (they run while the camera is near her - on by default, a big frame-rate gain), *Drip flow*, *Drop size*, *Drips follow the rain*. **Drip spots:** which ones drip, and how many fingers per hand.
- **Wind on drips** (with Jodi's Sky): gusts on drips, how much the wind pushes them, the wind shield under a spot, threads snapping in the wind.

### Water: fine-tuning

Everything about the hanging and falling drops, the threads, the drops' look, beads and streams, and each drip spot's exact place. Folded by default; the defaults are tuned already.

### Hair drips

Drips from the tips of her hair: up to five spots per hairstyle, remembered per hairstyle (*Spots for* shows which one), with a button to reset the current hairstyle's spots.

---

## Good to know

- It works on **every map**, alone or with Jodi's Sky. With nothing to show (dry, Wetness 0, no rain), it stays idle.
- **Light on your PC:** whatever you switch off is not even loaded. The drips are the heaviest part, which is why they run only up close by default.
- It leaves **AltUI's oiled skin** and the game's shower alone: oil never counts as water, and the shine doesn't flicker.
- **Not with Jodi's Sky 4.2 - ALL IN ONE** (an old version that draws its own water): next to it, Jodi's Skin switches its water off and asks you to update.

---

## Credits

- **BenenG47**: the mod.
- **Zyiakk**: [AltUI](https://github.com/Zyiakk/AltUI), whose Mods tab and quick wheel give Jodi's Skin its page.
- **The Blueprint Loader's author**: [Blueprint Loader](https://www.nexusmods.com/thekillingantidote/mods/994).
- **[Claude](https://claude.ai)** (Anthropic's AI): for doing most of the work.
