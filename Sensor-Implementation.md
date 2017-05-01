# The Light Sensor Implementation
The light sensor circuit converts infrared light levels to an analog voltage via a trans impedance amplifier circuit. The output of the trans impedance circuit is then run through a comparator to determine of the light levels are above a threshold value. The threshold value is set by a potentiometer voltage divider. When the output of the sensor circuit is above the voltage set by the voltage divider, the threshold output of the comparator goes low. This can be changed to going high if required by switching the inputs of the comparator.
The power requirements of this circuit will quite low. One or two milliamps at most.

## The sensor requires these lines ##
* Power, should be 6 to 12 volts, with a preference for lower voltages. This is due to power dissipated by the regulator.
* Ground, common voltage shared by rest of circuit, including communication

## The sensor delivers these values
1) Fault Output, which indicates of the sensor is seeing too much light.

1) Sensor Output, which is an analog voltage proportional to the light flux upon the photodiode

1) Threshold Output, which is the threshold voltage set by the potentiometer.

If we only care about closing the shutter, then only the first output is important.
If we would like to monitor the values at the sensors, then we also need line 2.
If we want to know what the threshold value is, or set the threshold value, then we need line 3.

