I will cover some details of the firmware implementation on this page.

## Interfacing a shift register
The [74HC595](https://github.com/maikwoehl/matrix/blob/master/doc/74HC595.pdf) is a really simple shift register that has a shift register stage and an output stage. So you can shift a value into the register and then output it on the bus without concerning about undesired behaviour on the bus.



## Simplifcations

