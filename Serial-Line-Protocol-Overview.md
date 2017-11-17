The protocol that is used between the Shutter circuit and the CN Shutter Controller is simple and human readable. It is conducted over RS232 9600 8-1-NONE serial with no hardware handshaking (3 wire).

There are six commands. These commands do not take arguments, are case insensitive, and (for human convenience) do not require the entire word to be spelled out. For instance "O", is enough to open the shutter.

These commands are:
 * STATUS --
Returns a comma separated array of integers. The first integer represents the shutter closed flag with 1 meaning CLOSED, and 0 meaning OPEN. The next number represents the fault flag with 1 meaning the shutter was closed due to too much flux, and 0 meaning that there is no pending fault. The next stream of 10 numbers represents the current diode flux levels interleaved with their corresponding threshold values. The first four pairs are from the dewar diodes, and the last pair is from the shutter diode.
 * OPEN --
Opens the shutter if it is closed, and if there any fault is cleared. Otherwise, it does no operation.
 * CLOSE --
Closes the shutter.
 * CLEAR--
Clears the shutter fault flag, allowing the shutter to be reopened.
 * HELP --
Lists the commands available.
 * HELLO --
Replies with a friendly message. Used to test the parser. Does not change the state of the shutter circuit.