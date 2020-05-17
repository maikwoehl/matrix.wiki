I will cover some details of the firmware implementation on this page.

## Interfacing a shift register
<p align="center">
<img width="390" height="217" src="https://cgtykw.db.files.1drv.com/y4mzmAy7DI-kO9P7_BjZb4gAoyTqsDkn1mU-esg1eZKpP68h6vRCrlb3lobe33KC8QY1k47QZNa5509fd78c-zNhPC89JuOf6yg7viQn9z3mRcO27K1IlVIvFO0Ks7NNCRQoYAwnvkxRyMWCT18J0hT-cFro3xjecXljBmZOmp8MCRUwC_5orOa-JJ1O1i6xAMKRk9alWOcRqplPKf0RE6iYg/SR_Logic.png?psid=1" />
</p>

The [74HC595](https://github.com/maikwoehl/matrix/blob/master/doc/74HC595.pdf) is a really simple shift register that has a shift register stage and an output stage. So you can shift a value into the register and then output it on the bus without concerning about undesired behaviour on the bus.

<p align="center">
<img width="371" height="148" src="https://d6sdwq.db.files.1drv.com/y4mwld0k5YKRxqo9no6i8MMA_KOLYNZosFCAg3LoSVOt6H9a5bCAfkE-V62BFOXP8Dhk3XL50-bq5BwWHv_cgnS-m63sZneHtE82wZdOXhZLvpJIarnEcma8Vbjz7h1lGhfuFRHcr14mUNpjDCU-0nHMSAc7dEfqwFfAmkJy0_odMxbB3zS8TLXCfC8-e0lKQiZrWBgGq6glPaPQljLUlLBGA/SR_TruthTable.png?psid=1" />
</p>

According to the truth table above, we can easily shift the values into the register with SI (SDA) and SCK. With RCK the value is latched out. 

A code for that would be this:

```c
#define WAIT_MS 10  // wait for 10ms before clocking the next value.
int sr_push(uint8_t data) 
{
    for (uint8_t i = 0; i < sizeof(uint8_t)*8; ++i)
    {
        switch ((data>>i) & 1)
        {
            case 1:
                DATAPORT |= SDA;
                break;
            case 0:
            default:
                DATAPORT &= ~SDA;
                break;
        }
        CLKPORT |= SCK;
        _delay_ms( WAIT_MS );
        CLKPORT &= ~SCK;
    }
}
```

The 10ms time span before shifting the next value in is very big. But even a crappy oscilloscope can catch up with this.

## Simplifcations

For simplifications I have put the `main()` function into the `future.c` file and implemented it like this:

```c
extern int setup();
extern int loop();
int main(void)
{
    setup();
    while (1) { loop(); }
    return 1;
}
```
That makes me able to call `setup()` and `loop` in the `main.c` file:

```c
int setup() 
{
    board_init();

    return 1;
}

int loop()
{
    PORTB |= (1<<PB2);
    _delay_ms(500);
    PORTB &= ~(1<<PB2);
    _delay_ms(500);

    return 0;
}
```
