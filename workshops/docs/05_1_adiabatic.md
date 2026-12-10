# Why party walls are adiabatic
In Chapter 4, we told the rooms which faces they share with each other. The party walls are different: the room on the other side belongs to another building, which is not in our model. If we leave these walls as exterior, the model assumes they lose heat to cold outdoor air all winter, and the heating load is overestimated. In reality, the neighbor's apartment is heated to a similar temperature, so almost no heat flows through the wall. Setting these walls to adiabatic is a simple way to represent that.


Note that this is an assumption. If a neighboring building is unheated or later demolished, its party wall should stay exterior.

# Draw the neighboring buildings
1. In Rhino, go to the 02_CONTEXT > CTX_Neighbors layer.
2. Draw simple boxes for the buildings next door. They only need to be as detailed as the walls they touch.
3. Each box must touch our building's party wall exactly, with no gap. It should cover the shared part of the wall only: if a neighbor is shorter than our building, the walls above its roof are exterior and should not be covered.
4. Do not let the boxes cover light wells or any wall that has windows.

