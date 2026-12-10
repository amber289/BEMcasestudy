# Adjacency
When HB Room From Solid creates the rooms, each room is built on its own and doesn’t know that another room sits right next to it. As a result, every wall, floor and ceiling is treated as if it faces outdoors. In a real building, the floor of one apartment is the ceiling of the apartment below, so heat moves between the two apartments instead of escaping outside. In this module, we tell each room which of its faces it shares with another room.

