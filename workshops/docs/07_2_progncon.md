# Going further: use our interview-based program
The standard program in 7.2 is a good choice when you don't know much about the people who live in a building. For our tenement, we interviewed the residents about their daily routines: when they are home, when they cook, when the lights are on, and how warm they keep their apartments. We turned these answers into our own schedules. We provide them as a ready-made group, so you can use them without rebuilding anything. [Download tenement_program.gh]
1. Open tenement_program.gh (File > Open). Select the whole "Tenement Program" group with a selection window, copy it, and paste it into your own file.
2. The group contains everything that makes up our program:
- **Occupancy, lighting and equipment**: each has two Gene Pools, one for weekdays and one for weekends. A Gene Pool is a Grasshopper component that holds a list of sliders. Each one here has 24 sliders, one per hour, from midnight at the top to 23:00 at the bottom. The shape of the sliders is a picture of the residents' day.
- **Heating and cooling setpoints**: one Gene Pool each, used for every day of the week.
- **Infiltration**: a single value.
- All of these are combined in an "HB ProgramType" component, on top of the standard program from 7.2. Anything we didn't define is still taken from the standard program.
3. Disconnect the Relay call “Program" from 7.6 from the program input of HB Room from Solid.

