<u>Software Release Change Log for CASSYS</u>
### Version 1.1.0

#### Simulation Engine
##### New additions:
1.	ASTM E2848 Mode: ASTM E2848 mode is now available as a simulation mode. Users can now simulate system performance using coefficients determined as defined by the ASTM E2848 standard. The reference guide has been updated to document and explain the calculation of system power.
2.	Simulation mode is now modularized: Simulation configuration and calculations are handled by individual classes (e.g. GridConnected.cs) to simplify how the simulation proceeds and the correct outputs are calculated. This improves and enforces a structure to further development of new simulation modes. 

#### Interface
##### New additions:
1.	ASTM E2848 Mode: ASTM E2848 mode now available from Intro page. A new sheet has been added to accept user input and write them into the CASSYS project file (.csyx).
##### Bug Fixes:
1.	Hide temperature and wind speed as available outputs in Radiation mode (as they are not available).

### Version 1.0.0
The new additions and bug fixes applied in Version 1.0.0 are as follows:
#### _Simulation Engine_
#### New Additions: 
1. _Horizon_: Users can specify horizon profiles in one degree increments and CASSYS will calculate the horizon shading factors

#### Bug Fixes:
1. _Transformer power loss model_: now quadratic with respect to input power as per physical models guide (changed from v 0.9.3)
2. _Calculated module temperature_: incorrect calculation when convective heat transfer constant and wind speed were provided; calculation now matches physical models guide.
3. _TM3 files_ are now read and simulated correctly; previously the temperature columns were interpreted incorrectly.

#### _Interface_
#### New additions:
1.	Added the ability to specify a horizon at 1⁰ intervals in the azimuth, and simulate horizon shading effects
2.	Reading of OND and PAN files: now reads PAN and OND files compatible with PVsyst < v6.4. 
3.	Added code to csyx: to improve backward compatibility
4.	Added a new method of transformer definition, that enables users to define the transformer with physically meaningful inputs (specifically related to the transformer test documentation)
#### Bug Fixes:
1.	CSV formatting issue: changing “Rows to skip” now dictates the determination of the timestamp at which data begins (“data begins at” cell)
2.	Climate file preview reset: Preview now resets if an invalid column number is selected
3.	Summary sheet shown: the summary sheet is not shown unless a summary is created
4.	Several usability improvements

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