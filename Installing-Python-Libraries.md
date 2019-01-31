The Super Sensor Breakout currently uses several Python libraries as well as a Python library made by me to manage the functions of the MCP23008 (enabling/disabling I2C, turning off sensors etc.) to work with a Raspberry Pi. **Note - I2C must be slowed down to 50KHz for the BNO055 to work with the Pi due to a clock stretching hardware fault** 

Here is a table of the Python libraries we need and how to install them and some extra info:

|Library Name|How To Install|Link to PyPi Project|What it does|
|:---:|:---:|:---:|:---:|
|adafruit-circuitpython-mcp230xx|`pip install adafruit-circuitpython-mcp230xx`|[https://pypi.org/project/adafruit-circuitpython-mcp230xx/](https://pypi.org/project/adafruit-circuitpython-mcp230xx/)|To communicate with the MCP23008|
|Adafruit-BNO055||`pip install Adafruit-BNO055`|[https://pypi.org/project/Adafruit-BNO055/](https://pypi.org/project/Adafruit-BNO055/)|To communicate with the BNO055|
|adafruit-circuitpython-bmp3xx|`pip install adafruit-circuitpython-bmp3xx`|[https://pypi.org/project/adafruit-circuitpython-bmp3xx/](https://pypi.org/project/adafruit-circuitpython-bmp3xx/)|To communicate with the BMP388|
|adafruit-circuitpython-sht31d|`pip install adafruit-circuitpython-sht31d`|[https://pypi.org/project/adafruit-circuitpython-sht31d/](https://pypi.org/project/adafruit-circuitpython-sht31d/)|To communicate with the SHT35-D|

TODO:
* Add other libraries required that should be installed by default