One time I found that there is modul for arduino for STM32Fx chips and because I already have STM32F4 Discovery board I have played with it. After I compiled blink example and deploy it to Discovery board I created new library for this board.
For now, there are just two commands to set pin direction and set pin output level. Big advatage of Discovery board is, that STM chip are  used also in lots different products and has much more resources than usual arduino.

Until now I make just basic experiment with this board. Here is my development board:

![stm32f4 demo](https://github.com/LubomirJagos/LabVIEW-for-Arduino-Libraries-Packages/blob/master/wikiPictures/stm32f4%20discovery%20demo.JPG)

And this is pin toggling what I tried.

![stm32f4 pin toggle](https://github.com/LubomirJagos/LabVIEW-for-Arduino-Libraries-Packages/blob/master/wikiPictures/stm32f4%20discovery%20code.png)

Biggest advantage in compare with atmel arduino is speed. Discovery board has higher clock speed which provide more computational power.