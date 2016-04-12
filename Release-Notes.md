<u>Software Release Change Log for CASSYS</u>

### Version 0.9.3
The new additions and bug fixes applied in this new version of CASSYS are listed below:
##### New Additions:
1. _Trackers:_ CASSYS now has the capability to simulate systems that use trackers to optimize the incidence angle and maximize incoming radiation. Backtracking strategies can also be implemented for a few tracker types. Tracker limitations can also be specified by the user in the interface. 
1. _Shading Model:_ The shading model has been extended as appropriate to the different array types. The cell based shading model is implemented for trackers where multi-row parameters can be defined.
1. _Radiation Mode:_ To enable radiation modelling without system definitions, a new mode can be selected from the Intro sheet that eliminates the need for the user to skip through pages and allows valid outputs to be requested from the program.
1. _Inverters:_ Mono-phase inverters can now be simulated using CASSYS (previously limited to Bi/Tri-Phase)
1. _Output File Scheme:_ The CSYX file only contains outputs requested by the user and not the entire list as in previous versions. This allows for easier automation and better readability of the CSYX file.

##### Bug Fixes:
1. _Lat/Long Definition:_ Values for Lat and Long close to the equator caused incorrect conversion between decimal and deg,min,sec format

### Version 0.9.2 & 0.9.1
The new additions and bug fixes applied in this new version of CASSYS are listed below:
#### Simulation Engine:
##### New Additions:
1. _PVArray Model:_ Users can now specify an IAM Profile in 5° increments (Version 0.9.1)
1. _Simulation:_ Users can now perform irradiance calculations (Transposition, De-transposition) without defining a system
1. _Radiation Processing:_ Users can now specify the tilt of the irradiance measurement device (if different than the tilt of the array)

##### Bug Fixes:
1. _Radiation Processing:_ Negative irradiance values read from the climate file would not refresh till the next positive value was encountered
1. _Shading for Fixed Tilt Array:_ Incorrect Diffuse and Albedo shading factors have now been fixed 
1. _PVArray Model:_ Change in modelling the thermal coefficient of the diode ideality factor
_Note: This value was previously fixed at -0.001 /°C_

#### CASSYS Interface:
##### New Additions:
1. _Climate File Sheet:_ Accepts Meter tilt and Azimuth in the event they do not match the array tilt
1. _Losses:_ Allows specification of IAM Profile in accordance with Simulation Engine changes above
1. Several Usability Improvements

##### Bug Fixes:
_Module/Inverter Selection:_ Selected Inverter and Modules would not load properly if imported from PAN or OND files.

***

### Version 0.9
First Version of CASSYS