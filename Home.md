<h1> Welcome to the CS5490 wiki! </h1>
Here you can find the introduction for the CS5490 usage. This page is incomplete so if you have any suggestions or issues to report you can contact me tiago.blobao@gmail.com

[CS5490 Datasheet](http://www.mouser.com/ds/2/76/CS5490_F3-473097.pdf)

***

<h1> Step by step </h1>


<h2> Hardware </h2> You can see a complete energy node circuit of this [Smart home energy monitoring & management system](https://www.instructables.com/id/Smart-home-energy-management-system-SHEMMS/)

![Energy Node Circuit](https://cdn.instructables.com/FK9/BED6/HZB3IS5B/FK9BED6HZB3IS5B.LARGE.jpg?auto=webp&width=1015)

<h2> Instance the class </h2>
Here you will learn how to correctly make a cs5490 instance for you board

1. Arduino UNO and ESP8622
Custom Arduino Boards uses software serial, so you need to define TX and RX pins.
```C++
CS5490 line(MCLK,rx,tx);
```

2. ESP 32 and Arduino MEGA
It uses by Serial2 default.
```C++
CS5490 line(MCLK);
```

<h2> Begin communication </h2>
At setup code, you need to begin serial communication. 

 ```C++
line.begin(baudRate);
```

<h2> Reading and Writing </h2>
See Methods page and choose a register to read or write <br>
You can read any register with

 ```C++
line.readReg(page, address);
```

You can write any register with

 ```C++
line.write(page, address, value)
```