# Settings, Commands and FAQ

[← Home](Home) · [Recipes](Recipes) · [Official website](https://beyondmods.github.io/beyond/)

## Mod settings

Beyond Climate's options are available in its settings screen. **Mod Menu** is the convenient way to open them if you have it installed. In single-player you control the config yourself; on a server the administrator decides the climate and temperature rules.

| Setting | What it does |
|---|---|
| **Difficulty** | Changes how strongly and how often the climate pushes back. Easy, Normal and Hard are available. |
| **Temperature units** | Celsius or Fahrenheit. Changes displayed degrees only, not simulation or damage. |
| **HUD position and scale** | Preset corners, centre or free placement, plus panel size. The default editor key is **K**. |
| **On-screen state messages** | Short status messages in the middle of the screen. They can be turned off. |
| **Sun and shade in the world** | The sun/cloud icon and the temperature correction for sunlight and shade. Usually disabled in multiplayer. |
| **Euphoria compatibility** | Passes the current season and month length to the shader. See [Climate, seasons and the calendar](Climate-and-calendar). |

World options such as month length and starting season are chosen when creating a world or set by an administrator. Menu wording can differ slightly if other mods are installed, but the names above follow the English Beyond Climate 0.1.0 localisation.

## Difficulty

**Normal** is the default. You can switch difficulty at any time, even in an existing world:

- **Easy** — an introduction. Mistakes hurt less, cold and heat are easier to handle, and dangerous weather is weaker and less frequent.
- **Normal** — the intended survival experience. You need to watch clothing, warmth, shelter and weather, and mistakes matter.
- **Hard** — harsh survival. Your body responds faster to climate, damage is more dangerous, and blizzards and heatwaves are stronger and more frequent. Wet clothing and a long journey without food or warmth can be deadly; shelter is especially important.

Difficulty affects the rate at which your body responds, the damage it takes, how impactful food is, and the strength and frequency of weather anomalies. The core rules, recipes, HUD and shelter concept stay the same.

### How to change difficulty

Changing difficulty requires operator rights on a server, or cheats enabled in single-player. With **Mod Menu**, open `Mod Menu → Beyond Climate → Temperature settings → Difficulty`, choose a level and save. You can also use these commands:

```mcfunction
/realtemp difficulty easy
/realtemp difficulty normal
/realtemp difficulty hard
```

To check the current difficulty:

```mcfunction
/realtemp status
```

On a server, an administrator or operator runs these commands. The setting is stored server-side, so clients do not each have to change it.

## Calendar and season commands

Season commands require operator permissions (in single-player, cheats must be enabled). They are useful for servers, recording and testing without waiting through in-game days.

| Command | Effect |
|---|---|
| `/season` | Show the current season, month and calendar state |
| `/season set <month>` | Jump to a month. The names are lowercase English: `march`, `april`, `may`, `june`, `july`, `august`, `september`, `october`, `november`, `december`, `january`, `february` |
| `/season advance <days>` | Move the calendar forward, for example `/season advance 10` |
| `/season days <3–30>` | Set month length from 3 to 30 days; a season always lasts three months |
| `/season freeze` | Pause the calendar |
| `/season unfreeze` | Resume the calendar |
| `/season help` | Show the in-game command help |

For example, `/season set april` moves the calendar to April. To freeze time for a test or roleplay, use `/season freeze`, then `/season unfreeze` when you are ready.

If another installed mod also registers `/season`, use `/beyondclimate season …` instead. That form always targets Beyond Climate.

## Frequently asked questions

### The mod will not load or the game reports incompatibility

Check that you have Minecraft **26.3**, Fabric Loader **0.19.5+**, Fabric API **0.166.2+** and Java **25**. Beyond Climate 0.1.0 does not support Minecraft 26.4. Make sure you downloaded the public Beta jar and put it together with Fabric API into the `mods` folder of the right profile.

### I see the little figure, but no temperature numbers

That is expected without a thermometer. Hold a **thermometer in your hand** or wear a **chestplate with a thermometer**. The small figure is always visible; the numeric air, water, body and wetness panel needs a thermometer. If the panel is missing or too small, press **K** to put it back and resize it.

### I am wearing insulated armor and still freezing

Check four things: the armor is **dry**; you are inside a **closed home with the door shut**, not just under a canopy; there are enough **lit** heat sources nearby; and you reacted before reaching the danger zone. Wet wool barely insulates. Insulation slows heat loss but does not supply infinite warmth in severe frost. The first day is protected, but that protection ends with the first night.

### Why is it still cold beside an outdoor campfire?

A heat source has limited strength and range. One campfire may not be enough in severe frost. Place several sources or go inside a small closed house with a furnace. Check that the campfire is lit or the lamp is switched on: a block that is not active does not warm you.

### The HUD house is dashed or missing

A solid white house means a protected enclosed space. Amber dashes mean the scan has not finished yet. If there is no house icon, check the roof, all walls and the closed door; standing under a canopy is not enough. A white arch means a cave, and with no icon you are outside. After repairing your shelter, wait briefly while the game re-checks it.

### My crops are not growing

Check the seed's tooltip: the mod tells you at which temperature it grows. In a season that is too cold or too hot, growth can stop. Choose a suitable season, move the crop into a warm enclosed space with a furnace, or cool the greenhouse in extreme heat.

### How can I cool my house in a hot summer?

Close the doors and place cooling blocks inside. Ice and snow help while they last, but **Packed Ice and Blue Ice do not melt from temperature** and last as cooling sources. Ordinary Ice and Frosted Ice melt when it gets warm. Water and shade also help: you can cool off by swimming, and shade is cooler in hot climates.

### Why do I get colder faster after swimming on a freezing night?

Water and rain raise your wetness. A wet player loses heat much faster and wet wool barely holds warmth. In cold weather stay out of water and rain, stay under a roof and warm up near fire. In heat the same moisture helps you cool down.

### It is snowing or raining — is that normal?

Yes. Precipitation depends on temperature: below freezing it falls as snow, in warmth as rain. At high altitude and in winter it is more likely to snow. Snow and ice melt as conditions warm. Seasonal anomalies such as blizzards and heatwaves are part of survival, and their strength depends on difficulty.

### Do I need shaders?

No. Temperature mechanics, seasons, calendar, crop growth and weather all work without a shader pack. Shaders only improve the seasonal visuals. For Euphoria Patches sync, set the shader's season length to the number of days in a month × 3.

### Can I play on a server?

Yes, Beyond Climate works on client and server. Install the same mod version on the server and on every connecting client. Difficulty, calendar and server rules are controlled server-side; local HUD and temperature units remain personal preferences.

### Will Minecraft 26.4 be supported?

Not in release 0.1.0: this build supports Minecraft 26.3 only. Do not use this jar on 26.4, and follow the official channels for news.

## Found a problem or want to help?

The public release is distributed through CurseForge. Leave feedback and bug reports on the project page. Include your Minecraft version, loader, Beyond Climate version, a list of other mods and exactly what happened. For temperature problems, attach a screenshot of the HUD and tell us where your character is standing.
