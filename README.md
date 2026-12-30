🌐 **Language / Язык / 言語 / 语言 / 언어:** 🇬🇧 [English](./README.md) | 🇷🇺 [Русский](./README.ru.md) | 🇯🇵 [日本語](./README.ja.md) | 🇨🇳 [简体中文](./README.zh-CN.md) | 🇹🇼 [繁體中文](./README.zh-TW.md) | 🇰🇷 [한국어](./README.ko.md)
---



# 🗺️ FTB Quests — Quest Generator

A web-based tool (online generator) for quickly creating questlines, chapters, geometric layouts, and rewards for the **Minecraft FTB Quests** mod. Works directly in your browser with automatic HEX-ID generation, difficulty scaling, and one-click `.zip` export.

> 💡 **Offline Mode:** To use the generator without an internet connection, go to the **Releases** section and download the archive — or simply open the live web page in your browser, **right-click**, select **"Save as..."** (HTML), and run the saved file locally on your PC anytime.



* **Author:** [picadoni](https://github.com/picadoni)
* **License:** "Absolute" Version License Agreement (Charityware) — see [`LICENSE`](./LICENSE) for details.
* **Third-Party Licenses:** MIT, CC-BY 4.0 & CC0 1.0 — see [`THIRD_PARTY_LICENSES.txt`](./THIRD_PARTY_LICENSES.txt) for details.


---

## 🚀 Development History & Changelog

### 🗺️ FTB Quests — Quest Generator: Earth (Version 2.0 — Standard) [🚀 Launch](https://picadoni.github.io/ftb-quests-generator/2.0-Standard/)
**Status:** In Development (Test Build)

**Updates:**

* **Mod Manager & Dump Importer:** Added a modal window with a dump parser (a list of all items and fluids from your modpack).
* **Convenient Navigation:** Includes category filtering (items, fluids, etc.) and a global search bar by name.
* **Dump Guide:** Added instructions on how to export a dump and a link to the recommended mod (which preserves readable item names so you don't have to guess from raw IDs).
* **📖 Story & Eras (Pseudo-AI):** Generation of story-driven questlines *(work in progress, feature not yet active)*.
* **New Logic Toggle:** Allows reverting the generation logic back to version 1.7 ("chaos mode").
* **Reward Chests Toggle:** Option to disable reward chests for pure hardcore mode.
* **UI Cleanup:** All modal windows have been properly named to match their roles in the generator.

> ⚠️ **Language Note:** Localization into other languages is not ready yet — only **Russian** is currently available in this test build.
>
> 💡 **Note:** Music and the pixel cat are available only in the **Extended** edition. The Standard edition is a lightweight version for those who want pure functionality without extra decor.

---

### 🗺️ FTB Quests — Quest Generator: Earth (Version 2.0 — Extended) [🚀 Launch](https://picadoni.github.io/ftb-quests-generator/2.0-Extended/)
**Status:** In Development (Test Build)

**Updates:**

* Includes all features from the Standard edition.
* Restored chibi characters from version 0.4 (previously removed due to code/core instability) *(in progress — coming after the full release of Standard 2.0)*.
* Added a background music track *(in progress — coming after the full release of Standard 2.0)*.
* Added a custom starting background artwork previously drawn for another project *(in progress — coming after the full release of Standard 2.0)*.

> 💡 **Note:** Music and the pixel cat are exclusive to this edition.

> *Earth — for some it is Paradise, and for others it is Hell. It is multifaceted and multilayered: on the surface there is one thing, while beneath the layers of soil, deep in the depths, lies something completely different... And, perhaps...*

---

### 🗺️ FTB Quests — Quest Generator — Moon (Version 1.9) [🚀 Launch](https://picadoni.github.io/ftb-quests-generator/1.9/)
* **Updates:**
  * Added a program icon/favicon (just like full-fledged websites).
  * Added previously missing items — wooden and stone tools and weapons.
  * Expanded the selection of rewards and tasks according to the built-in item dictionary: now any item can be assigned as a reward, just like in tasks.
  * Optimized the code and quest generation logic.
  * Removed technical blocks and unobtainable items from the task pool.
  * Added quick search (input filter) by item, mob, or stat name for both tasks and rewards.
  * Added a quick page scroll button (top / center / bottom).
  * Added the ability to rename already generated quests.
  * Added a toggle checkbox to enable/disable adding a reward loot crate to each quest in the "Generation & Progression Logic" window (enabled by default).

* **Changed:**
  * "Target Amount" field: added quick adjustment buttons and manual input for any custom number without previous limits.
  * Language/flag selection is now tucked behind a globe icon, displaying the currently selected flag next to it.

* **Fixes:**
  * Fixed an old bug with dye selection: all colors now work properly instead of constantly turning into ink sacs.
  * Fixed reward logic, removed rigid reward caps for the "I AM THE JUDGE" difficulty, and updated prize progression.

* **Note:**
Starting with version 2.0, the project will split into an Extended edition and a Standard edition.
The Standard edition will include everything from 1.7, while the Extended edition will feature the kitty, music, and expanded content; it will be available on GitHub and possibly on CurseForge.
Please also note that the Extended edition may include mods that did not (and will not) make it into the Standard edition. Release of the Extended edition on PlanetMinecraft (PMC) will be upon request/comment on the post!

> *The Moon is the night sun. While the Sun shines by day and gives warmth, the Moon shines by night: illuminating meadows and fields, revealing what is hidden in the dark. For without the Moon, there would be no light in the night…*

---

### 🗺️ FTB Quests Quest Generator — Sun (version 1.8) — [🚀 Launch](https://picadoni.github.io/ftb-quests-generator/1.8/)
* **Updates:**
  * **Generation & Progression Logic:**
    1. Questline difficulty and progression curve: added 5 buttons to choose the quest behavior logic.
    2. Reward logic and balance: implemented 3 selectable modes.
    3. Content pool: Vanilla / Mods (currently unavailable, in development).
    4. Improved reward logic: expanded the item pool, removed duplicates and repetitive experience bottles.
    5. Fixed "Pandora's Crate" — it now properly generates loot and localized names in all languages.
  * **Technical Part:**
    * Fixed code bugs, removed duplicates and dead code (while reviving features that previously could not function).
    * Fixed reward synchronization between browser cards and `.snbt` files in-game.
    * Fixed item count output in tasks (`count`) for accurate stack display in FTB Quests 1.12.2.
    * Fixed default chapter title synchronization when switching languages and reloading the page.
  * **Interface, Themes & Localization:**
    * Added a Theme & Fine Color Studio with presets and color pickers (customize the look to your taste).
    * Added quick theme presets for the generator (3 ready-made options or manual tuning).
    * Updated localization: translated new features and windows into all supported languages.
    * Added a "Third-Party Code" tab to the license modal featuring the MIT license for the pixel cat, a link to the author's GitHub, and licenses for the music tracks.
    * Expanded Korean localization: added missing translations for interface tooltips.
  * **Easter Eggs & Decor:**
    * Added a fun pixel cat (`oneko.js`) chasing the cursor — straight from the 80s–90s Japanese NEC PC-9801 computers.
    * Added a basket button in the header to send the cat to sleep at any time so it doesn't get in the way.
  * **Audio:**
    * Added 2 background music tracks (embedded in HTML for offline playback):
      1. Cheers For Starlight by Chloe Wolfe / Chad Wolfe (OpenGameArt.org) — CC-BY 4.0 license (Creative Commons Attribution 4.0).
      2. PYNCHON by James Gargette / cinameng (OpenGameArt.org) — CC0 1.0 license (Public Domain).

> *The Sun — the beginning and the end, what is seen for the first time in life and what is seen for the last time… The Sun is life and meadows bathed in warm rays, a place that can rightfully be called paradise, or perhaps…*

---

### 🗺️ FTB Quest Generator — Mars (Version 1.7) — [🚀 Launch](https://picadoni.github.io/ftb-quests-generator/1.7/)
* **Updates:**
  * Graphical interface for viewing and editing quest connections (interactive dependency map).
  * Added support for choosing quest node shapes when building quests (9 presets).
  * Added Korean language support (🇰🇷 한국어).
  * Updated all existing localization languages (English, Japanese, Simplified & Traditional Chinese).
  * Added full localization for all menus (reward crate setup and dependency map).
  * Updated localization for quest targets and dropdown menus.
  * Added a modal window displaying the "Absolute" (Charityware) license agreement in all supported languages.

> *Mars is a distant red planet. In ancient times, the Romans and Greeks considered it the planet of the god of war, whose crimson color came from endless battles. Yet from another perspective, it is red like blood — and without blood, just like without living connections in this update, no world and no universe can exist…!*

---

### 🗺️ FTB Quest Generator — Spaceport (Version 1.6) — [🚀 Launch](https://picadoni.github.io/ftb-quests-generator/1.6/)
* **Updates:**
  * **Reward List:** Added a modal window with preset rewards and reward chests, or custom configuration.
  * Expanded reward functionality *(currently in testing — under active development, though already running stably with no crashes observed)*.
  * Added all vanilla Minecraft items and blocks (including potion effects, potions, and food).
  * Expanded chest variants *(currently in testing / under development)*.
  * Added potion effects *(implemented, currently in testing)*.
  * Added item search for chest rewards.
  * Added renaming and manual selection features for the Pandora Chest.
  * Added manual reward selection mode for chests.

Youtube video - https://youtu.be/75AIwFYsQ3Q

> *Spaceport — as the name suggests, it is a hub for loading and unloading spaceships, shuttles, and interdimensional rockets. In any case, it is the very place that determines the success of spaceflights and serves as the heart of logistics upon which everything depends...!*

---

### 🗺️ FTB Quest Generator — Saturn (Version 1.5) — [🚀 Launch](https://picadoni.github.io/ftb-quests-generator/1.5/)
* **Updates:**
  * Added a reward chest.
  * Added a more generous amount of rewards.
  * Refined the difficulty system and the reward system.
  * **Fixes:** Fixed an issue with reward and difficulty selection — everything now works properly.

> *Saturn — something beautiful and hard to reach due to the barrier of rings around its orbit, as well as its remoteness across many light-years...*

---

### 🗺️ FTB Quest Generator — Hyperjump (Version 1.4) — [🚀 Launch](https://picadoni.github.io/ftb-quests-generator/1.4/)
* **Updates:**
  * Complete rewrite of geometric shapes, as previously only 11 out of 34 worked properly.
  * Added a manual mode toggle button for rewards and quests (triggered by clicking the medal icon).
  * Added a reward and quest indicator for manual control.
  * Added a reward column (previously missing, so the generator didn't display quest rewards).
  * *Known Issue:* Rewards did not change regardless of reward or difficulty selection *(fixed in 1.5)*.

> *Hyperjump — because precision and speed determine survival when a planet's gravity pulls ships inward, or simply when escaping or pursuing someone in deep space. "Hyperjump" can also be interpreted differently — as the rapid, high-speed evolution of something or someone...!*

---

### 🗺️ FTB Quest Generator — Stardust (Version 1.3) — [🚀 Launch](https://picadoni.github.io/ftb-quests-generator/1.3/)
* **Updates:**
  * Added integration notes for **CustomNPCs**.
  * Added visual effects:
    * Cherry Blossom (Sakura)
    * Snow
    * Rain
    * Fireworks
    * Autumn Leaf Fall
    * Summer Leaf Fall
    * Cancel / Close Effects
  * Expanded multi-language translations (titles and the CustomNPCs integration guide/notes).
  * **Fixes:** Fixed the window transparency issue — transparency now saves properly, though as a safety measure it cannot be set below level `2` *(this is a built-in safeguard, not a bug)*.

> *Stardust — what settles on planets and stars as cosmic dust. If you think about it, it is like falling petals or snowflakes drifting down from deep space and the Universe, settling onto worlds and stars...*

---

### 🗺️ FTB Quest Generator — Photon (Version 1.2) — [🚀 Launch](https://picadoni.github.io/ftb-quests-generator/1.2/)
* **Updates (New Features):**
  * Set a custom background image.
  * Remove the custom background image.
  * Window transparency *(worked, though not entirely properly)*.
  * *Known Issue:* Transparency reset after reloading the page, while the custom background image was saved since the first two features were already finalized.

> *Photon — something that exists and yet does not; we know what a photon is, yet few have ever seen one (much like seeing a leprechaun or a fairy in real life). It is a micro-particle of our Universe and the world as a whole, without which nothing would exist — not merely a part of the world, but one of its pillars and foundations...!*

---

### 🗺️ FTB Quest Generator — Jupiter (Version 1.1) — [🚀 Launch](https://picadoni.github.io/ftb-quests-generator/1.1/)
* **Updates:**
  * Unlocked all quest layout presets (how the quest tree looks inside the game).
  * Added a modal window to contact the author regarding various questions.
  * Updated translations for all supported languages.

> *We know it as Jupiter from astronomy or astrology, yet no one has ever been there to say for certain whether it truly is Jupiter — for if that planet has inhabitants, they surely call their world by a very different name than we do...*

---

### 🗺️ FTB Quest Generator — Supernova (Version 1.0) — [🚀 Launch](https://picadoni.github.io/ftb-quests-generator/1.0/)
* **Updates:**
  * Added a Geometry tab/button with 10 initial layout shapes:
    1. **Ruler** *(creates a classic single-line quest chain)*
    2. **Zig-Zag** *("Smart Snake")*
    3. **Sine Wave** *(mathematical wave)*
    4. **Steps / Upward Graph**
    5. **Arc / Hunter's Bow**
    6. **Diamond** *(branching and converging)*
    7. **Spiral** *(Galaxy)*
    8. **Square Frame** *(along the perimeter)*
    9. **Triangle** *(Pyramid)*
    10. **Honeycomb** *(Hexagon)*
  * *Other shapes/presets are in development (34 planned initially, with more possible later).*
  * Added future placeholders/templates for: Magic Mods, Japanese Mods, Industrial Mods.

Youtube video - https://youtu.be/EVXj0tTaYNk

> *Supernova — essentially a flash, the moment of birth or oblivion/death of a star or planet. In our case, it is the collision of two interests, desires, and aspirations that sparked this very supernova — born and expanding right now...!*

---

### 🗺️ FTB Quest Generator — Mercury (Version 0.9) — [🚀 Launch](https://picadoni.github.io/ftb-quests-generator/0.9/)
* **Updates:**
  * Code update and optimization, improved stability.
  * Updated quests and rewards.

> *Mercury — something unusual and distant, yet an integral part of the Solar System, astronomy, and the galaxy.*

---

### 🗺️ FTB Quests — Quest Generator Comet (Version 0.8) — [🚀 Launch](https://picadoni.github.io/ftb-quests-generator/0.8/)
* **Updates & Fixes:**
  * Code update and optimization.
  * Fixed missing icons on quests.
  * Fixed the icon on the "Blocks & Building" button.
  * Fixed minor inaccuracies.

> *Comet — because it is a fragment of something greater, something just being born or long ceased to exist, hurtling through space at tremendous speed, carrying traces of ancient civilizations (or perhaps even serving as a bastion or ark for survivors) as a reminder that nothing lasts forever.*

---

### 🗺️ FTB Quests — Generator Asteroid (Version 0.7) — [🚀 Launch](https://picadoni.github.io/ftb-quests-generator/0.7/)
* **Updates:**
  * Code and feature update.
  * Added a difficulty slider — quest rewards now scale based on the chosen difficulty level:
    1. Baby
    2. Very Easy
    3. Easy
    4. Normal
    5. Hard
    6. Very Hard
    7. Hardcore
    8. I AM THE JUDGE

> *Asteroid — because it is a piece of something greater, something just being born or long ceased to exist, hurtling through space at tremendous speed, carrying traces of ancient civilizations as a reminder that nothing lasts forever.*

---

### 🗺️ FTB Quests — Quest Generator World (Version 0.6) — [🚀 Launch](https://picadoni.github.io/ftb-quests-generator/0.6/)
* **Updates:**
  * A massive — truly huge — code overhaul: previously a builder, it has now evolved into a full-fledged quest generator.
  * Added the Quest Generator engine.
  * Added one-click download of all files in a single `.zip` archive.
  * Full support for 4 languages *(in addition to Russian, which was supported from the start)*:
    * English
    * Japanese
    * Chinese (Traditional)
    * Chinese (Simplified)

> *World — because the core was expanded and support for 4 new languages was added so players around the globe could use it.*


---

### 🗺️ FTB Quests — Quest Builder Waterfall (Version 0.5) — [🚀 Launch](https://picadoni.github.io/ftb-quests-generator/0.5/)
* **Updates:**
  * The first quest builder with rewards.
  * Added category buttons: Random Quest Generation, Building & Blocks, Tools, Player Stats.
  * Added a slider to choose the length of a random quest chain (from 3 to 52 quests).
  * Direct stream download of all files without archiving.
  * Added a template function for generating quest chapter titles (not many templates yet, but they are there).

> *Waterfall — water flows in only one direction, just like the data of this builder: no one is able to turn it back...!*

---

### 🗺️ FTB Quests — Interactive Builder Prototype (Version 0.4) — [🚀 Launch](https://picadoni.github.io/ftb-quests-generator/0.4/)
* **Updates:**
  * Design overhaul: moved away from the dark and strange background in favor of a light, paper-like theme.
  * The last builder of its kind.
  * Updated code and added a mini-image — more precisely, an attempt to render an image using pure CSS, though a very unsuccessful one.
  * Added a new category button: `🍳 Cooking Food`.

> *Prototype — because it was the first attempt to add an image, which was later abandoned after seeing how strange it looked.*

---

### 🗺️ FTB Quests — Ruins (Version --.--)
* **Status:** Unreleased version known as "Ruins".
* **Characteristics:** Unknown.
* **Project Status:** Unknown...!

> *A lost version that remained in my old archives along with other utilities and builds that were never released and are considered lost and forgotten...*

---

### 🗺️ FTB Quests — Interactive Builder Stream (Version 0.3) — [🚀 Launch](https://picadoni.github.io/ftb-quests-generator/0.3/)
* **Updates:**
  * The Great Code Merge: previously split into `Logic.js` and `конструктор.html`, the code was merged into a single optimized file.

> *Stream — because the file's code flows as a single stream instead of separate brooks merging into one data flow.*

---

### 🗺️ FTB Quests — Interactive Generator Stronghold (Version 0.2) — [🚀 Launch](https://picadoni.github.io/ftb-quests-generator/0.2/)
* **Updates:**
  * Code and feature expansion.
  * Added a quest chapter generator and updated the core code:
    * `📂 Current chapter folder HEX-ID in game: *******` *(Example ID: `a9dd9bb1`)*
    * `🔄 Generate new folder ID`

> *Stronghold — because this is the first solid ground for creating chapters in automatic mode, so you no longer have to struggle with manual chapter creation.*

---

### 🗺️ FTB Quests — Interactive Builder Drop (Version 0.1) — [🚀 Launch](https://picadoni.github.io/ftb-quests-generator/0.1/)
* **Updates:**
  * Core expansion.
  * Added category buttons:
    * `🛡️ Armor & Weapons Crafting`
    * `🌌 Dimension Travel`
    * `⚖️ Village & Trading`
  * Expanded the list of available quests for building branches.

> *Drop — because it was the first drop that fell, sent the first ripple across the surface of the project, and showed its potential.*

---

### 🗺️ FTB Quests — Lost X-7: Forgotten Workshop (Version 0.001)
* **Status:** Unreleased version known as "X-7".
* **Characteristics:** Unknown.
* **Project Status:** Unknown...!

> *A lost version that remained in my old archives along with other utilities and builds that were never released and are considered lost and forgotten...*

---

### 🗺️ FTB Quests — Interactive Builder Void (Version 0.0) — [🚀 Launch](https://picadoni.github.io/ftb-quests-generator/0.0/)
* **Updates:**
  * The very beginning of the project.
  * Created only 4 initial tabs for selecting quest types (`Select game action type:`):
    * `⛏️ Mine Ore`
    * `⚔️ Kill Mob`
    * `🔨 Craft Item`
    * `🍖 Tame Mob`

> *Void — because this is just the beginning of the project, and it is still pure and empty, like "the World when it was created by God".*
