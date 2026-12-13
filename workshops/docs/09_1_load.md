# Weather file
A weather file (.epw) contains the outdoor conditions for every hour of a typical year at one weather station: temperature, humidity, sun and wind. We used it in Chapter 1 for the climate analysis.
1. Use the weather file for New York Central Park. Make sure your teammates use the same weather station in OpenStudio and eQUEST, otherwise the results cannot be compared.
2. Save the .epw file, and the .ddy file with the same name, in a local folder on your computer. Avoid cloud folders such as OneDrive or iCloud, which may not keep the file on your computer.
3. Create a Panel with the full path to the .epw file. Add a Relay after it and label it "epw_file".
```{image} ../_static/load/load9_1.png
:width: 100%
:align: center
```
<br/><br/>
 
# Annual loads (HB Annual Loads)
1. Create an "HB Annual Loads" component.
2. Connect the rooms_hvac_detail Relay from 8.4 (or rooms_hvac if you used 8.2) to its _rooms input.
3. Connect the epw_file Relay to its _epw_file input.
```{image} ../_static/load/load9_2.png
:width: 100%
:align: center
```
<br/><br/>
4. Connect a Panel with the number 4 to its \_timestep_ input. This means the simulation calculates four times per hour, which is accurate enough for annual loads.
```{image} ../_static/load/load9_3.png
:width: 100%
:align: center
```
<br/><br/>
5. Create a Boolean Toggle and connect it to the _run input. Set it to True to start the simulation. It takes a minute or two. Set it back to False while you change the model, so it doesn't run again after every edit.
```{image} ../_static/load/load9_4.png
:width: 100%
:align: center
```
<br/><br/>
6. Connect a Panel to the total_load output. It lists the load per square meter of floor area for each type of load over the whole year, in kWh/m²: cooling, heating, lighting and equipment, in that order.
```{image} ../_static/load/load9_5.png
:width: 100%
:align: center
```
<br/><br/>
7. Create an "LB Monthly Chart" component and connect the heating output to it. Do the same for the cooling output. These show how the load changes month by month. Remember to set a base point for each chart. We use 10,0 for cooling and 10,200 for heating.
```{image} ../_static/load/load9_6.png
:width: 100%
:align: center
```
<br/><br/>
8. For a New York tenement, expect heating to be much larger than cooling, with the highest heating in December to February and almost no heating in summer.

#  Peak loads (HB Peak Loads)
The peak load simulation does not use the whole year. It uses two design days: a very hot summer day and a very cold winter day.
1. Create an "HB Peak Loads" component.
2. Connect the rooms_hvac_detail Relay (or rooms_hvac) to its _rooms input.
3. Connect the epw_file Relay to its _ddy_file input. This input can take a .ddy file, which contains the official design days, or an .epw file, in which case Honeybee works out the design days from the weather data.
4. Create a Boolean Toggle and connect it to the _run input.
```{image} ../_static/load/load9_8.png
:width: 100%
:align: center
```
<br/><br/>
5. Connect Panels to the peak_heat and peak_cool outputs. When you turn the boolean toggle to True, they will list the peak heating and cooling for each room, in watts.
```{image} ../_static/load/load9_9.png
:width: 100%
:align: center
```
<br/><br/>
6. Connect the heating and cooling outputs to "LB Monthly Chart" components. These show how the load changes hour by hour over the design day. 
7. Compare the rooms: rooms on the top floor and at the corners of the building usually have the highest peaks, because they have the most exterior surface.
```{image} ../_static/load/load9_10.png
:width: 100%
:align: center
```
<br/><br/>

# Check the results
1. If a Panel shows nothing, the simulation has not run. Check that _run is set to True and read the report output for errors.
```{image} ../_static/load/load9_11.png
:width: 100%
:align: center
```
<br/><br/>
2. If heating is zero, check the heating setpoint (7.5, or 7.8 if you used our program) and the heating availability schedule (8.4).
3. Write the annual heating and cooling loads into the project input sheet, so they can be compared with OpenStudio and eQUEST.

# Where does the heat go? (optional)
1. Set the run_bal_ input to True and run again. 
```{image} ../_static/load/load9_12.png
:width: 100%
:align: center
```
<br/><br/>
2. Connect the balance output to an "LB Monthly Chart". The balance output now shows the load split into its parts: how much heat is lost through walls, windows, the roof and air leakage, and how much is gained from people, lights, equipment and the sun.This is one of the most useful results for design: it shows which part of the building to improve first.
```{image} ../_static/load/load9_13.png
:width: 100%
:align: center
```
<br/><br/>

# Common problems
- **"Insufficient memory" error on Mac (HB Peak Loads)**: this can happen when a .ddy file is connected to _ddy_file. Connect the .epw file instead, as in 9.3.
- **Wrong file path**: if the weather file is moved, renamed or only stored in the cloud, the simulation fails. Keep the file in a local folder and check the path in the Panel.
- **Quotation marks in the file path**: when you copy a file path and paste it into the Panel, it sometimes comes with quotation marks around it, such as "…" or '…'. Delete them, otherwise Honeybee can't find the file.
- **Different weather stations in different tools**: Central Park and other New York stations, such as LaGuardia or JFK, have noticeably different weather. Use the same file in every tool.
- **Running while editing**: if _run stays True, every change to the model starts a new simulation. Set it to False while you work.
- **Loads are not energy use**: these results show how much heat the rooms need, not how much gas or electricity the equipment burns. Energy use comes from the full simulation in Chapter 10.
