Shutter Circuit:
a) The shutter pneumatic valve/solenoid is controlled via a 24V signal.
b) Communication to the ADC board's ADC is via SPI from an ATMega328P 16MHz micro controller to a MCP3008 ADC over SPI. SPI communication is through differential drivers over the cable.
c) Communication with the ADC fault signal is via a 5V logic level line driven by a 74AC gate. A 74AC gate should have enough drive, so that a separate gate driver is not necessary.
d) Communication to the CN Software Shutter Controller software is over a RS-232 (9600 8-1-None). The Shutter Circuit uses its USART peripheral to drive a MAX3222 serial driver circuit, to set the proper physical voltage levels.
e) Communication to USB is done by toggling a switch on the board so that the CMOS level serial signals from the ATMega328P are redirected to a female header, where a USB driver, such as an FT321X or FTDI can be attached to drive a USB cable.
f) Programming the ATMega328P micro controller is done via a 6 pin male header attached to a AVR MKII programmer (or similar).

ADC Circuits:
a) ADC Communication to the Shutter Circuit is via SPI over differential drivers. Since the ADC boards are not masters, they need one differential driver, and 3 differential receivers.
b) Fault to the Shutter Circuit is via 74AC logic gate driving a conductor.
c) Fault from the Diode Circuits is from a 5V signal driven by 74AC logic gates.

Diode Circuits.
a) Fault status is sent to the ADC Circuits via a 5V logic signal.
b) Threshold and Sensor voltages are sent as analog voltages. The distances are short, and the cable is shielded. Otherwise, another technique using digital signals or a modulator would need to be used. This is the only cable that transmits analog values.
