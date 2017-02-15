The light sensor will be based upon a photodiode sensitive to the wavelength of light, and the intensity of light we expect in the dewar, in order to be able to measure both normal and abnormal light levels.

Light impressed upon a photodiode produces a (basically) proportional current, and this current can be converted to a proportional voltage via a transimpedance amplifier circuit. Since the light levels will in general be quite low, we should consider a T network, or a two stage solution. Also, the current produced by the photodiode will probably be within the range of leakage current on the board, so we will need to use careful layout technique, and use guard rings around the amplifier input(s). We should use low current bias op amps, or perhaps a chopper amp, since we will be using high gain, which will amplify any voltage offset or current offset.

Since our feedback resistor(s) will be large, we also need to place a cap in parallel with the feedback network to reduce Johnston noise to a minimum. This will create a time constant that we need to minimize to order to maximize the speed of the sensor.

The application note from Microchip AN951 has an excellent discussion on the design of a transimpedance op amp circuit design. Need to go over the math for the sensor and the amplifier candidates to see if a) The design can be made stable and b) calculate the capacitor value for the feedback network.

Using a double op amp design to increase gain might be inevitable. Perhaps the transimpedance stage done with a low current bias op amp, to reduce error due to I(bias)*R(feedback), followed a low voltage offset op amp, like a chopper amp, if required to get the voltage to within reasonable levels for an ADC stage.

The [Microchip 6001](http://ww1.microchip.com/downloads/en/DeviceDoc/21733j.pdf) series of op amps have extremely low bias current, measured in the pico amps, and very low bias voltage. they might be good candidates.