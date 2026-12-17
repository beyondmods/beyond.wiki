# Climate, Seasons and the Calendar

[← Home](Home) · [Body temperature and the HUD →](Temperature-and-HUD)

## A year with its own rhythm

In Beyond Climate, a year has **four seasons of three months each**. The calendar belongs to the world; it is not a temporary effect tied to one player.

| Season | Months |
|---|---|
| Spring | March, April, May |
| Summer | June, July, August |
| Autumn | September, October, November |
| Winter | December, January, February |

By default each month lasts **10 in-game days**. Month length can be set from **3 to 30 days**; a season always contains three months. January, July and the other names are real months of the shared world calendar.

- **Date follows world time.** Sleeping and ordinary passage of days move the calendar forward.
- **The calendar is shared.** On a server every player sees the same date.
- **It is saved with the world.** Taking a calendar painting off the wall does not reset time.
- **A new world begins in early spring by default.** The starting season can be chosen when creating the world.

Administrator commands for the calendar are listed in [Settings and commands](Settings-commands-FAQ).

## Every biome has its own climate

A biome's climate defines its normal temperature character. Season and time of day are layered on top: the same place feels different in spring and winter, at noon and at midnight. Higher altitude is colder, water draws heat away, and a cave is usually warmer than the surface.

You can see the climate in more than the HUD numbers:

- grass and foliage colours, the sky and fog change with the season;
- rain turns to snow when the temperature is at or below freezing;
- snow and ice build up in freezing weather and melt as it warms;
- crops have different seasonal comfort zones and stop growing outside their temperature range;
- seasonal anomalies join ordinary weather, for example a blizzard or a heatwave. On Easy they are weaker and less frequent; on Hard they are more dangerous.

### Rain, snow and ice

Weather depends on temperature. In freezing conditions precipitation falls as snow; in warmth it falls as rain. Snow cover and ice respond to temperature, so winter transforms the landscape and warming weather changes it again.

Rain and water make you **wet**. A wet player loses heat much faster in cold conditions. A proper roof keeps the rain off: you do not get wet while sheltered beneath it. But a roof with no walls is not a warm home.

## Crops and the seasons

Every crop has its own comfortable temperature range. If a field is too cold or too hot, the plant may stop growing even when the soil is tilled and well kept. In a suitable season and climate, crops develop normally.

Check the seed's tooltip: the mod tells you at which temperatures it grows. The right season and good ground are only part of the job.

Seasonal farming is part of survival:

- in warm weather crops grow outdoors;
- in cold weather a **closed greenhouse** with a heat source such as a furnace extends the growing window;
- watch air temperature and the seed tooltip rather than only the time of day. In extreme heat, cooling the greenhouse matters as well.

## Shaders and the seasonal look

Beyond Climate has seasonal compatibility with **Euphoria Patches / Complementary**. To make the shader display the same season as the mod:

1. Enable seasonal compatibility in Beyond Climate's settings.
2. In Euphoria/Complementary set the season length to **the number of days in a month × 3**. With the default 10-day months that is **30 days**.
3. Reload the shader after changing the month length.

The mod also detects the working sun angle for BSL, Complementary/Euphoria and Photon. Sunlight and shade matter most in extremes: the sun gives a little warmth in cold weather, and shade eases overheating in the heat. The in-game guide gives the values as roughly **+7 °C** in sunlight while cold and **−7 °C** in shade while hot. On a multiplayer server, players usually have different shader packs, so this correction is normally disabled there.

Seasonal colours and weather changes work without shaders. If no shader pack is installed, or shaders are switched off, temperature still works normally.

## A calendar on the wall

Craft the **Calendar** painting and hang it like a normal painting. Take the calendar in your hand, look at a wall and right-click. Holding Shift lets you place it even on a furnace or a chest.

The calendar shows the current month, day and year and updates with the world. It helps you see how many days remain until winter or the next spring.
