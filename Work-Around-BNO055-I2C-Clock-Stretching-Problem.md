Unfortunately, clock stretching with the I2C pins on all Pis returns corrupted data as the chip used in all Pis has a fault in one of the silicon wafers (read more [here](http://www.advamation.com/knowhow/raspberrypi/rpi-i2c-bug.html)). Broadcom (the designers of the chip) seem to have fixing this a long way down their to do list - probably due to the high cost of redesigning part of the chip. This means we need a work around for this bug and we have several options.

### Bit Banging I2C

One solution is to use the pigpio library to bit bang I2C on a pair of spare GPIO pins. This allows for clock stretching. 

Reference - [http://abyz.me.uk/rpi/pigpio/python.html#bb_i2c_open](http://abyz.me.uk/rpi/pigpio/python.html#bb_i2c_open)

### Lower The Baudrate

Reportedly, reducing the I2C to 50KHz eliminates the I2C data corruption. This can be done in terminal by entering `sudo modprobe -r i2c-bcm2708` then `sudo modprobe i2c-bcm2708 baudrate=50000`.

TODO:
* Add bit banging I2C script and test it