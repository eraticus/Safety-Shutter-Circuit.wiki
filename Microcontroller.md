The heart of the Shutter Circuit is a microcontroller which communicates with the CN Software Shutter Controller, and the ADC boards. The micro used in this project is the ATMega328P DIP28. This micro was chosen because of these three reasons:
* a built in ADC.
* a built in UART.
* an ability to be programmed by Arduino software.

Of these three original reasons, it turned out that the last was most important. I ended up using external ADCs because there were more diodes than ADCs available on the micro.

The software was written within the Arduino IDE. The idea was that it was likely that someone else would have familiarity with the Arduino software, it the program needed modification. It could have been written in native C, and I'm not sure if this was the best choice or not.
