The setup consists of one ECP5 Versa evaluation board plugged into a PCIe x16 slot on a DG31PR Intel Mainboard.

The computer runs a minimal install of Arch Linux with networking and a SSH server.

A second computer to program on and conduct the tests is connected to the Versa over USB.
### Versa configuration
On J50 pins 1-2 and 3-5 are connected.

On J4 pins 2-4 and 3-5 are also connected, which connects PRSNT to GND and connects PRSNT1# to PRSNT2# on the PCIe connector.

SW4 is set to 1: down, 2: up, 3: down, 4: down

There is no 12 V power supply connected since that would conflict with the ATX PSU and power the mainboard.
### Frequency measurements
On X3:4 is a clock output of the RX clock and on X4:28 for TX.