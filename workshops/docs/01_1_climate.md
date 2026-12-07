# Climate Analysis 
The foundation of sustainable and environmental-driven design starts with a comprehensive understanding of climates. To ensure a building responds to its environment, we should start with analyzing high-fidelity EPW (EnergyPlus Weather) weather data.

An EPW file records the weather for every hour of a typical year at one location, 8,760hours in total, including temperature, humidity solar radiation, cloud cover and wind. It is not the weather of one particular year. It is a "typical year" assembled from many years of measurements (TMY = Typical Meteorological Year), so it represents what the location usually experiences.


# 1.1 Where can I find weather files?
Weather data is most commonly stored in .epw files. You can get .epw files from three main websites:

[climate.onebuilding.org](https://climate.onebuilding.org): more recent weather files.

[Energyplus website](https://energyplus.net/weather) : hosted by the energyplus software website.

[ladybug epw map](https://www.ladybug.tools/epwmap/) : created by Ladybug Tools, integratable in Grasshopper extension of Rhino.

In this tutorial, we will use the weather files from [climate.onebuilding.org](https://climate.onebuilding.org) as they are more up to date.
