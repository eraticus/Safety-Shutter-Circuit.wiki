# The Light Sensor Implementation
## Op Amp Circuit
A light striking an infrared photodiode is converted to an analog voltage proportional to the current via a basic transimpedance amplifier circuit. The gain of the circuit can be adjusted via the feedback resistor, which has been set to 10MOhms. There is a capacitor in parallel with the feedback diode to stabilize the amplifier, which also acts as a low pass filter.

## Comparator circuit
An 11 turn potentiometer is placed between the 5V rail and ground to produce an adjustable "threshold" voltage. This voltage is then compared to the output of the op amp circuit with an op amp comparator. With the op amp circuit's output higher than the threshold voltage, the fault line goes low. Otherwise it is at 5V.

## Power
Power supplied by the ADC circuit is reduced to 5V via an on board linear regulator.

## The sensor delivers these values
1) Fault Output: 5V means the op amp output is below threshold. 0V means the op amp output is above threshold.

1) Sensor Output: analog voltage directly from the op amp circuit. Proportional to the IR flux on the diode.

1) Threshold Output: Voltage set by the potentiometer.