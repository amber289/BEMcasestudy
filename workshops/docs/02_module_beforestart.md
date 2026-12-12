# Simulation Setup
Before running any simulation, set up the software and files used throughout this tutorial: Rhino with Grasshopper for modeling, our Rhino layer template, the case study model and its weather file, Ladybug Tools (installed through Pollination on Windows) for building the energy model in Grasshopper, and OpenStudio for running the simulations. Make sure the versions of Ladybug Tools and OpenStudio match, as noted in [2.5](https://amber289.github.io/BEMcasestudy/workshops/docs/02_module_beforestart.html#openstudio).

## Rhino for 3d modeling
Install Rhino 8 with Grasshopper: <a href="https://www.rhino3d.com/download/archive/rhino/8/latest/" target="_blank">here</a>

## Rhino Template 
Download the rhino8 template file: [BEM_layer_template_rh8](../downloads/BEM_layer_template_rh8.3dm)

Download the rhino7 template file: [BEM_layer_template_rh7](../downloads/BEM_layer_template_rh7.3dm)

## Case study model & its weather file
Download the Tenement building Rhino8 model from Github: [TenementBuilding_Example_rh8](../downloads/TenementBuilding_Example_rh8.3dm)

Download the Tenement building Rhino7 model from Github: [TenementBuilding_Example_rh7](../downloads/TenementBuilding_Example_rh7.3dm)

Download the weather files folder from Github: here

## Pollination Grasshopper plugin for simulation
1. Install Pollination for Grasshopper: here
2. Mac users: the Pollination installer is Windows-only. Install Ladybug Tools from [Food4Rhino](https://www.food4rhino.com/en/app/ladybug-tools) instead, following the [Mac installation steps](https://github.com/ladybug-tools/lbt-grasshopper/wiki/1.2-Mac-Installation-Steps). On Apple silicon Macs (M1 to M5), the installer will ask you to install Rosetta 2 first. To install it, run this command in Terminal: softwareupdate --install-rosetta --agree-to-license

## OpenStudio
Ladybug Tools uses OpenStudio (which includes EnergyPlus) to run energy simulations.
1. Windows: OpenStudio is already included in the Pollination installer, so you can skip this step.
2. Mac: install the OpenStudio SDK yourself. Its version must match your Ladybug Tools version (Ladybug Tools 1.10 needs OpenStudio 3.10.0). See the compatibility matrix: [Compatibility Matrix](https://github.com/ladybug-tools/lbt-grasshopper/wiki/1.4-Compatibility-Matrix)

![compatability matrix](../static/beforestart/beforestart2_1.png)

Download OpenStudio 3.10.0 here: [OpenStudio v3.10.0](https://github.com/NREL/OpenStudio/releases/tag/v3.10.0). Under Assets, download the file ending in Darwin-arm64.dmg for Apple silicon Macs (M1 to M5), or Darwin-x86_64.dmg for Intel Macs.
When the installer asks for the Installation Folder, choose /Users/[your username]/ladybug_tools/openstudio and keep all components checked.

![compatability matrix](../static/beforestart/beforestart2_2.png)
