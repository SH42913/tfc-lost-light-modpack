# TFC Lost Light

<p align="center"><img src="docs/cover.png" alt="TFC Lost Light cover" width="500"></p>

*TerraFirmaCraft survival with the spirit of vanilla exploration.*

[CurseForge](https://www.curseforge.com/minecraft/modpacks/tfc-lost-light) · [Discord](https://discord.gg/rJb8mGTg4Q)

While TerraFirmaCraft aims at realistic technology and world presentation, I always miss the spirit of exploring structures that vanilla Minecraft has.
So this modpack combines TFC core gameplay with the feel of vanilla Minecraft.

It's inspired by TerraFirmaAdventure, but I don't like how compatibility between TFC and other mods was implemented there, so I want to do it better.
The main source of inspiration, though, is Middle-earth by J. R. R. Tolkien.

TerraFirmaCraft is the foundation of this modpack: realistic world generation and technology from the Stone Age to the pre-industrial era.
The Stone Age is improved with the Better Stone Age mod.
The Middle Ages are improved with various TFC addons.
Pre-industrial technology is improved with the Create mod.
The Distant Horizons mod lets you enjoy the view from the nearest mountain.
And on top of that: a lot of QoL and optimization mods.

Structures are back in the TFC world, so now you have more reasons to explore the Overworld, and the Nether is reachable too.
So, pack your backpack, take your sword, mount your horse and set off on adventures! :)
TFC Lost Light has its own [Discord](https://discord.gg/rJb8mGTg4Q), you're welcome to join.

### Requirements
- Minecraft 1.20.1
- Forge 47.4.28
- Recommended RAM: 8 GB

### Optional mods
Some mods can be turned on or off to your taste. To do it:
- in CurseForge: open the modpack, go to the **Mods** tab and use the toggle next to the mod;
- manually: in the `mods` folder, rename `<mod>.jar` to `<mod>.jar.disabled` to disable a mod, or back to `.jar` to enable it.

Restart the game after the change.

#### Performance
If you experience low FPS, you may disable the following mods:
- Distant Horizons
- Stellar View

#### Music
If you prefer vanilla music, disable the Medieval Music mod.

#### Dynamic Trees
The Dynamic Trees mods are disabled by default. Enable all of them together, and do it before creating a world, since they change world generation:
- Dynamic Trees
- Dynamic Trees Addon Lib
- Dynamic Trees+
- Dynamic Trees TFC
- Dynamic Trees TFC - Seeds
- Dynamic Trees AFC (compatibility with ArborFirmaCraft)
- Burnt DT (compatibility with Burnt)

#### Development tools
These disabled mods are only for modpack development and debugging, you don't need them for playing:
- Spark (performance profiler)
- ProbeJS (KubeJS typings generator)
- KubeJS Offline (KubeJS documentation generator)

### Reporting bugs
Please report bugs in the [Discord](https://discord.gg/rJb8mGTg4Q).
- If the game crashes, the Crash Assistant window opens. Press **Upload all logs and copy a message for support** and paste the copied message into your report.
- If there's no crash, attach `logs/latest.log` from the modpack folder. For a crash without the Crash Assistant window, also attach the newest file from `crash-reports/`.
- Describe what you did when the problem happened, and mention any changes you made to the modpack (enabled or disabled mods, added mods, shaders).
- For a dedicated server, attach the server's logs as well.

### AI usage
AI tools were used while creating this modpack, namely for:
- the logo
- texts (descriptions, quests, tips)
- content configuration (configs, scripts, recipes, quests, structure settings)

### How to set up a dedicated server
1. Download the Forge 47.4.28 installer for Minecraft 1.20.1 and choose "Install server" into an empty server folder.
2. Run the server once, then open `eula.txt` and set `eula=true`.
3. Set the server memory in `user_jvm_args.txt`, for example `-Xmx8G`.
4. Copy the following folders from the modpack folder to the server folder:
   - `config`
   - `defaultconfigs`
   - `kubejs` — only its `config`, `data`, `server_scripts` and `startup_scripts` subfolders are needed
   - `mods`
   - `tfc_structures_datapacks` — it must stay in the server root, TFC Structures loads the pack's datapacks from there
5. Remove the client-only mods listed below from the server's `mods` folder. File names are given without versions, `*` stands for any version.
6. Start the server.

Notes:
- `defaultconfigs` are applied only when a new world is created. For an existing world, copy them into `<world>/serverconfig` instead.
- Distant Horizons is optional on the server. Keep it if you want the server to generate distant terrain for players, otherwise remove it.
- Disabled mods (`*.jar.disabled`) aren't loaded, so you can leave them as they are.
- If the server crashes on start with an error like `Attempted to load class net/minecraft/client/... for invalid dist DEDICATED_SERVER`, a client-only mod is still installed. Find the mod named in the crash report in `crash-reports/` and remove it.

Client-only mods to remove from the server:

<!-- client-only-mods:start — generated by `node tools/mods/client_only.js . --readme`, don't edit by hand -->
<details>
<summary>Client-only mods (77)</summary>

- `advanced_tfc_info-*.jar` — Advanced TFC Info
- `AmbientSounds_*.jar` — AmbientSounds
- `Auroras-*.jar` — Auroras
- `BadOptimizations-*.jar` — BadOptimizations
- `BetterAdvancements-*.jar` — Better Advancements
- `betterworldloading20-*.jar` — Better World Loading
- `brandnewday-*.jar` — Brand New Day
- `BridgingMod-*.jar` — Bridging Mod
- `catalogue-*.jar` — Catalogue
- `cave_dust_rethinking-*.jar` — Cave Dust Rethinking
- `chat_heads-*.jar` — Chat Heads
- `cherishedworlds-forge-*.jar` — Cherished Worlds
- `controllable-*.jar` — Controllable
- `CrashAssistant-*.jar` — Crash Assistant
- `defaultoptions-*.jar` — Default Options
- `Detail Armor Bar Re-equipment-*.jar` — Detail Armor Bar Re-equipment
- `Ding-*.jar` — Ding
- `distraction_free_recipes-*.jar` — Distraction Free Recipes (EMI)
- `Drip Sounds-*.jar` — Drip Sounds
- `embeddium-*.jar` — Embeddium
- `Enchanted-Book-Redesign-*.jar` — Enchanted-Book-Redesign
- `entity_model_features-*.jar` — Entity Model Features
- `entity_sound_features-*.jar` — Entity Sound Features
- `entity_texture_features-*.jar` — Entity Texture Features
- `entityculling-*.jar` — EntityCulling
- `flerovium-*.jar` — Flerovium
- `framework-*.jar` — Framework
- `ftb-quests-ui-overhaul-*.jar` — FTB Quests UI Overhaul
- `fusion-*.jar` — Fusion
- `gnetum-*.jar` — Gnetum
- `gpumemleakfix-*.jar` — Gpu memory leak fix
- `guieffecttimer-*.jar` — GUI Effect Timer
- `guifollowers-*.jar` — GUI Followers
- `hideexperimentalwarning-*.jar` — Hide Experimental Warning
- `Highlighter-*.jar` — Highlighter
- `ihearttfc-*.jar` — I <3 TFC
- `ImmediatelyFast-*.jar` — ImmediatelyFast
- `InventoryParticles-*.jar` — Inventory Particles
- `InventoryProfilesNext-*.jar` — Inventory Profiles Next
- `ItemPhysicLite_*.jar` — ItemPhysicLite
- `JustEnoughProfessions-*.jar` — Just Enough Professions (JEP)
- `keysmithing-*.jar` — Easy Smith
- `languagereload-*.jar` — LanguageReload
- `libIPN-*.jar` — libIPN
- `modelfix-*.jar` — Model Gap Fix
- `more-enchantment-info-*.jar` — More Enchantment Info
- `MossyLib-*.jar` — MossyLib
- `MouseTweaks-forge-*.jar` — Mouse Tweaks
- `notenoughanimations-*.jar` — NotEnoughAnimations
- `oculus-*.jar` — Oculus
- `particle_core-*.jar` — Particle Core
- `preloading-tricks-*.jar` — PreloadingTricks
- `PresenceFootsteps-*.jar` — Presence Footsteps
- `randomworldname-*.jar` — RandomWorldName
- `resourcefulconfig-*.jar` — Resourcefulconfig
- `ResourcePackOverrides-*.jar` — Resource Pack Overrides
- `rubidium-extra-*.jar` — Embeddium Extra
- `seamless-loading-screen-*.jar` — Seamless Loading Screen
- `Searchables-*.jar` — Searchables
- `seriousplayeranimations-*.jar` — Serious Player Animations
- `skinlayers3d-*.jar` — 3d-Skin-Layers
- `sodiumdynamiclights-*.jar` — Sodium Dynamic Lights
- `sodiumextras-*.jar` — Sodium Extras
- `sodiumoptionsapi-*.jar` — Sodium Options API
- `sound-physics-remastered-*.jar` — Sound Physics Remastered
- `Stellar.View-*.jar` — Stellar View
- `tfc_anvil_enhancer-*.jar` — TFC Anvil Enhancer
- `tfc_detailab-*.jar` — Detail Armor Bar (TFC)
- `tfc_preservation_predictor-*.jar` — TFC Preservation Predictor
- `tfc_support_indicator-*.jar` — TFC Support Indicator
- `TFCVesselTooltip-*.jar` — TFC Vessel Tooltip
- `Tips-*.jar` — Tips
- `tooltipoverhaul-*.jar` — Tooltip Overhaul
- `treasuredistance-*.jar` — Treasure Distance
- `worldplaytime-*.jar` — World Play Time
- `yet_another_config_lib_*.jar` — YetAnotherConfigLib
- `zmedievalmusic-*.jar` — Medieval Music

</details>
<!-- client-only-mods:end -->