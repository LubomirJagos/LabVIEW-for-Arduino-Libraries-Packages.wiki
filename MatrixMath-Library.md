For my own purposes I was thinking about implement matrix math to Arduino Compiler for LabVIEW. Maybe it looks useless, but with matrix computation you can implement derivative equations or something else. In short why to not have this feature :D ?

![matrixmath pallete](https://github.com/LubomirJagos/LabVIEW-for-Arduino-Libraries-Packages/blob/master/wikiPictures/matrixmath%20pallete.png)

Again I browsed arduino forum to find somethin useful and I found library from RobH45345. First I was thinking about implementing matrix with integers and then with double numbers, in the end I implement everything only with double, because result of operations with matrixes would be probably everytime only double number not integer.

Now there was question how to represent matrix in code itself. The most simple and elegant solution is using 1D arrays and telling each operation how many rows and columns passed matrix contains.

![creating matrix](https://github.com/LubomirJagos/LabVIEW-for-Arduino-Libraries-Packages/blob/master/wikiPictures/matrixmath%20creating.png)

![creating matrix translator](https://github.com/LubomirJagos/LabVIEW-for-Arduino-Libraries-Packages/blob/master/wikiPictures/matrixmath%20creating%20front.png)

Development boards for this library are same as for complex numbers, just plain arduino.

![matrixmath development board](https://github.com/LubomirJagos/LabVIEW-for-Arduino-Libraries-Packages/blob/master/wikiPictures/extended%20math%20and%20matrix%20demo.JPG)