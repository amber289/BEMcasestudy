# From Design Model to Energy Model: An Architecture-Engineering Hand-off Case Study

At Cooper Union, architecture and engineering students often work together, in research
and in the VIP Solar Decathlon team (now the Building Design Collaborative, BDC).
Building performance simulation is central to this work.

This tutorial is aimed at providing architecture and engineering students with a step-by-step walkthrough of how a design model becomes an analysis model: what needs to be simplified, what information has to be added, and why each step matters for the results. Using one real building as a case study, it also compares three simulation workflows, Rhino + Grasshopper (Ladybug Tools / Honeybee), OpenStudio and eQUEST, showing what each tool is suited for, how a model moves between them, and where their results differ.

## Building Energy Modeling Case Study
The case study building is: a six-story, pre-1980 tenement building in Manhattan's East Village (case study type: *calibrated model for anexisting building, as a baseline for retrofit*).

The same building is modeled along the path a project would actually take:
1. **Architecture side: Rhino + Grasshopper (Ladybug Tools / Honeybee).** Massing is turned into thermal zones, with adjacencies, adiabatic party walls, hosted windows, constructions, loads and schedules.
2. **Handoff: export to OpenStudio** a *full* model (geometry and all energy inputs), and
3. **Engineering side: OpenStudio and eQUEST.**
