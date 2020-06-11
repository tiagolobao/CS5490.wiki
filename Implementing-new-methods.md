Because Baris needs and a think could be useful for others, here some tutorial:

Implementing methods for every register would take a lot of effort, so I made it simpler and just implemented the basic ones, and now I'll explain how to create your own methods for your specific project.

Starting from one that alreade exists, the 
```C++
 line.getPeakV()
```
If we look how this is implemented (below), we can see that read action specifies from which register the data is took from (in this case page zero and register 36)
```C++
double CS5490::getPeakV(){
	this->read(0,36);
	return this->toDouble(23, MSBsigned);
}
```
the returned data is stored in the _data property, which is private, so you don't have access outside the class scope (you can use the readReg method to get the raw data).
The last line, the "toDouble" method, transforms the raw data (3 bytes) into a double number, easier to process and show in your application


## adding your method step by step

Let's look at some more complex case

1) look where your data is located in the registers. let's take for example to create an activator for `High-Pass Filter`:
The datasheet has this information at page 34

>6.6.3  Configuration 2 (Config2) – Page 16, Address 0 <br>
>Default = 0x10 0200 <br>
>IFLT[1:0] Filter enable for current channel. <br>

 7  | 6  | 5  | 4     | 3     | 2     | 1     | 0  
----|----|----|-------|-------|-------|-------|-------
 0  | 0  | 0  |IFLT[1]|IFLT[0]|VFLT[1]|VFLT[0]|IIR_OFF

2bit data | meaning
----------|-------------------
00        | No filter (Default)
01        | High-pass filter (HPF) on current channel
10        | Phase-matching filter (PMF) on current channel
11        | Rogowski coil integrator (INT) on current channel


So the important information:

Page is 16
Address is 0
The bits 3 and 4 stands for the activation of filters for the current (The one we will focus here)
The value we want to put at those bits is 0b01 (HPF)

Let's go to the code to make a method just for activating the HPF for current:

```C++
CS5490::setCurrentHPF(){
  // Prevents clearing other configurations
  this->read(16,0);
  // Set new byte values
  this->data[3] |= 1 << 3; // set bit 3
  this->data[3] &= 0b11101111; // clear bit 4
  // Writes the new configuration
  this->write(16,0);
}
```

For this specific case, there are other ways to implement, but this is the most educational way a thought.

PS: Remember to add the new method at cs5490.h file. Just follow the pattern from the others (and be sure you put it as public)
