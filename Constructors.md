<h2> CS6590 Constructor </h2>

In order to avoid using the same UART control pins as the computer USB, the CS5490 library only uses Hardware Serial on ARDUINO MEGA and ESP32 because they have more than one Hardware Serial Pins.<br>

The arguments names and they explanation:

* MCLK: Value in Mhz of the Cristal used on CS5490 (Obs: the value of MCLK_default constant is 4.096)

* rx: UART upload

* tx: UART download pin

<h4> ARDUINO (UNO, NANO, etc) and ESP 8622 </h4>

```C++
CS5490 line(MCLK,rx,tx);
```

<h4> ARDUINO MEGA AND ESP32 ONLY </h4>

```C++
CS5490 line(MCLK);
```

<h2> Example </h2>

```C++
#include<CS5490.h>
#define rx 13
#define tx 12

CS5490 line(MCLK_default,rx,tx);
```

