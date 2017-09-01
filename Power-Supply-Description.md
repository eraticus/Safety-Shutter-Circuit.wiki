The power supply consists of a 24V input, which is reduced to 12V, 8V, and 5V

The 12V regulator needs a heatsink, and is used as an intermediate voltage reduction from 24V.
The 8V regulator is used to power the ADC boards, who have on board 5V regulators for their own power needs.
The 5V regulator is used to power logic on the board itself.

5V was chosen so that the ATMega328P board behaves like an Arduino Uno, board when programmed by Arduino software.