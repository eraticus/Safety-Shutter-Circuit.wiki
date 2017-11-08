Welcome to the Safety-Shutter-Circuit wiki!

The shutter will have these subsystems
* light level sensors. Analog transimpedance amplifier
* comparators to determine if light level is too high
* latched shutter switch. Latched so closed shutter is not reset if light level error condition is fixed. Also, without this shutter might oscillate between states if the light level is close to or on the threshold.
* ADC to convert light level analog voltages to binary representation.
* communication via RS-232 to LANTRONIX EDS16PR terminal server.

[Safety Shutter Overview](Safety-Shutter-Overview)