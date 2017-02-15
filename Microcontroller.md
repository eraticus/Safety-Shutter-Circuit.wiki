I am planning on using an ATMega328P microcontroller for this project.
This choice is based mostly upon my own familiarity with programming and using this chip.
The ATMega328P has:
* a built in ADC.
* a built in UART.
* an ability to be programmed by Arduino software.

Here are some open questions:
* Will we need to use an external ADC in order to reduce noise? I can turn on the ADC, then sleep till interrupted by the ADC, which would decrease switching noise of the microcontroller.
* Alternatively, if noise is a problem, then the internal ADC of the ATMega328P can be used. The microcontroller can shutdown all of its timers except for the ADC timer to reduce noise. I think it would be simpler to use an external ADC with an interrupt, but both of these alternates need to be investigated.
* There is a possibility that the ADC will be inside the dewar. In this case, we will need a differential driver to get the ADC value from the dewar over a long cable to the electronics.