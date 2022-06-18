In addition to the standard reverse, set zero and set max commands commonly seen in astronomy focussers, the SympleAstroFocus also has a number of parameters that can be tuned to allow it work over

## General options

### Moving Current: (1 - 32)
This controls the scaling of the motor current when performing moves. 32 corresponds to the full current as determined by your combination of sense resistors and vref, whilst 1 is 1/32 of that full current.

* _Lower this value to reduce standby power consumption and thermal load on motor_
* _Raise if the motor is not moving smoothly when doing a move_

### Holding Current: (1 - 32)
This controls the scaling of the motor current when stopped. 32 corresponds to the full current as determined by your combination of sense resistors and vref, whilst 1 is 1/32 of that full current.

* _Lower this value to reduce standby power consumption and thermal load on motor_
* _Raise if the motor is slipping when not moving_

### Motor Speed: (1x - 4x)
Controls the speed at which step pulses are issued for all moves. Speed of 1x rate chosen arbitrarily due to the variation in steppers/gears/focussers that could be connected to output.

* _Lower if concerned about impact of imaging train crash at speed or gears in system not rated for higher speeds_
* _Raise if impatient for your autofopcus runs to complete_ 🙂


## Autohoming setup