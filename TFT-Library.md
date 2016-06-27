I got from eBay this cheap display and starts playing with it. Arduino contains in basic libraries TFT display library so I have implement it. There are many display, I used one on picture below, this display communicate over SPI.

![tft display type](https://github.com/LubomirJagos/LabVIEW-for-Arduino-Libraries-Packages/blob/master/wikiPictures/tft%20display.jpg)

TFT library API: https://www.arduino.cc/en/Reference/TFTLibrary

![tft display pallete](https://github.com/LubomirJagos/LabVIEW-for-Arduino-Libraries-Packages/blob/master/wikiPictures/tft%20pallete.png)

Commands are pretty straightforward. Instances of TFT display are created in memory so you are not limited to only one display.
Demo which I used is just displaying basic geometries (rectangle, circle) and fill them with red color.

![tft demo](https://github.com/LubomirJagos/LabVIEW-for-Arduino-Libraries-Packages/blob/master/wikiPictures/tft%20demo.JPG)

This is running code.

![tft code](https://github.com/LubomirJagos/LabVIEW-for-Arduino-Libraries-Packages/blob/master/wikiPictures/tft%20code.png)