# Build the model (HB Model)
Until now, we have worked with a list of rooms. HB Model collects them into one model, the way a Rhino file collects all its objects.
1. Create an "HB Model" component.
2. Connect the rooms_hvac_detail Relay from 8.4 (or rooms_hvac if you used 8.2) to its rooms_ input.
3. Leave apertures_ empty. Our windows are already attached to the walls (Chapter 6). Windows connected here would become loose windows with no wall, which Honeybee turns into shading surfaces.
4. Add a Relay after its model output and label it "model".
```{image} ../static/export/export10_1.png
:width: 100%
:align: center
```
<br/><br/>

# Export and run (HB Model to OSM)
1. Create an "HB Model to OSM" component.
2. Connect the model Relay to its _model input, and the epw_file Relay from 9.1 to its _epw_file input.
3. Leaven \_sim_par_ empty. The default settings are enough for this tutorial: the simulation reports the energy use of every room and of the HVAC system. The design days are read from the .ddy file with the same name next to the .epw (9.1), so make sure it is there.
4. Optionally, connect a Panel with the text "Output:Diagnostics,DisplayExtraWarnings;" to its add_str_ input. This makes EnergyPlus write more detailed warnings, which helps when something goes wrong.
5. Create a Boolean Toggle and connect it to both the \_write and run inputs. write saves the .osm file, and \_run_ runs the EnergyPlus simulation. Set it to True. The simulation takes a few minutes.
```{image} ../static/export/export10_2.png
:width: 100%
:align: center
```
<br/><br/>

# Find the OSM file
1. Connect a Panel to the osm output of HB Model to OSM. It shows the full path of the exported file, which is called in.osm.
2. The same folder also contains other simulation files, including the results (a .sql file).
```{image} ../static/export/export10_3.png
:width: 100%
:align: center
```
<br/><br/>

# Read the results
1. Add a Relay after the sql output of HB Model to OSM and label it "sql".
2. Create an "HB Energy Use Intensity" component and connect the sql Relay to its _sql input.
```{image} ../static/export/export10_4.png
:width: 100%
:align: center
```
<br/><br/>
3. Connect Panels to its outputs. eui is the energy use per square meter of floor area over a year, in kWh/m². end_uses splits it into heating, cooling, lighting, equipment and so on.
```{image} ../static/export/export10_5.png
:width: 100%
:align: center
```
<br/><br/>
4. Note: with HB IdealAir (8.4), these numbers are the loads delivered by the ideal system, similar to Chapter 9. With HB HeatCool HVAC (8.2), they are the energy the real equipment uses, including the boiler's losses.

# Common problems
- **"Must be version 3.10.0 or greater"**: the installed OpenStudio version doesn't match Ladybug Tools. Ladybug Tools 1.10 needs OpenStudio 3.10.0 (Chapter 2).
- **Missing design days**: if there is no .ddy file with the same name next to the .epw, the export can't size the HVAC. Put both files in the same folder.
- **Windows exported as shading**: windows were connected to apertures_ on HB Model instead of being attached with HB Add Subface (Chapter 6).
- **Weather file not found on another computer**: the .osm stores the path to the weather file on your computer. A teammate on another computer has to set the weather file again in the OpenStudio Application (Site tab).
- **Old results**: if write is True but run is False, the .osm is updated but the results are not. Run again before reading the EUI.

