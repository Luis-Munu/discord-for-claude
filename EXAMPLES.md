# Examples

Six real questions asked in one Claude Code session on 2026-12-08, and the answers the skill produced. Each question was handed to a subagent with a fixed request budget; two ran at a time. Together they used 57 Discord requests, with no rate limits. The request counts below come from the tool's own request log.

The questions are the user's own, lightly edited for clarity. The answers are condensed. Member names, message and channel IDs, invite links and local paths have been removed, and authors are described by role. The answers report what community posts said on that date; nothing here was verified beyond that, and it will go stale.

| # | Question | Requests |
|---|---|---|
| 1 | How to install a ROM hack | 5 |
| 2 | Latest news of a project | 4 |
| 3 | Latest news after a shutdown | 5 |
| 4 | Best toolchain for a specific GPU | 11 |
| 5 | Find, choose and download mods, with load order and install steps | 18 |
| 6 | A long multi-part setup question | 14 |

---

## 1. Installing a ROM hack

> How do I install and play the Pokémon Origin HeartGold EX:Vent ROM hack? Their Discord has the instructions.

**Answer** (5 requests: the channel list, the FAQ pins, two channel reads and the resources forum thread list)

The download is a patch, not a ROM. The current version is 0.1.3 (project lead, announcements channel, 2026-12-07).

1. Get a clean Pokémon HeartGold (USA) ROM.
2. Patch it in the browser with the project's web patcher, linked from the resources forum. It can be slow; close other tabs.
3. Play it in DeSmuME on PC. MelonDS and Drastic freeze (staff FAQ, 2026-12-01).
4. Give the save file the same name as the ROM. For updates, always patch a clean ROM again, never an already-patched one.

Not confirmed: the resources forum has a thread with optimal DeSmuME settings that was not opened, so no exact emulator settings.

---

## 2. Latest news of a project

> In the XYN Projects Discord, what's the latest news on their offline Lost Ark project?

**Answer** (4 requests: channel list, the project's devlog, two small channels)

The project is an offline, reverse-engineered build maintained by the server's owner. All news is in its devlog channel:

- **2026-11-27, patch 0.1.3:** over 4,000 quests work, with rewards and starter dungeon chains.
- **2026-11-27, patch 0.1.2:** knockback and stagger, monster factions, zone events and scripted scenes.
- **2026-11-22/23, v0.1.0 and v0.1.1:** first snapshot with offline play, character creation, monsters, bosses and raids, plus a launcher.

Nothing has been posted since 2026-11-27, and there is no release date or roadmap.

---

## 3. News after a shutdown

> What's the latest news in the Ascension Discord (the World of Warcraft private server) since they shut down?

**Answer** (5 requests, in two passes)

The first pass found that the newest post in the announcements channel was two months old, so the orchestrator sent the subagent back to check other channels before calling it "the latest".

- **Shutdown:** all realms closed around 2026-09-05, described as part of a mutual agreement with the rights holder (staff announcement, 2026-08-28).
- **What's next:** the project is becoming its own original MMO (2026-08-30). Players keep their accounts, past spending becomes a currency for founder cosmetics, and the existing launcher will update itself when a playable alpha is ready.
- **Since then:** two videos (2026-09-05 and 2026-10-04) and wordless teaser images and clips in a teasers channel, the newest on 2026-12-05.
- **Alpha:** no official date. Members in general chat said a small closed alpha was already running; reported as unconfirmed.

---

## 4. Best toolchain for a specific GPU

> In the RenoDX Discord (HDR and DLSS mods for PC games), what's the newest, most seamless set of tools for getting maximum performance and DLSS 5 on my RTX 3090? And what's the best modern optimization tool in general that works with my GPU?

**Answer** (11 requests: downloads channel, three thread openers, the tools forum, targeted searches)

The most seamless route is the community's all-in-one installer, RHI (ReShade HDR Installer, v2.9.6.6 posted that day). It installs and manages ReShade, RenoDX, the DLSS 5 files, a frame limiter, OptiScaler and driver settings in one tool, and it is the best all-round pick.

The manual route, from the framework author's steps in the downloads channel:

1. Install ReShade 6.8.0 with add-on support.
2. Put `nvngx_dlssnr.dll` next to the game's DLSS files and overwrite it with the patched build for RTX 20/30/40 (required on a 3090).
3. Copy `renodx-dlss.addon64` next to `ReShade.ini`. Don't use it together with the alternative "DLSS5 only" addon.

- **Performance:** no one had posted a DLSS 5 benchmark on a 3090. The patch makes 30-series usable at all (one report: a 3060 Ti went from about 1 fps to 21 fps).
- **Frame generation:** two community tools work on a 3090; one 3090 user reported 3x as the sweet spot.
- **Antivirus:** the server's pins warn that antivirus tools flag the mod.

Not confirmed: presets specific to a 3090, and real DLSS 5 frame rates on one.

---

## 5. Find, choose and download mods

> In the MHGU Mod Community Discord (mods for Monster Hunter Generations Ultimate), I want to install the HD mods, the tonfa and spike weapons, the extreme modes and a few other QoL mods. Which ones do you recommend, and what's the correct load order? I also need exact steps an agent can follow to install them, so the search has to download the right releases of the mods on its own. Autonomy is key. Include the Prowler Overhaul mod.

**Answer** (18 requests, plus downloads from the mods' public pages; 14 files, 750 MB)

The subagent worked out the vague terms from the server itself: "spike" is Magnet Spike, a weapon from another game in the series, and "extreme modes" most likely means the Extreme Styles mod. It also found that most of the requested mods only work on the game's PC port, not on emulators, which the orchestrator then confirmed against the user's actual install.

| Mod | Version | Downloaded to |
|---|---|---|
| HD Project Trimmed: main, monsters, button layout | 1.2 (2026-12-08) | `<downloads>/hd-project-*` |
| Extreme Styles: extreme styles for 6 weapons, plus Tonfa, Magnet Spike and extra monsters | build 2026-12-08 | `<downloads>/extreme-styles` |
| Magnet Spike + Tonfa (a separate mod) | 0.3.0-beta.1 | `<downloads>/magnet-spike-tonfa` |
| Prowler Overhaul | alpha 0.0.6 | `<downloads>/prowler-overhaul` |
| GU Rebalanced (required by Prowler Overhaul) | 9.0 | `<downloads>/gu-rebalanced` |
| Purple-lib, WishFinder, Faster Field Hunter | r35, r160, 1.5.1 | `<downloads>/...` |

- **Weapon mod:** use Extreme Styles alone. It already includes Tonfa and Magnet Spike, so the separate mod would duplicate them, and that one ships the same kind of executable patch as a mod the user already had installed.
- **QoL picks:** Purple-lib (options menu for the prowler mod), WishFinder and Faster Field Hunter. One other QoL mod was skipped because its author reported conflicts with Extreme Styles.

**Load order.** The community gives no full order. Only two rules are stated: Prowler Overhaul after GU Rebalanced (its README), and HD order doesn't matter on the PC port. Proposed order, labelled as inference:

1. GU Rebalanced
2. HD main, HD monsters, HD layout
3. Prowler Overhaul
4. Extreme Styles' three numbered folders, in their own order
5. Purple-lib, WishFinder, Faster Field Hunter

**Install steps for an agent:**

1. Back up the save and the game's `mods` folder.
2. Extract each archive with `7z x` to a staging folder.
3. Copy each folder that directly contains `romfs` into `<game>/mods/`.
4. Create `mods/load_order.txt` with one folder name per line in the order above (format unconfirmed beyond the one line the prowler README shows).
5. Start the game and check `log.txt` for each mod's load line.

**Risks reported before installing:**

- Two of the mods are alpha or beta, and their authors say to back up saves.
- GU Rebalanced is a full balance overhaul; compatibility with the user's existing mods is unknown.
- Prowler Overhaul and the HD layout change the same archive, so they may clash.
- The server's compatibility sheet is a shared document the tool could not read; it is the best place to confirm all of this.

---

## 6. A long multi-part question

> This is for the Fateless AI Discord. I want to install SkyrimNet, the mod that gives Skyrim's NPCs AI conversations, with as much of the setup automated as possible, and I have a few questions.
>
> My goals, in order of priority:
> 1. Talk to NPCs, and have them talk to each other.
> 2. Have NPCs react out loud to the world, to their own state (inventory, HP), to our relationship and to their relationships with other NPCs.
> 3. Same as 2, but with actions too: deciding to attack another NPC, healing someone, maybe crafting or trading.
> 4. Give NPCs orders, like "go there, talk to this NPC and persuade him to do this", or "go find this material, then give it to me or put it in this chest".
> 5. Build custom scenarios that actually play out, like talking about a vampire invasion and having vampires, guards and NPCs spawn and fight.
> 6. If possible, although it sounds hard, start and take part in large-scale wars, especially big fights with lots of NPCs.
> 7. Enrich the world as much as possible: have it generate custom quests that pop up at random as I walk into guilds or towns.
> 8. Avoid external GUIs and popups, or use them as little as possible.
>
> I know points 5, 6 and 7 probably aren't possible, and that's okay!
>
> What I'm not sure about:
> 1. Once SkyrimNet itself is set up, which plugins fit my goals best? I've seen SeverActions, Adventurers Guild and a few engines (Intel, Political; I'm not sure how they differ).
> 2. Do plugins update themselves, or should I check their GitHub or Discord pages regularly?
> 3. Which models do people recommend for starting out as cheaply as possible? I was thinking of an LLM through OpenRouter (something like DeepSeek 4.1 Lite), with STT and TTS running locally on the default models.
> 4. Any other mods you'd recommend? I'm starting from vanilla Skyrim, but I wouldn't mind adding some mods to bring it up to 2026 standards.

**Answer** (14 requests on Discord; the requirements and current release came from the project's public GitHub page, at no cost to the Discord budget)

**Install.** The latest release is 1.4.2, on Nexus or GitHub. There is no one-click installer and no modlist that bundles it. Requirements per the README:

- Skyrim SE/AE or VR
- SKSE and Address Library
- powerofthree's Papyrus Extender, PapyrusUtil and powerofthree's Tweaks
- Prisma UI with Media Keys Fix, or Magelight UI
- the latest Visual C++ redistributable

Install it with a mod manager, launch through SKSE, open `localhost:8080` and follow the setup wizard.

| Goal | Covered by |
|---|---|
| 1. Talk to NPCs, NPCs talk to each other | Base mod |
| 2. React to world, state, relationships | Base mod, likely partly (not confirmed) |
| 3. Take actions | SeverActions 4.9.3 |
| 4. Give orders | SeverActions (follow, travel, craft, fetch); persuading another NPC is unconfirmed |
| 5. Custom scenarios that spawn | Unconfirmed; IntelEngine or Narrative Engine are the ones to check |
| 6. Large wars | Partly: Political Engine 0.8 (experimental), Conquest of SkyrimNet |
| 7. Auto-generated quests | Partly: IntelEngine 4.1.1, plus Adventurers Guild (fixed quests) |
| 8. No external GUI | Not fully: setup needs the browser dashboard; Magelight UI shows it in-game |

**The four questions:**

1. **Plugins:** start with SeverActions and IntelEngine. IntelEngine is an "AI dungeon master" for NPC autonomy, stories and quests; Political Engine is faction-level diplomacy and war. Adventurers Guild is a content mod, not an engine.
2. **Updates:** nothing found says plugins auto-update. Treat it as manual and watch the plugin announcements channel, where a bot posts every plugin update.
3. **Models:** the common cheap pick is `deepseek/deepseek-v4.1-flash` on OpenRouter, often paired with `google/gemma-4-31b-it`. Opinions on it are mixed, and staff advise against thinking models because they are slow. The setup wizard also has Budget, Balanced and Performance presets. Local TTS and STT work: PocketTTS is bundled as the default and Whisper handles speech recognition.
4. **Other mods:** no staff list and no incompatibility list turned up, so no grounded recommendation.
