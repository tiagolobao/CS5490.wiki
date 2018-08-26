Here is the list of the public methods for a simple register reading. It means that has no arguments and returns a double value.

<hr>

**Peak voltage:** (PEAK V) contains the value of the instantaneous voltage sample with the greatest magnitude
detected during the last low-rate interval.<br>

Default = 0x00 0000 <br> Range: of -1.0 < value < 1.0

```C++
 line.getPeakV() //Page 0, Address 36
```
<hr>

**Peak current:** (I PEAK ) contains the value of the instantaneous current 1 sample with the greatest magnitude
detected during the last low-rate interval.

Default = 0x00 0000 <br> Range: of -1.0 < value < 1.0

<hr>

> For more information about each register you can read the [CS5490 Datasheet](http://www.mouser.com/ds/2/76/CS5490_F3-473097.pdf) and look by the number of page and register

<hr>

```C++
 line.getPeakI() //Page 0, Address 37
```
<hr>

```C++
 line.getInstI() //Page 16, Address 2
```
<hr>

```C++
 line.getInstV() //Page 16, Address 3
```
<hr>

```C++
 line.getInstP() //Page 16, Address 4
```
<hr>

```C++
 line.getRmsI() //Page 16, Address 6
```
<hr>

```C++
 line.getRmsV() //Page 16, Address 7
```
<hr>

```C++
 line.getAvgP() //Page 16, Address 5
```
<hr>

```C++
 line.getAvgQ() //Page 16, Address 14
```
<hr>

```C++
 line.getAvgS() //Page 16, Address 20
```
<hr>

```C++
 line.getInstQ() //Page 16, Address 15
```
<hr>

```C++
 line.getPF() //Page 16, Address 21
```
<hr>

```C++
 line.getTotalP() //Page 16, Address 29
```
<hr>

```C++
 line.getTotalS() //Page 16, Address 30
```
<hr>

```C++
 line.getTotalQ() //Page 16, Address 31
```
<hr>

```C++
 line.getFreq() //Page 16, Address 49
```
<hr>

```C++
 CS5490.getTime() //Page 16, Address 61
```