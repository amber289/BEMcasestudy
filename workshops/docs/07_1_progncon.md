# A day in the life of a resident
Every person, light and appliance in an apartment gives off heat. A family cooking dinner, a TV left on, lights in the evening: all of this warms the rooms in winter and adds to the cooling in summer. To capture this, Honeybee uses two kinds of information:
- Load values: how much of something there is at its peak, for example how many people per square meter, or how many watts of lighting per square meter.
- Schedules: what fraction of that peak is active at each hour of the day, from 0 (nobody home, everything off) to 1 (everyone home, everything on).

Together, these are called a program. A useful way to think about it is to imagine one resident's day: when do they wake up, leave for work, come home, cook, go to bed? That story becomes the schedule.

# Start from a standard program 
We don't have to write everything from scratch. Honeybee includes standard programs based on U.S. Department of Energy reference buildings.
1. Create an "HB Search Programs" component.
2. Create a “HB Building Vintages” component, set to the pre-1980 option, the building type to "MidriseApartment", and the keywords_ to "Apartment". Then add a panel connect to the output room_prog
```{image} ../static/progncon/progncon7_3.png
:width: 100%
:align: center
```
<br/><br/>
3. Connect the program it returns to the \_program_ input of HB Room from Solid ([Module 3](https://amber289.github.io/BEMcasestudy/workshops/docs/03_module_zone.html#zone)). Every room now starts with typical apartment values and schedules.
```{image} ../static/progncon/progncon7_4.png
:width: 100%
:align: center
```
<br/><br/>

# Change only what you can justify
For a New York tenement, heating is the largest part of the energy use, and two program values affect it the most: how warm the apartments are kept, and how much cold air leaks in. Both have a clear reference we can point to, so these are the two we change.

# Infiltration
For a New York tenement, heating is the largest part of the energy use, and two program values affect it the most: how warm the apartments are kept, and how much cold air leaks in. Both have a clear reference we can point to, so these are the two we change.
1. Create an "HB Apply Load Values" component. Connect the Panel from [7.2](https://amber289.github.io/BEMcasestudy/workshops/docs/07_1_hvac.html#start-from-a-standard-program) to its \_room_or_program input.
2. Connect a Panel to its infilt_per_exterior_ input. This is the air leaking through cracks around old windows and walls, in m³/s per m² of exterior wall. As a reference, 0.0001 is a tight building, 0.0003 an average one and 0.0006 a leaky one. We use 0.0003.
3. Leave all other inputs empty. They keep the standard values.
```{image} ../static/progncon/progncon7_5.png
:width: 100%
:align: center
```
<br/><br/>
# Heating and cooling temperatures
1. Create an "HB Apply Setpoint Values" component. Connect the mod_obj output from 7.4 to its \_room_or_program input.
2. Connect Panels to its heating_setpt_ and cooling_setpt_ inputs, in °C.
3. For heating, the legal minimum is a good reference: in New York, when outdoor temperatures drop below 55 degrees, indoor temperatures must be maintained at a minimum of 68 degrees during the day between 6 am and 10 pm. Indoor temperature must be maintained at least 62 degrees overnight. That is about 20 °C during the day and 17 °C at night. [nyc](https://www.nyc.gov/site/hpd/news/029-24/heat-season-alert-city-mobilizes-keep-new-yorkers-safe-this-winter)
4. In our model, we use 24.1 °C for heating and 25.2 °C for cooling. The heating setpoint is well above the legal minimum on purpose: many tenements with old steam systems are overheated in practice, and residents open windows to cool down.
```{image} ../static/progncon/progncon7_6.png
:width: 100%
:align: center
```
<br/><br/>

# Assign the program to the rooms.
1. Add a Relay after the mod_obj output of HB Apply Setpoint Values, right check and label it "program".
```{image} ../static/progncon/progncon7_7.png
:width: 100%
:align: center
```
<br/><br/>
2. Connect the Relay to the \_program_ input of HB Room from Solid ([Module 3](https://amber289.github.io/BEMcasestudy/workshops/docs/03_module_zone.html#zone)). Every room now receives this program.
```{image} ../static/progncon/progncon7_8.png
:width: 100%
:align: center
```
<br/><br/>

# Construction Set
A construction set describes the materials of every surface: exterior walls, roof, floors, interior walls and windows.
1. Create an "HB Construction Set by Climate" component.
2. Connect three Value Lists to it: "HB Climate Zones" to \_climate_zone (choose 4, New York City), "HB Building Vintages" to vintage (choose pre_1980), and "HB Construction Types" to \_constr_type_.
3. For the construction type, choose "Mass". Tenements have thick brick walls, so a masonry set is closer to reality than "WoodFramed" or "SteelFramed".
```{image} ../static/progncon/progncon7_9.png
:width: 100%
:align: center
```
<br/><br/>
4. Add a Relay after its output, label it "constr_set", and connect it to the constr_set input of HB Room from Solid (Chapter 3).
```{image} ../static/progncon/progncon7_10.png
:width: 100%
:align: center
```
<br/><br/>
