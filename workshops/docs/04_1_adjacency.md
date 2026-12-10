# Why Adjacency Matters
Right now, the rooms don't know about each other. Each room is treated on its own, so all of its walls, floors and roofs are assumed to face outdoors, even the wall it shares with the next apartment and the floor it shares with the story below. If we simulated the model like this, every one of these shared surfaces would lose heat to the outside, and the heating load would be greatly overestimated. Solving adjacency tells the simulation which faces are shared, so heat only moves between the two rooms on either side.

