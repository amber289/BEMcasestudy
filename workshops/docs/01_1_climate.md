# Where can I find weather files?

## Get the weather file

Go to [climate.onebuilding.org](https://climate.onebuilding.org). Go to
**North and Central America – Region 4 → United States of America**.

![climate.onebuilding.org region page](../static/climate/climate1_1.png)

On the United States page, press `Ctrl + F` (`Command + F` on Mac) and search for
**Central Park**. Click the link and download the file.

![Searching for the Manhattan weather file](../static/climate/climate1_2.png)

Unzip the file. You will see 7 files. We will only use the `.epw` file.
Here is a brief description of the others:

| File | What it is |
|---|---|
| `.epw` | EnergyPlus weather file (the one we use) |
| `.clm` | Weather file for the simulation software ESP-r |
| `.wea` | Weather file for the daylight simulation software Daysim |
| `.pvsyst` | Weather file for the solar PV simulation software PVsyst |
| `.ddy` | Design day file, used to size heating and cooling systems |
| `.rain` | Precipitation data, if available |
| `.stat` | EnergyPlus weather statistics |

![The unzipped weather files](../static/climate/climate1_3.png)

## Load the weather file in CBE Clima Tool

1. Go to the [CBE Clima Tool](https://clima.cbe.berkeley.edu). Click
   **Drag and Drop or Select an EPW file from your computer** and select the
   `.epw` file you just downloaded.

   ![Uploading the EPW file to CBE Clima Tool](../static/climate/climate1_4.png)

2. The tool loads the weather file.

   ![The weather file loaded in CBE Clima Tool](../static/climate/climate1_5.png)

3. Go to the **Climate Summary** tab for a brief summary of the climate. Earlier
   versions of the CBE Clima Tool also showed the Köppen–Geiger climate classification,
   which sorts climates into 5 main groups based on temperature and precipitation.
   New York is classified as **Cfa**: C (temperate), f (no dry season) and a (hot summer),
   which is a humid subtropical climate.

   ![Climate Summary tab](../static/climate/climate1_6.png)
