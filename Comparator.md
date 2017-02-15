The comparator will compare the voltage coming from the light sensor to a reference voltage level. The reference voltage level can probably be set via a voltage divider. We could try to clean up any noise by running Vdd through a linear voltage regulator or voltage reference first, then cutting the voltage via a divider.

The calculation of the voltage level depends upon the current level that the scientists determine is the threshold for closing the shutter. I will need help with this. However, after the current level is calculated, a voltage level can be calculated.

Alternatively, we can set the feedback network to output a specific voltage, such as that output by a good quality reference, and use a reference directly as an input to the comparator.

The output of the comparator should be open drain, in order to interface with the latch, which will have multiple inputs. If the output is not open drain, then we can use a 74HC14 chip as an open drain interface.

Questions:
* Will we need to hold the comparator so that it does not set the SR-Latch during communication? This is a possibility that the switching noise of the RS232 transceiver will affect the ADC readings.
* How will we set the initial latch condition at power up? Is it acceptable for this to be done manually by someone physically? Can the latch position be set by computer after startup? Should it perhaps be set to close at startup of the microcontroller, then opened by command after the startup sequence?