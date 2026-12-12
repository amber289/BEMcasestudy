# From Design to Simulation Model
1. Open the case study file you downloaded in [2.3](https://amber289.github.io/BEMcasestudy/workshops/docs/02_module_beforestart.html#case-study-model-its-weather-file) (TenementBuilding_Example_rh8.3dm).
2. The design model is on the **03_ARCH layer** and its sublayers: walls, floors, windows, doors, roof, stairs and furniture. It is detailed enough for drawings and renderings, but too detailed for an energy model.
```{image} ../static/zone/zone3_1.png
:width: 100%
:align: center
```
<br/><br/>
3. Based on the design model's massing, draw simplified closed masses on the 01_ENERGY > EM_Zones layer. Each mass will become one thermal zone. How you split the building is a modeling decision:
- Fewer zones (e.g. one per floor) are quicker to build and simulate.
- More zones (e.g. by floor, orientation or apartment) show how different parts of the building behave, but take longer to model and run.
- More zones do not automatically make the results more accurate. Choose the zoning that answers your design question.
```{image} ../static/zone/zone3_2.png
:width: 100%
:align: center
```
<br/><br/>

# Create a Geometry component in grasshopper
1. Double-click the canvas, type in “Geometry”, click to select the component, and click again on the canvas to place the component.
```{image} ../static/zone/zone3_3.png
:width: 100%
:align: center
```
<br/><br/>

# Select objects
Locate the “Zones” sub-layer within the EM_Zones layer. Right click it and click “Set many Geometries”
```{image} ../static/zone/zone3_4.png
:width: 100%
:align: center
```
<br/><br/>

# Check if geometry is set
If your geometry is set properly, clicking your geometry component will highlight your zone in green in Rhino. Clicking elsewhere in the canvas will highlight the zone in red.
```{image} ../static/zone/zone3_5.png
:width: 100%
:align: center
```
<br/><br/>

# Create “Rooms Solid” Component
Create a “HB Room From Solid” component similarly to how you searched and placed the “Geometry” component earlier. Connect your Geometry to the _geo input.
```{image} ../static/zone/zone3_6.png
:width: 100%
:align: center
```
<br/><br/>

# Check the rooms
Create a “List Length” component on the canvas. Connect the rooms output of HB Room From Solid to its L input, then connect a Panel to its output. The number in the Panel should match the number of objects on the EM_Zones layer (46 in our model). After checking, delete the “List Length” component and the panel.
```{image} ../static/zone/zone3_7.png
:width: 100%
:align: center
```
<br/><br/>

# Common problems
If the number in the Panel doesn’t match, or HB Room From Solid turns red or orange, check for these problems:
1. **Open polysurfaces**: Every mass must be closed. In Rhino, select a mass and check that the Properties panel says “Closed polysurface”. To find all open masses at once, type SelOpenPolysrf in the Rhino command line. Close planar holes with the Cap command, or redraw the mass.
2. **Wrong layer**: Masses must be on the EM_Zones layer. Objects on 03_ARCH are not referenced and won’t become rooms. If you add, delete or move masses later, set the Geometry component again ([3.3](https://amber289.github.io/BEMcasestudy/workshops/docs/03_1_zone.html#select-objects)).
3. **Overlapping masses**: Masses should touch each other, not overlap. Overlapping volumes are counted twice, and their shared faces can’t be matched in [Module 4](https://amber289.github.io/BEMcasestudy/workshops/docs/03_1_zone.html#select-objects). Redraw the masses so they meet face to face.
4. **Tip**: Click the small balloon at the top right of a red or orange component in grasshopper to read its message. It usually tells you which object caused the problem.


