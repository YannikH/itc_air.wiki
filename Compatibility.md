ITC Air compatibility can be set up completely through config. For full functionality it requires the addition of hardpoints to aircraft, and the addition of the itc_air class to the aircraft.

## ITC Air Class
### Example
````
class itc_air_default_jet {
    class rover {
        capable = 1;
        frequency_default = 5784;
    };
    targeting_user = "pilot";
    tgp = 1;
    wso = 0;
    systems[] = {"UFC","SOI","TAXI","DSMS","MAVERICK","MFD","MFD_L","MFD_R","HMD","AUTOPILOT","AP-MAN","ROVER","SADL","FCS"};
    mfdApps[] = {"DSMS","TGP","STAT","TAD","STPT","OPT","MAV"};
    mfdType = "classic";
};
````

This is the basis for enabling ITC Air Systems on an aircraft. It consists of the following parts:

### Legacy values

`tgp = 1;`: This value will determine whether the TGP will have the new values overlayed, this will be replaced with a TGP system in a future update.

`targeting_user = "pilot";`: This value can be either pilot or gunner, and determines on which crew member's device the rover code will function.

`wso = 0;`: determines whether the aircraft has the WSO TGP enabled.

### Rover

The Rover is set up by adding the rover subclass, the first step of enabling it is adding the `capable = 1;` value, the second value, `frequency_default = 5784;` is the frequency the rover will be set to by default. Alongside this, ROVER also needs to be added as a system.

Rover currently is confirmed to work with planes that implement the Jets DLC PilotCamera, effects with other aircraft may differ.

### Systems

The systems array defines a list of systems that will be running on the aircraft, currently not all ITC Air features are ran through this systems format, but ideally this will change in the future.

#### System Requirements & Apps

Systems & Apps can be dependent on each other to fully function.

| __System__ | __Function__ | __Requirements__ | __Apps__ |
|-------------|------------|------------|------------|
|UFC|Up-Front Controller, adds the number pad with hotkeys and mouse interaction|||
|SOI|Sensor Of Interest, adds all sensor manipulation hotkeys|MFD||
|TAXI|Adds reverse taxiing and taxi speed limiter|UFC||
|DSMS|Generates and implements munitions profiles|MFD|DSMS|
|MAVERICK|Adds Maverick targeting system|SOI|MAV|
|MFD|Adds MFDs|UFC||
|MFD_L|Enables left MFD|MFD||
|MFD_R|Enables right MFD|MFD||
|HMD|Enables Scorpion HMD|*MFD,*SOI|*OPT|
|AUTOPILOT|Enables autopilot||*OPT|
|AP-MAN|Enables manual adjustment of HDG/ALT AP mode|MFD,AUTOPILOT|SYS|
|ROVER|Rover Video Downlink|MFD|OPT|
|SADL|Implements EPLRS Blue Force Tracking for TAD and HMD|*HMD|*TAD|
|FCS|Fire Control System for CCRP |DSMS,HUD|DSMS|
|FCR|Fire Control Radar|MFD,SOI|FCR|
|F181E|Implements manual bomb bay opening for F-181E|MFD|OPT|
|ACMI|Not Implemented - Generates ACMI Logs for Tacview playback|MFD|OPT|
|GCAS|Ground Collision warning|*MFD|OPT|
|AGCAS|Automatic Ground Collision Avoidance System|AUTOPILOT,*MFD|OPT|
|TGP|Targeting Pod Symbology & functionality|||
|WPT|A-10C EGI inspired Waypoint System||STPT|
|TAD|Tactical Awareness Display system||TAD|
|HUD|Heads Up Display|||

*Optional, not required


### MFD Apps

This lists the apps that will be available on this aircraft's MFDs, the first 4 apps will automatically be placed on the bottom side of the MFD, always quickly accessible, the following will occupy the left side first, and then the right, allowing a total of 15 apps.

#### App List

| __App__ | __Function__ |
|-------------|------------|
|DSMS|Manage weapons and weapon profiles|
|TGP|View and manipulate TGP, enable IR Marker & Laser Spot Tracking|
|STAT|Navigation info, Damage status & Systems restarting|
|TAD|Moving Map, with EPLRS display when SADL active|
|STPT|Steerpoint management|
|OPT|General system options|
|MAV|Maverick & Laser Maverick targeting|
|FCR|Fire Control Radar|


### Future-proofing Systems & Apps

Additional systems can be added to the systems list, and it will not cause any errors. On aircraft start-up, as the aircraft runs through the systems list, it will first check if any systems exist with that name, if not it will skip them. This allows you to add as of now unimplemented systems without causing any problems.

Apps cannot be left unimplemented.

### Setup examples

These systems and apps could be mixed and matched to match the real world capabilities of an aircraft, or implement any features you desire an aircraft to have.

#### Modern multirole fighter(F-18, F-16, Vanilla aircraft)

This implements pretty much everything ITC Air has to offer

For two-seaters like the F/A-18F, set `WSO = 1`
````
class rover {
    capable = 1;
    frequency_default = 5784;
};
targeting_user = "pilot";
tgp = 1;
wso = 0;
mfdApps[] = {"DSMS","TGP","STAT","TAD","STPT","OPT","MAV","FCR","WPN"};
systems[] = {"UFC","SOI","TAXI","DSMS","MAVERICK","FCR","MFD","MFD_L","MFD_R","HMD","AUTOPILOT","AP-MAN","ROVER","FCS","ACMI","SADL"};
mfdType = "classic";
````

#### 3rd generation fighter(F-4, Viggen)

Removes the HMD, TGP, TAD, rover and SADL
````
class rover {
    capable = 0;
};
targeting_user = "pilot";
tgp = 0;
wso = 0;
mfdApps[] = {"DSMS"","STAT"","STPT","OPT","MAV","FCR"};
systems[] = {"UFC","SOI","TAXI","DSMS","MAVERICK","FCR","MFD","MFD_L","MFD_R","AUTOPILOT","AP-MAN","ACMI"};
mfdType = "classic";
````

#### Modern helicopter

Basic navigational features
````
class rover {
    capable = 0;
};
targeting_user = "pilot";
tgp = 0;
wso = 0;
mfdApps[] = {"DSMS"","STAT"","STPT","OPT"};
systems[] = {"UFC","SOI","DSMS","MFD","MFD_L","MFD_R","ACMI"};
mfdType = "classic";
````


#### Attack helicopter

Basic navigational features, rover VDL
````
class rover {
    capable = 1;
    frequency_default = 5784;
};
targeting_user = "pilot";
tgp = 0;
wso = 0;
mfdApps[] = {"DSMS"","STAT"","STPT","OPT"};
systems[] = {"UFC","SOI","DSMS","MFD","MFD_L","MFD_R","ACMI"};
mfdType = "classic";
````

## ITC Air Munitions

ITC Air uses a series of custom hardpoints, munitions and magazines. Magazine classnames are madeby combining the ammo name with the hardpoint name, so for example, dual GBU-38, is `itc_hp_bru55` with `ITC_ammo_gbu38`, so the magazine would be named `itc_hp_bru55_ITC_ammo_gbu38`.

| __Hardpoint__ | __Hardpoint name__ | __Munitions__ |
|-------------|-------------|------------|
|Dumb bombs|itc_hp_dumb|Mk82, GBU-12, CBU-87, CBU-100|
|Smart bombs|itc_hp_smart|GBU-38, GBU-54|
|Rocket pod|itc_hp_dumb_rocket|M151 HE, M156 WP, M151 APKWS|
|Lau-117 Maverick rail|itc_hp_lau117|AGM-65E/K/G|
|BRU-33 Dual rack|itc_hp_bru33|Mk82, GBU-12, CBU-87, CBU-100|
|BRU-55 Smart dual rack|itc_hp_bru55|GBU-38, GBU-54|
|BRU-55/LAU-117 Dual maverick rail|itc_hp_bru55_lau117|AGM-65E/K/G|
|BRU-42 Triple rack|itc_hp_bru42|Mk82, GBU-12, CBU-87, CBU-100|
|BRU-61 Quad rack|itc_hp_bru61|GBU-39 SDB|
|Cruise missiles|itc_hp_harpoon|JASSM|

The distinction between smart and dumb hardpoints was made to reflect the real life presence of a 1760 connector, a data connector used to allow the airplane to communicate with the bomb, which is why the GBU-12 uses a dumb bomb hardpoint, as it does not require any special connectors.