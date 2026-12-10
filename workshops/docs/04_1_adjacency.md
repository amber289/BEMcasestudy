# Why Adjacency Matters
Right now, the rooms don't know about each other. Each room is treated on its own, so all of its walls, floors and roofs are assumed to face outdoors, even the wall it shares with the next apartment and the floor it shares with the story below. If we simulated the model like this, every one of these shared surfaces would lose heat to the outside, and the heating load would be greatly overestimated. Solving adjacency tells the simulation which faces are shared, so heat only moves between the two rooms on either side.

# Split faces where rooms touch
Two rooms that touch rarely share faces of exactly the same shape. For example, one large mass may sit under two smaller ones, or one wall may be longer than the wall it touches. HB Intersect Solids cuts the faces where rooms touch, so that every shared face has a matching face of the same size on the other side.
1. Create an “HB Intersect Solids” component. Connect the rooms output of HB Room From Solid to its _rooms input.
2. Connect a Boolean Toggle to its _run input and set it to True. With many rooms, the intersection can take a few seconds, so keep the toggle False while you are still editing the masses.
   
The intersected rooms come out of the int_rooms output.
```{image} ../static/adjacency/adjacency4_1.png
:width: 100%
:align: center
```
<br/><br/>

# Pair the shared faces (HB Solve Adjacency)
Create an “HB Solve Adjacency” component. Connect int_rooms from HB Intersect Solids to its _rooms input. Connect the same Boolean Toggle to its _run input.
```{image} ../static/adjacency/adjacency4_2.png
:width: 100%
:align: center
```
<br/><br/>
Leave the other inputs empty, so the shared faces use Honeybee’s default interior constructions. Keep the adiabatic input empty (False): we want heat to move between apartments. In Chapter 5, we make only the walls shared with neighboring buildings adiabatic.

The solved rooms come out of the adj_rooms output. From now on, always use adj_rooms, not the rooms from 3.5.
```{image} ../static/adjacency/adjacency4_3.png
:width: 100%
:align: center
```
<br/><br/>

# Check the adjacencies
Connect adj_rooms to an HB Visualize by Type component. The walls and floors between rooms now come out of the interior walls, interior floors and ceilings outputs, and only the outer envelope stays in the walls, roofs and exterior floors outputs. 

To check, add a List Length component to the interior_walls output and another to the interior_floors output, and connect a Panel to each. Both numbers should be greater than 0. 
```{image} ../static/adjacency/adjacency4_4.png
:width: 100%
:align: center
```
<br/><br/>

To see the shared walls in Rhino, turn off the preview of HB Visualize by Type.
```{image} ../static/adjacency/adjacency4_5.png
:width: 100%
:align: center
```
<br/><br/>

and connect interior_walls to a Custom Preview component. Only the walls between rooms will be displayed.
```{image} ../static/adjacency/adjacency4_6.png
:width: 100%
:align: center
```
<br/><br/>

Delete the List Length and Custom Preview component after the check.

# Common problems
1. **Gaps between masses**: If two masses are even slightly apart, they don’t touch, and their faces stay exterior. Move the masses so they meet exactly, using Rhino’s object snaps.
2. **Overlapping masses**: Overlaps create extra faces that can’t be paired. Redraw the masses so they meet face to face (see 3.7).
3. **Skipping HB Intersect Solids**: If the touching faces are different sizes, HB Solve Adjacency can’t pair them. Always run Intersect Solids first, unless your model has only one room.
4. **Using the wrong output**: Make sure every later step uses adj_rooms from HB Solve Adjacency. If you connect the rooms from 3.5 by mistake, the adjacencies are lost.
