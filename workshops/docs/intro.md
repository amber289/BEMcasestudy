# Building Energy Modeling Case Study
We test this handoff on a real building:  **220 E 10th Street**, a six-story, pre-1980 tenement building in Manhattan's East Village (case study type: *calibrated model of an existing building, as a baseline for retrofit*).

The same building is modeled along the path a project would actually take:
1. **Architecture side: Rhino + Grasshopper (Ladybug Tools / Honeybee).**
   Massing is turned into thermal zones, with adjacencies, adiabatic party walls,
   hosted windows, constructions, loads and schedules.
2. **Handoff: export to OpenStudio**
    a full model (geometry and all energy inputs), and
3. **Engineering side: OpenStudio and eQUEST.**
