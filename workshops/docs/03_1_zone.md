## From Design to Simulation Model
1. Open the case study file you downloaded in 2.3 (TenementBuilding_Example_rh8.3dm).
2. The design model is on the **03_ARCH layer** and its sublayers: walls, floors, windows, doors, roof, stairs and furniture. It is detailed enough for drawings and renderings, but too detailed for an energy model.
3. Based on the design model's massing, draw simplified closed masses on the 01_ENERGY > EM_Zones layer. Each mass will become one thermal zone. How you split the building is a modeling decision:
a. Fewer zones (e.g. one per floor) are quicker to build and simulate.
b. More zones (e.g. by floor, orientation or apartment) show how different parts of the building behave, but take longer to model and run.
c. More zones do not automatically make the results more accurate. Choose the zoning that answers your design question.

