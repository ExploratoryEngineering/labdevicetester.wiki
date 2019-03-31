**Note: We haven't been successful measuring the R410M yet, but here's our current learnings.**

The AT-commands have been tested with an Arduino MKR NB 1500 that has R410M on board. To send AT-commands to the [SerialSARAPassthrough example](https://github.com/arduino-libraries/MKRNB/blob/master/examples/Tools/SerialSARAPassthrough/SerialSARAPassthrough.ino) running on the Arduino to make it work as a bridge between the computer and the modem. Unfortunately we can't use the MKR NB 1500 for power measurements, since the 3v8 VCC to the R410M is not exposed on the board.

For the power measurements we've attempted to use the EVK-R410M, but unsuccessfully so far. Here is what we've attempted.

## Using mini-USB and power supply to the EVK-R410M

Powering the EVK-R410M with the DC-power supply and connecting to the computer with a mini-USB cable works fine. The serial adapter shows up, and we're able to successfully connect on 115200 baud and communicate with the modem.

### Add shunt resistor
The EVK-R410M has a jumper (J404) to do power measurements on only the modem and not the rest of the board. We have removed this jumper, and connected both leads to a breadboard with a 10 Ohm resistor connecting them. Then we've connected the positive of them to ADC+ on the Otii and the negative to ADC+. Another jumper wire has been connected to the AGND on the Otii.

Now we get power measurements on the Otii, but we're not able to connect to the R410M anymore.

**Did we use a too large shunt resistor?**

## Power using the VCC jumper (J404)
In an [Otii forum post regarding N2, they recommend powering using the VCC jumper](https://forum.qoitech.com/t/sara-n2-power-measurement/211/7). When not using the power supply, we can't use usb for serial communication with the R410M. So then we have to connect directly to the RXD- and TXD-pin on the EVK-R410M. However the [UART on the R410M use 1.8V logic level][2], and the cable we have is 3.3V.

### 1.8V<->3.3V using logic-level converter
We tried using a [bi-directional logic-level converter](https://www.elfadistrelec.no/en/channel-bi-directional-logic-level-converter-adafruit-395-logic-level-converter/p/30091215) to convert 1.8V <-> 3.3V, but the serial output was garbled. This is how we connected it:

[R410M][4] | [395][3] | [395][3] | FTDI cable
------|-----|-----|-----------
V_INT (J301 Pin 36) | VCCA | VCCV | 5V
TXD (J301 Pin 15) | A1 | B1 | TX (3.3V)
RXD (J301 Pin 16) | A2 | A2 | RX (3.3V)
GND (J301 Pin 7)| GND | GND | GND (using a breadboard)

**Could we have used the 395 wrong? The FTDI-cable we had has 5V power, but 3.3V TX/RX - which might cause too low output on the R410M side.**

### Set Otii to 1.8V IO logic
According to the docs, setting the IO voltage of the Otii to 1.8V should also affect RX/TX (on the Otii).

Tried connecting RX and TX from the R410M to the Otii and configure the Otii to 115200 baud. Did not get any response when sending commands, so seems like it doesn't work. This method would also not work to run the lab test, since we wouldn't be able to send commands to the R410M from our program. So I don't think it's worth investigating further.

[1]: https://www.u-blox.com/sites/default/files/EVK-R4_UserGuide_%28UBX-16029216%29.pdf
[2]: https://www.u-blox.com/sites/default/files/SARA-R4-N4_DataSheet_%28UBX-16024152%29.pdf
[3]: https://www.adafruit.com/product/395

