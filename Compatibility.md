ITC Air compatibility can be set up completely through config. For full functionality it requires the addition of hardpoints to aircraft, and the addition of the itc_air class to the aircraft.

## ITC Air Class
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

## Legacy values

`tgp = 1;`: This value will determine whether the TGP will have the new values overlayed, this will be replaced with a TGP system in a future update.

`targeting_user = "pilot";`: This value can be either pilot or gunner, and determines on which crew member's device the rover code will function.

`wso = 0;`: determines whether the aircraft has the WSO TGP enabled.

## Rover

The Rover is set up by adding the rover subclass, the first step of enabling it is adding the `capable = 1;` value, the second value, `frequency_default = 5784;` is the frequency the rover will be set to by default.


