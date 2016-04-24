# How it works

![Aida DSP block diagram](https://github.com/AidaDSP/AidaDSP/blob/master/Images/HowItWorks.jpg)

Aida DSP is board built around ADAU1701 DSP from Analog Devices. This DSP is part of large family of programmable DSPs
called Sigma DSP.
Aida DSP's existing library runs on Arduino Uno/Mega/Due and Energia (TM4C123) and can
simplify a lot the programmer's job when trying to control Sigma DSPs from a microcontroller.

Aida DSP API library is supporting now ADAU170x and ADAU144x, the little and the beast! 
The library is composed by 2 files: AidaDSP.cpp and AidaDSP.h. This is a library written for Arduino/Energia enviroments
and uses a modified custom version of I2C library. 

* [Aida DSP library for Arduino](https://github.com/AidaDSP/AidaDSP/tree/master/Software/Libraries/Arduino/Aida)
* [Modified I2C library for Arduino](https://github.com/AidaDSP/AidaDSP/tree/master/Software/Libraries/Arduino/WireMod)
* [Aida DSP library for Energia](https://github.com/AidaDSP/AidaDSP/tree/master/Software/Libraries/Energia/Aida)
* [Modified I2C library for Energia (TM4C123)](https://github.com/AidaDSP/AidaDSP/tree/master/Software/Libraries/Energia/WireMod)

**IMPORTANT NOTES**
You can find complete guide on how to install these custom I2C libraries [here](https://github.com/AidaDSP/AidaDSP/wiki/Install-libraries-and-dependencies). 

When working with Sigma DSP ICs, programmer has to write his DSP program (Audio processing algorithm) with
Sigma Studio, an IDE which features graphical programming. 

![Sigma Studio's worksheet](https://github.com/AidaDSP/AidaDSP/blob/master/Images/sigma_studio.jpg)

This procedure is similar to many existing graphical programming enviroments such as **Max/MSP**. The difference is that at compiling time assembler code is generated that runs into DSP hardware, increasing performance. 

For going deeper in Sigma Studio usage, please read the appropriate chapter [here](https://github.com/AidaDSP/AidaDSP/wiki/Sigma-Studio-Programming). 

When the programmer has finished his audio algorithm then he need a way to download it to DSP. In Sigma Studio
there is a menu utility called _export system files_ that saves on your computer an .xml file with the name
of your Sigma Studio project. This file is very important: when the user created his algorithm he picked from Sigma Studio
library some _processing blocks_ or _cells_. These _cells_ are for example an **equalizer** or a **volume control**.
Every _cell_ has its own _address_ giving the microcontroller the possibility of modifying _cell_ parameters while audio
algorithm is running (DSP program).

We've made a Java utility called **AidaDSPHeaderFileGenerator**: this program
is a tool which converts .xml Sigma Studio files in C header file (**.h**) ready to be included in a microcontroller code and called _**AidaFW.h**_

You can find this useful tool [here](https://github.com/AidaDSP/AidaDSP/tree/master/Software/Java/AidaHeaderFileGenerator/bin)

The programmer now can switch working on Arduino/Energia IDE. To test his Audio program he can 
make a simple sketch like this:

```
#include <Arduino.h>
#include <Wire.h>
#include "AidaFW.h"
#include "AidaDSP.h"

void setup()
{
  // put your setup code here, to run once:
  
  // DSP board
  InitAida();	// Initialize DSP board
  digitalWrite(RESET, HIGH); // Wake up DSP
  delay(100);  // Start-up delay for DSP
  program_download();    // Here we load program, parameters and hardware configuration to DSP
  delay(20);
}

void loop()
{
  // put your main code here, to run repeatedly:

}
```

This sketch basically call two functions of Aida DSP API: `InitAida();` and `program_download();`.

The first function, `InitAida();` is called to configure _RESET_ and _SBOOT_ pins as well as I2C port. In this function
also _ENCODER_ interrupts are configured: this generally change from board to board but with AidaDSP API
programmer doen't have to take care of. 

The second function, `program_download();`, is called after _RESET_ signal goes _high_: its purpose's to 
download the DSP program previously developed in Sigma Studio to DSP _everytime_ board is powered or after a reset.
At the time of writing, the DSP program is saved in microcontroller's _flash_ memory.  

You may be interested in a complete guide on [how to create an audio project from _**Sigma Studio**_ to Arduino _**code**_](https://github.com/AidaDSP/AidaDSP/wiki/Reference-example-introduction). 


 
  