# Why windows must be attached to walls
A window changes how a wall behaves. It lets in sunlight, loses more heat than the wall around it, and lets air leak in. For the simulation to account for this, each window must know which wall it belongs to and which room is behind it.

If a window is not attached to any wall, Honeybee doesn't treat it as a window. It becomes a shading surface: an object that casts shadows but has no glass, lets in no sun and loses no heat. The model still runs without any error, but the building has no windows, so the results are wrong. That's why we check the windows carefully in 6.4.

# Draw the windows
1. In Rhino, go to the EM_Windows layer.
2. Draw each window as a flat, planar surface (for example, with the Rectangle and PlanarSrf commands). Do not use boxes or extruded frames.
3. Draw each window directly on the face of the wall it belongs to, so the two surfaces lie in the same plane.
4. Keep each window fully inside its wall face. It should not cross the edge of a wall, a floor line or the corner of the building.
5. Only draw windows on walls that face outdoors. Windows can't be placed on party walls (Module 5) or on walls shared between rooms (Module 4).
```{image} ../static/window/window6_1.png
:width: 100%
:align: center
```
<br/><br/>

# Attach the windows
1. Create a Geometry component, right-click it and choose "Set Multiple Geometries", then select all the surfaces on the EM_Windows layer. 
```{image} ../static/window/window6_2.png
:width: 100%
:align: center
```
<br/><br/>
2. Create an "HB Aperture" component and connect the window geometry to its \_geo input.\
3. Create a Boolean Toggle, set it to True, and connect it to the operable_ input. This marks the windows as openable, which is how most tenement windows work and lets the model account for air coming in through open windows.\
4. The Honeybee windows come out of the aperture output.
```{image} ../static/window/window6_3.png
:width: 100%
:align: center
```
<br/><br/>

# Attach the windows to the walls (HB Add Subface)
1. Create an "HB Add Subface" component.
2. Connect the rooms output from HB Properties by Guide Surface (5.3) to its _hb_obj input, and the apertures output from HB Aperture to its _sub_faces input.
3. Leave project_dist_ empty if your windows are drawn exactly on the walls. If some windows sit slightly in front of or behind the wall, give it a small distance, so those windows are moved onto the nearest wall.
```{image} ../static/window/window6_4.png
:width: 100%
:align: center
```
<br/><br/>
4. The rooms with windows come out of the hb_obj output. From now on, always use this output.

# Check the windows
1. Connect a Panel to the unmatched output of HB Add Subface. This output lists any window that could not find a wall. The Panel should be empty.
```{image} ../static/window/window6_5.png
:width: 100%
:align: center
```
<br/><br/>
2. Create a "List Length" component, connect the aperture output of HB Aperture to its L input, and connect a Panel to its output. The number should match the number of objects on the EM_Windows layer (114 in our model).
```{image} ../static/window/window6_6.png
:width: 100%
:align: center
```
<br/><br/>
3. Make sure the windows only go through HB Add Subface. Do not also connect them to the aperture_ input of HB Model, or they will become loose windows with no wall, which Honeybee turns into shading surfaces.\
4. Delete the list length component after the check.

# Common problems
1. **Skipping HB Aperture**: connecting the Rhino geometry straight into HB Add Subface can cause errors such as "Solution exception: 'Extrusion'", especially when windows were made with an extrude command. Always convert the surfaces with HB Aperture first.
2. **Windows on the wrong type of wall**: if a window sits on a wall that was set to adiabatic in Chapter 5, it will appear in the unmatched output. Check that the guide boxes don't cover light wells or walls with windows.
3. **Windows not touching the wall**: a window drawn a few centimeters away from the wall won't find its host. Move it onto the wall in Rhino, or give project_dist_ a small value.
4. **Windows crossing a wall edge**: a window that extends past the edge of its wall face, or across two rooms, can't be attached. Split it into separate windows, one for each wall face.
5. **Windows connected to HB Model**: windows connected directly to apertures_ are not attached to any wall. The model looks fine, but in the exported OSM they appear as shading surfaces instead of windows.
6. **Wrong order**: HB Add Subface must come after HB Properties by Guide Surface (see Chapter 5) and before the HVAC and loads in the next chapter.
