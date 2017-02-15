The Latch is the interface between the microcontroller, the comparators, and the shutter. By latching the shutter closed when there is a fault, we ensure that the shutter remains closed, and does not open if conditions momentarily cause the comparators to be released from the error condition that caused the initial closing in the first place.

The latch will be implemented either as an !S-!R latch chip (if available, and an actively supported part), or as two NAND gates wired as a !S-!R latch.

Questions:
* Should the latch be wired such that the !S cannot be pulled down if !R is currently being pulled down explicitly to avoid "not allowed" state of both inputs pulled low?