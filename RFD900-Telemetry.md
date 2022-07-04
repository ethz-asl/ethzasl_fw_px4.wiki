The pinout of the RFD900 is as the following
- [Pixhawk4 pintout](http://www.holybro.com/manual/Pixhawk4-Pinouts.pdf)
- [RFD900 pinout](https://files.rfdesign.com.au/Files/documents/RFD900%20DataSheet.pdf)

The connection can be done as the following

| Pin | Signal | Volt |Pin | Signal | Max Volt |
| --- | --- | --- | --- | --- | --- |
| 1(red)  | VCC | +5V | 5  | Vusb | +5V |
| 2(black)  | TX(out)  | +3.3V | 7  | Rx | +5V |
| 3(black)  | RX(in)   | +3.3V | 9  | VCC | +5V |
| 4(black)  | CTS(in)  | +3.3V | 3  | VCC | +5V |
| 5(black)  | RTS(out) | +3.3V | 11  | VCC | +5V |
| 6(black)  | GND  | GND | 1(red)  | 1 | 0V |
