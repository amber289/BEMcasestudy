# Why party walls are adiabatic
In Chapter 4, we told the rooms which faces they share with each other. The party walls are different: the room on the other side belongs to another building, which is not in our model. If we leave these walls as exterior, the model assumes they lose heat to cold outdoor air all winter, and the heating load is overestimated. In reality, the neighbor's apartment is heated to a similar temperature, so almost no heat flows through the wall. Setting these walls to adiabatic is a simple way to represent that.

Note that this is an assumption. If a neighboring building is unheated or later demolished, its party wall should stay exterior.

# Draw the neighboring buildings
1. In Rhino, go to the 02_CONTEXT > CTX_Neighbors layer.
2. Draw simple boxes for the buildings next door. They only need to be as detailed as the walls they touch.
3. Each box must touch our building's party wall exactly, with no gap. It should cover the shared part of the wall only: if a neighbor is shorter than our building, the walls above its roof are exterior and should not be covered.
4. Do not let the boxes cover light wells or any wall that has windows.
```{image} ../static/adiabatic/adiabatic5_1.png
:width: 100%
:align: center
```
<br/><br/>

# Mark the party walls 
1. Go back to grasshopper. Create a Geometry component, right-click it and choose "Set Multiple Geometries", then select the boxes on the CTX_Neighbors layer.
```{image} ../static/adiabatic/adiabatic5_2.png
:width: 100%
:align: center
```
<br/><br/>

2. Create an "HB Properties by Guide Surface" component. Connect adj_rooms from HB Solve Adjacency to its _rooms input, and the CTX_Neighbors geometry to its _guide input.
```{image} ../static/adiabatic/adiabatic5_3.png
:width: 100%
:align: center
```
<br/><br/>

3. Connect a Panel with the text "Wall" to its type_ input, and a Panel with the text "Adiabatic" to its bc_ input. The updated rooms come out of the rooms output. From now on, always use this output.
```{image} ../static/adiabatic/adiabatic5_4.png
:width: 100%
:align: center
```
<br/><br/>

# Check the boundary conditions
1. Create an "HB Color Face Attributes" component and connect the rooms output from 5.3 to its _hb_objs input.
```{image} ../static/adiabatic/adiabatic5_5.png
:width: 100%
:align: center
```
<br/><br/>

2. Create an "HB Face Attributes" component, choose "Boundary Condition" from its list, and connect it to the _attribute input.
```{image} ../static/adiabatic/adiabatic5_6.png
:width: 100%
:align: center
```
<br/><br/>

3. In Rhino, the faces are colored by boundary condition. The party walls should show as Adiabatic, the walls and floors between rooms as Surface, the outer walls and roof as Outdoors, and the ground floor as Ground.
```{image} ../static/adiabatic/adiabatic5_7.png
:width: 100%
:align: center
```
<br/><br/>

4. In our model, 31 faces are adiabatic. If a party wall still shows as Outdoors, check the guide box in 5.2.

# Common Problems
1. **Guide boxes covering walls with windows**: A window can't be placed on an adiabatic wall, so in Chapter 6 those windows will fail to attach. Make sure the boxes don't reach light wells or any wall that has windows.
2. **Gaps between the guide box and the wall**: If the box doesn't touch the wall, the wall stays Outdoors. Snap the box to the wall's surface.
3. **A neighbor that covers only part of a wall**: Each wall face is changed as a whole. If a neighbor covers only the lower part of a wall, split the mass at the neighbor's roof line in Rhino, so the covered part becomes its own face.
4. **Wrong order**: HB Properties by Guide Surface must come after HB Solve Adjacency and before the windows in Module 6.
5. **Typos in the Panels**: type_ must be exactly "wall" and bc_ exactly "adiabatic". Not case-sensitive.
