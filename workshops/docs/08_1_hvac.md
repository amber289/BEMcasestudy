#  Loads and energy use
Two ideas are easy to mix up here:
1. **Load** is how much heat the rooms need to gain or lose to stay at the setpoint temperature. It depends on the building: walls, windows, people, weather. It does not depend on the equipment.
2. **Energy use** is how much gas or electricity the equipment burns to deliver that load. An old boiler burns more fuel than a new one for the same load.

In this tutorial, we focus on loads, because they show how the building itself performs.

# A template system (HB HeatCool HVAC)
A typical tenement is heated by radiators connected to a central boiler in the basement, and cooled in summer by window AC units that residents install themselves. Honeybee has a template that matches this.
1. Create an "HB HeatCool HVAC" component.
2. Connect the hb_obj output from HB Add Subface (6.4) to its _rooms input.
```{image} ../_static/hvac/hvac8_1.png
:width: 100%
:align: center
```
<br/><br/>
3. Create an "HB HeatCool HVAC Templates" list, choose "Window AC with baseboard gas boiler", and connect it to the _system_type input.
```{image} ../_static/hvac/hvac8_2.png
:width: 100%
:align: center
```
<br/><br/>
4. The \_vintage_ input sets how efficient the equipment is. If you leave it empty, Honeybee assumes new equipment (ASHRAE 2019). For a building with an old boiler, connect an "HB Building Vintages" list and choose an older vintage.
```{image} ../_static/hvac/hvac8_3.png
:width: 100%
:align: center
```
<br/><br/>
5. The rooms with the system come out of the rooms output.

# Send the rooms on (Relay)
1. Add a Relay after the rooms output of HB HeatCool HVAC and label it "rooms_hvac".
```{image} ../_static/hvac/hvac8_4.png
:width: 100%
:align: center
```
<br/><br/>
2. From this Relay, the rooms go to three places in the next chapters: HB Annual Loads and HB Peak Loads (Chapter 9), and HB Model (Chapter 10).

# Going further: an ideal system with the residents' schedules
In our interviews, residents also told us when they use heating and cooling. For example, many turn the heating off during the day when nobody is home. We represent this with availability schedules: on/off schedules that say at which hours the system is allowed to run. These schedules work with HB IdealAir, an "ideal" system that delivers exactly the heating or cooling the rooms need, with no equipment and no losses. This lets us study the building and the residents' behavior without making assumptions about the equipment.

We provide this part as a ready-made group, so you only need to connect it to your rooms. [Download tenement_hvac.gh]

1. Open tenement_hvac.gh (File > Open). Select the whole "Tenement HVAC" group with a selection window, copy it, and paste it into your own file.
2. The group contains an "HB IdealAir" component that is already connected to two schedules, "Heating Availability" and "Cooling Availability". Each schedule has two Gene Pools, for weekdays and weekends, with 24 sliders that are either 0 (off) or 1 (on). Look at the sliders: they show at which hours residents run their heating and their AC.
```{image} ../_static/hvac/hvac8_5.png
:width: 100%
:align: center
```
<br/><br/>
```{image} ../_static/hvac/hvac8_6.png
:width: 100%
:align: center
```
<br/><br/>
3. Connect the hb_obj output from HB Add Subface (6.4) to the _rooms input of HB IdealAir. This is the only input you need to connect yourself.
```{image} ../_static/hvac/hvac8_7.png
:width: 100%
:align: center
```
<br/><br/>
4. Add a Relay after the rooms output of HB IdealAir and label it "rooms_hvac_detail". In the following chapters, our case study uses this Relay instead of "rooms_hvac" from 8.3.

Important: a room can only have **one** HVAC system. Use either HB HeatCool HVAC (8.2) or HB IdealAir (8.4), not both in a row. If you connect HB IdealAir to HB HeatCool HVAC, the template replaces the ideal system and the availability schedules are lost.

# Check the system
1. Connect a Panel to the rooms_hvac_detail Relay (or rooms_hvac if you used 8.2). It should list the same number of rooms as before (46 in our model).
2. After exporting to OpenStudio in Chapter 10, open the file in the OpenStudio Application and go to the HVAC Systems tab. With HB IdealAir, each heated room shows an ideal loads system. With the template, each shows a window AC and a baseboard heater connected to a boiler.

# Common problems
- **Connecting both systems in a row**: if you connect HB IdealAir to HB HeatCool HVAC, the template replaces the ideal system and the availability schedules are lost. Choose one.
- **New equipment in an old building**: if \_vintage_ is left empty, the boiler is assumed to be new and efficient, and the energy use is underestimated.
- **Heating unheated spaces**: basements, cellars and stairwells are often unheated. Rooms that should not be heated must be set as unconditioned in HB Room from Solid (Chapter 3), otherwise HVAC is added to them too.
- **Wrong system type**: a system that doesn't match the building (for example, central VAV in a walk-up tenement) can change energy use a lot. Pick the system closest to what is installed, and note what you assumed.
- **Equipment running all year**: in the exported OSM, the window ACs may be set to "Always On", even in winter. Check their availability in the OpenStudio Application before comparing results.
