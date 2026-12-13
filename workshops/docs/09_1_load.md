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
