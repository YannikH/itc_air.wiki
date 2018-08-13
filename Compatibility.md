ITC Air compatibility can be set up completely through config. For full functionality it requires the addition of hardpoints to aircraft, and the addition of the itc_air class to the aircraft.

Example:
``class itc_air_default_jet {
    `class rover {`
        `capable = 1;`
        `frequency_default = 5784;`
    `};`
    `targeting_user = "pilot";`
    `hmd = 1;`
    `tgp = 1;`
    `wso = 0;`
    `class mfd_left : mfd_plane {};`
    `class mfd_right : mfd_plane {};`
    `systems[] = {"UFC","SOI","TAXI","DSMS","MAVERICK","MFD","MFD_L","MFD_R","HMD","AUTOPILOT","AP-MAN","ROVER","SADL","FCS"};`
    `mfdApps[] = {"DSMS","TGP","STAT","TAD","STPT","OPT","MAV"};`
    `mfdType = "classic";`
};``