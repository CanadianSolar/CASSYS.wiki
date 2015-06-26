<u>Software Release Change Log for CASSYS</u>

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