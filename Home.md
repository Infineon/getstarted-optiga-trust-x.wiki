# Get Started with OPTIGA™ Trust X Evaluation Kit

<a name="top"></a>

[tocstart]: # (toc start)

  * [Introduction](#introduction)
  * [Project Structure](#project_structure)
  * [Getting the code](#getting_the_code)
  * [Getting DAVE™](#getting_dave)
  * [Work with Get Started project in DAVE™](#work_with_project)
      * [Import](#import_project)
      * [Build](#build_project)
      * [Flash and Debug](#flash_debug_project)
  * [Code footprint](#code_footprint)

[tocend]: # (toc end)

<a name="introduction"></a>
## Introduction

<a name="project_structure"></a>
## Project structure
The project consist of the DAVE™ specific files and folders, and an integrated git submodule from the OPTIGA™ Trust X hostcode [repository][optiga_repo].
This is a ready to work DAVE™ project prepared to demonstrate features of the OPTIGA™ Trust X security chip.

<a name="getting_the_code"></a>
## Getting the code
Clone the repository with the [Git GUI](https://gitforwindows.org/) by issuing the following command
```
git clone --recursive https://github.com/Infineon/getstarted-optiga-trust-x.git
```
<a name="getting_jlink"></a>
## Getting Jlink™
Download the latest version from [here](https://www.segger.com/downloads/jlink/).

<a name="getting_dave"></a>
## Getting DAVE™
You can download the latest version of DAVE™ IDE from the [official website](https://infineoncommunity.com/dave-download_ID645). You need to get used to the concept of Eclipse IDE.

<a name="work_with_project"></a>
## Work with Get Started project in DAVE™

<a name="import_project"></a>
### Import
Open the follwing dialog window _File->Import...->Infineon->DAVE Project_
Depending on how did you get you have two options:
1. If you have cloned the repository then set "Select Root Directory" and browse till the cloned getstarted-optiga-trust-x folder. In this case you should see the _xmc\_application_ project appear. Figure below depicts the final result.
2. If you have downloaded the .zip archive then set "Select Archive File" and browse to the downloaded archive file. You should see the _xmc\_application_ project appear. Figure below depicts the final result.

<p align="center">
  <img width="500"
src="https://github.com/Infineon/Assets/raw/master/Pictures/optiga_trust_x_getstarted_import.jpg">
</p>

At the end you need to press _Finish_

The final project should be similar to what is depicted in the picture below

![Import and Ready to Build][dave_import_1]

[Top](#top)

<a name="build_project"></a>
### Build
To build the project you need to press the _Project->Build Active Project_ menu item. Below you can find a successful build output in a console

![Build Result][build]

[Top](#top)

<a name="flash_debug_project"></a>
### Flash and Debug
OPTIGA™ Trust X evaluation kit has build-in debugger, which can be accessed via the Micro USB Port on the **right** side, as depicted below.

<p align="center">
  <img src="https://www.infineon.com/export/sites/default/_images/product/evaluation-boards/OPTIGA-trust-x-eval-kit.jpg_123076721.jpg">
</p>

In order to Debug/Flash the board you need to create a new debug configuration via DAVE™. For this you need to click on a green bug symbol on the DAVE™ instrument panel and press it. Afterwords you need to create a new "GDB SEGGER J-Link Debugging" by double clicking on  it. The result should look similar to the figure below

<p align="center">
  <img width="700" 
  src="https://raw.githubusercontent.com/Infineon/Assets/master/Pictures/optiga_trust_x_getstarted_debug.jpg">
</p>

You don't need to change any parameter in the configuration, just click the Debug button (the board should be connected to your PC)

You might be requested to update the firmware of the SEGGER J-Link Debugger. It is recommended to update it when requested.

The result debug session should be similar to the figure below

![DAVE™ Debug][debugsession]

<a name="debug_output"></a>
## Debug output
In see debug output via uart to have to attach this [adapter](https://www.sparkfun.com/products/12731) to the evalkit.


`Adapter -> XMC4500`
`Rx  -> P5.0`
`Tx  -> P5.1`
`GND -> GND`

Use a terminal programm like putty on windows with baudrate 9600 to connect to the kit.
<p align="center">
  <img width="500"
src="https://raw.githubusercontent.com/Infineon/getstarted-optiga-trust-x/master/asset/xmc_pinout.PNG">
</p> 

<a name="code_footprint"></a>
## Code footprint

All measurements in [this](https://github.com/Infineon/optiga-trust-x/wiki/Code-Footprint) Wiki entry were performed with the setup explained above 

[Top](#top)

[dave_import]: https://github.com/Infineon/Assets/raw/master/Pictures/optiga_trust_x_getstarted_import.jpg
[dave_import_1]: https://raw.githubusercontent.com/Infineon/Assets/master/Pictures/optiga_trust_x_getstarted_import_1.jpg
[build]: https://raw.githubusercontent.com/Infineon/Assets/master/Pictures/optiga_trust_x_getstarted_build.jpg
[debugsession]: https://raw.githubusercontent.com/Infineon/Assets/master/Pictures/optiga_trust_x_getstarted_debugsession.jpg
[optiga_repo]: https://github.com/Infineon/optiga-trust-x