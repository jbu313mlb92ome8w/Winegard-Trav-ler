## Use
Method to control Trav'ler using the dcmc menu using the rotctl protocol that is widely used.<br>
Currently meant to be used after ODU is fully booted. Designed around Method 4 on [Auto Home and Search](https://github.com/jbu313mlb92ome8w/Winegard-Trav-ler/wiki/Standard--ODU--Hardware--Auto-Home-and-Search); however, any of the methods that do not generate "??" and "SLK" in the dcmc menu will work. Method 1 or 2 is the easiest way to test out the script.
The .csv files are required for operation. They are a part of ensuring safe movements made by programs that give position data/movements. Custom tables can be generated  (see atos_table.py) or the included can be modified to suite your needs.<br>
While using the dcmc menu does allow for both elevation and azimuth moves to be done at the same time there appears to be a hard limit of 14.9° max elevation before triggering an elevation motor stall. This script accounts for that limitation by adding a delay between sending the elevation and azimuth movements, only if that criteria is met. The lowest delay I was able to find that worked is 1.1 seconds; this may also be a firmware limitation. If you encounter elevation motor stall events or find that the elevation does not move during 15°+ elevation movements trying increasing the `START_GAP_SEC` variable. As far as I know, this limitation only applies to going to a home/park position or positioning for another pass; either are not time sensitive events and the delay does not matter.<br>

## Config
#### Tier 1 - Pointing Geometry: Tuned per Install, Most Likely to Change
- HEADING_DEG = True north heading. All azimuths are calculated with this. 
  - Example: Dish moved to 5 degrees and compass reads 0 (true north). HEADING_DEG = 0 - 5 = -5.
- AZ_MIN_DEG = Safeguard minimum azimuth degree. Must also be in atos csv file to go to value.
- AZ_MAX_DEG = Safeguard maximum azimuth degree. Must also be in atos csv file to go to value.
- EL_MIN_DEG = Safeguard minimum elevation degree. Must also be in atos csv file to go to value.
- EL_MAX_DEG = Safeguard maximum elevation degree. Must also be in atos csv file to go to value.

#### Tier 2 - Position Behavior: Tracking Feel and Idle Behavior
- DEADBAND_DEG = Minimum position change before a new move command is issued; requests smaller than this are ignored.
- QC_TOLERANCE_DEG = Degrees of allowed deviation between commanded and actual position.
- PARK_AZ_DEG = Azimuth park position when no commands have been received after IDLE_PARK_SEC is met. Flags --park/--no-idle-park needed.
- PARK_EL_DEG = Elevation park position when no commands have been received after IDLE_PARK_SEC is met. Flags --park/--no-idle-park needed.
- IDLE_PARK_SEC = Time to wait until moving to park position.
- SK_ZERO_ANGLE = Useful if using an antenna that requires an offset from 0 position.
- ZERO_SK_ON_START = True/False to enable setting the skew at every script start. It doesn't take much to manually/hand move/wind to change skew motor position.

#### Tier 3 - Stall Avoidance: Measured Limits, Change Only if Stalling Occurs
- EL_CONCURRENT_MAX_DEG = Elevation maximum degree difference before triggering START_GAP_SEC delay. Max is 14.9 degrees, anything over will trigger elevation motor stall.
- START_GAP_SEC = Time delay for large continuous movements. Min is 1.1 seconds.
- SAFE_POWER = False/True to completely run elevation motor first then azimuth motor for 14.9°+ moves only. Smaller movements still run together.
- SAFE_POLL_MAX / SAFE_POLL_INTERVAL = Timeout seconds before azimuth motor runs anyway. Defaults of 240 and 0.25 are more than generous to make sure elevation movement is complete.
- SAFE_POLL_MAX = Only applies if SAFE_POWER/--safe is used. How many times to check if elevation motor is done moving.
- SAFE_POLL_INTERVAL = Only applies if SAFE_POWER/--safe is used. How often to check if elevation motor is done moving. 

#### Tier 4 - Protocol Internals: Do NOT Edit Without Running the Test Campaigns
- DCMC_ALLOWED = {"p", "s", "i", "t"} = Safeguard to make sure no other dcmc commands can be run.
- MOTOR_AZ = Azimuth motor number. Feeds several features.
- MOTOR_EL = Elevation motor number. Feeds several features.
- MOTOR_SK = Skew motor number. Feeds several features.
- EL_STEPS_TO_PKG = {20800: "lg", 10750: "sm"} = Used to determine is what Trav'ler elevation motors are present. Feeds several features.
- SETTLE = Serial command delay.
- INFO_STRING = Blurb at script start.

## Safeguards
Multiple layers of safeguards have been implemented, even at the cost of some VERY minor increased processing.
- Only certain set of allowed dcmc commands.
- Script config limits.
- Angle to Step(atos) tables that only have safe positions to go to, degrees and motor steps. Information on default atos tables:
  - Azimuth: 5 to 445
  - Elevation: -5 to 94
  - Skew: -90 to 90
    - No skew data is currently output by any known program. These are safe values though.
  - The tables are generated at 0.1 steps increments to help with rounding and best accuracy. 
  - "lg_*.csv" if for LG models and "sm_*.csv" is for SM models. This matters do not misname custom atos tables.
  - If the requested position is not in the table then the Trav'ler does not and can not go to the position.
  - The atos command could be used directly per position request to avoid the need for the tables, but that would void this intentional safeguard.

## Limitations
This script does not account for passes that cross the azimuth limits. That is a limit of receiving live position data from the controlling software. A software that preprocesses passes and then calculates the best start position to prevent or minimize azimuth resets needs to be used.
