To implement complex math to LabVIEW I used complex math library found on official arduino webpage from Rob Tillaart.

Library webpage: http://arduino.cc/playground/Main/ComplexMath

Complex numbers library pallete:

![complex numbers pallete](https://github.com/LubomirJagos/LabVIEW-for-Arduino-Libraries-Packages/blob/master/wikiPictures/complex%20numbers%20pallete.png)

There is problem that complex numbers itself are objects so when I create complex number and use it in some complex operation I have to first pass its class reference to that function and then take operation output. This is done using pointers and because pointers in arduino are 32b (4B, long) numbers outputs all opperations is that type.
Beware that complex numbers exist in MCU memory, so there is Delete.vi to clean them. It is good practice after stop using them remove them from memory also.

This is how it's implemented creating complex number:

![vi's output pointer](https://github.com/LubomirJagos/LabVIEW-for-Arduino-Libraries-Packages/blob/master/wikiPictures/complex%20numbers%20output%20pointer.png)

![translator code for create complex number](https://github.com/LubomirJagos/LabVIEW-for-Arduino-Libraries-Packages/blob/master/wikiPictures/complex%20numbers%20creating.png)

As testing platform are used just plain arduinos :D there is no need ny external module, here is my DIY:

![complex number dev platform](https://github.com/LubomirJagos/LabVIEW-for-Arduino-Libraries-Packages/blob/master/wikiPictures/extended%20math%20and%20matrix%20demo.JPG)