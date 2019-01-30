This wiki page is extremely important to read before using your Super Sensor Breakout and explains what each jumper on the back of the board actually does.

## Power Jumpers

### BMP_EN

Solder the jumper or pull the pin high to switch on power for the BMP388. 

### SHT_EN

Solder the jumper or pull the pin high to switch on power for the SHT35-D. 

### BNO_EN

Solder the jumper or pull the pin high to switch on power for the BNO055. 

## MCP23008 Jumpers

### A0 (Address pin 0), A1 (Address pin 1) and A2 (Address pin 2)

These pins or jumpers allow for many different I2C addresses as shown in the table below. HIGH means connect to VCC and LOW means connect to GND - this can be done with the pins or by using the jumpers. I2C addresses are hexadecimal but I have included the 7 bit binary version to show what changes (1s and 0s).

|A0|A1|A2|I2C Address (Hexadecimal)|I2C Address (Binary)|
|:---:|:---:|:---:|:---:|:---:|
|LOW|LOW|LOW|0x20|0100000|
|HIGH|LOW|LOW|0x21|0100001|
|LOW|HIGH|LOW|0x22|0100010|
|HIGH|HIGH|LOW|0x23|0100011|
|LOW|LOW|HIGH|0x24|0100100|
|HIGH|LOW|HIGH|0x25|0100101|
|LOW|HIGH|HIGH|0x26|0100110|
|HIGH|HIGH|HIGH|0x27|0100111|

## BMP388 Jumpers

### BMP_ADDR/SDO

The state of the jumper or the pin (SDO) changes the I2C address of the BMP388 whilst I2C on the BMP388 is enabled. Connecting it to ground changes the last bit of the I2C address to 0, making the I2C address 0x76 (1110110) and connecting it to VCC changes the last bit of the I2C address to 1, making the I2C address 0x77 (1110111). Please note this pin/jumper must be connected to either ground or VCC for I2C to work.

### BMP_I2C_EN

Solder the jumper or pull the pin high to enable I2C on the BMP388. Leave unconnected if you want to use SPI.

## SHT35-D Jumpers

### SHT_ADDR

The state of the jumper or the pin changes the I2C address of the SHT35-D. Connecting it to ground changes the last bit of the I2C address to 0, making the I2C address 0x44 (1000100) and connecting it to VCC changes the last bit of the I2C address to 1, making the I2C address 0x45 (1000101). Please note this pin/jumper must be connected to either ground or VCC for I2C to work.

## BNO055 Jumpers 

### BNO_I2C_EN

Solder the jumper or pull the pin high to enable I2C on the BNO055. Leave unconnected if you want to use UART or HID-I2C.

### BNO_ADDR

The state of the jumper or the pin changes the I2C address of the BNO055 whilst I2C on the BNO055 is enabled. Connecting it to ground changes the last bit of the I2C address to 0, making the I2C address 0x28 (0101000) and connecting it to VCC changes the last bit of the I2C address to 1, making the I2C address 0x29 (0101001). Please note this pin/jumper must be connected to either ground or VCC for I2C to work.

### PS0 (Protocol Select Pin 0) and PS1 (Protocol Select Pin 1)

These pins select the protocol used by the chip (I2C, UART or HID-I2C). I2C and UART are connected with the BNO_I2C_EN jumper so as long as that jumper is set up correctly leave these unconnected. However, to use HID-I2C both jumpers (PS0 and PS1) need to be soldered.

TODO:
* Add photos
