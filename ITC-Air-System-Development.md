# Aircraft System Development

This guide will go over the basics of creating a system for ITC Air Systems. It will explain common folder structure, naming schemes, and how it ties in to the rest of the mod.

## System concept

The idea of "systems" in itc air are functionality sets that can be added to aircraft by including them in the "systems" array in the itc_air config class(see compatibility docs for config classes).

Systems are initialised when a player enters an aircraft, and they are shut down when a player leaves the aircraft or dies.

## folder structure and naming scheme

![Folder structure](https://i.imgur.com/qgGyu0G.png)

Every system is a separate folder that packs to a separate pbo. Pictured is the GCAS(Ground Collision Avoidance System) system, which warns players of ground collisions, and when combined with the AGCAS(Automated GCAS) system can initiate the auto-pilot to avoid collisions.

Systems folders are named itc_air_sys__name_