# The Light Sensor Implementation
## Op Amp Circuit
A light striking an infrared photodiode is converted to an analog voltage proportional to the current via a basic transimpedance amplifier circuit. The gain of the circuit can be adjusted via the feedback resistor, which has been set to 10MOhms. There is a capacitor in parallel with the feedback diode to stabilize the amplifier, which also acts as a low pass filter.

## Comparator circuit
An 11 turn potentiometer is placed between the 5V rail and ground to produce an adjustable "threshold" voltage. This voltage is then compared to the output of the op amp circuit with an op amp comparator. With the op amp circuit's output higher than the threshold voltage, the fault line goes low. Otherwise it is at 5V.

## Power
Power is supplied by the ADC circuit.

## The sensor delivers these values
1) Fault Output, which indicates of the sensor is seeing too much light.

1) Sensor Output, which is an analog voltage proportional to the light flux upon the photodiode

1) Threshold Output, which is the threshold voltage set by the potentiometer.

If we only care about closing the shutter, then only the first output is important.
If we would like to monitor the values at the sensors, then we also need line 2.
If we want to know what the threshold value is, or set the threshold value, then we need line 3.
