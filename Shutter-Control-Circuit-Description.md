The shutter control circuit is the most complicated of the three circuits.
## primary duties:
5. Distribute Power to the ADC boards (which then distribute power to the sensor boards).
1. Respond reflexively to a !Fault going low from any of the ADC boards by latching the shutter closed.
2. Report the current light levels of any and all sensors.
2. Report light level history.
3. Respond to requests via RS-232 to open and close the shutter
4. Report any current faults, and the state of the shutter externally via LEDs.

In addition, the shutter circuit housing will have these indicators and controls.
1. LED indicating that there is a current light overload condition.
2. LED(s) indicating the current state of the shutter as being open (to light) or closed.
3. A momentary toggle switch to open the shutter
4. A momentary toggle switch to close the shutter.
5. A toggle to disable the reflexive closing of the shutter. (This will be needed for testing and calibration.)

## Description of various subsystems:
### Shutter Latch
The shutter latch is composed of two cross connected NAND gates, and is activated by a low going pulse.
1. The shutter latch controls the state of the shutter mechanism. A latch circuit ensures that the shutter remains closed even if the error condition resolves itself.
### Reflexive Circuit
1. The 2 to 4 fault lines from the ADC boards will be combined via AND gates. This signal in turn will be connected to the latch via a open drain buffer (perhaps composed from two OD inverter gates). This is the complete reflexive circuit.
