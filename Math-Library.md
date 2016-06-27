In compiler itself there are just basic math functions. If you want to do some extend math like square root of numbers or logarithm you can't. For this I implement math library for arduino. It contains probably everything needed and provide good base for creating more complex math operations.

Library webpage: http://www.nongnu.org/avr-libc/user-manual/group__avr__math.html

![math pallete](https://github.com/LubomirJagos/LabVIEW-for-Arduino-Libraries-Packages/blob/master/wikiPictures/math%20pallete.png)

It's for AVR but ESP core libraries also contain its implementation, so you are not supposed to use just Atmel arduinos. All operation are done with double numbers because their outputs would be most of time float numbers.

As development board were again used just plain arduinos.

![math dev platform](https://github.com/LubomirJagos/LabVIEW-for-Arduino-Libraries-Packages/blob/master/wikiPictures/extended%20math%20and%20matrix%20demo.JPG)