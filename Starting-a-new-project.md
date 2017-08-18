This tutorial page explains how to set up an initial executable project based on the XPD library. The choice of the development environment is not specified here, but there are a number of free IDEs that can be used (the full list is available [here](http://www.st.com/en/development-tools/stm32-ides.html?querycriteria=productId=LN1200)). The demonstration uses the STM32F303CBT6 chip as an example, for other devices all the _STM32[...]_ folder and file references change reflecting the device type.

## Step 1: Import the necessary library files to your project
The following folders with their entire contents are required for the XPD library to compile:
* The Cortex M core instructions and descriptors from [CMSIS/Include](../tree/master/CMSIS/Include)
* The device family dependent descriptor headers, e.g. [CMSIS/Device/ST/STM32F3xx/Include](../tree/master/CMSIS/Device/ST/STM32F3xx/Include)
* The device family dependent XPD library, e.g. [STM32F3_XPD](../tree/master/STM32F3_XPD)

These folders (in case of XPD library, [/inc](../tree/master/STM32F3_XPD/inc)) shall be added to the compiler include path.

## Step 2: Copy the template startup files
The template files have to be copied in your project location. The CMSIS device templates (e.g. for [STM32F3xx](../tree/master/CMSIS/Device/ST/STM32F3xx/Source/Templates)) contain the _system_stm32f3xx.c_ file, and the compiler dependent startup assembly files.

The former implements the `SystemInit()` function, which is called during startup, before entering the `main()` function. This function's implementation can be customized depending on the user application needs, however the `XPD_RCC_Deinit()` and `XPD_Init()` calls shall be kept in all cases to ensure proper XPD operation.

The latter is the assembly code for startup RAM initialization and jumping to main, as well as defines the interrupt vector table. It shall be selected according to the toolchain compiler and the device type (e.g. for GNU ARM Compiler: [startup_stm32f303xc.s](../blob/master/CMSIS/Device/ST/STM32F3xx/Source/Templates/gcc/startup_stm32f303xc.s)). Editing this file is seldom justifiable and not recommended.

## Step 3: Set up the XDP drivers configuration
The XPD library requires a configuration header ([xpd_config.h](../blob/master/Projects/UsbVirtualComPort/BSP_STM32F072B-Discovery/xpd_config.h)), which is used to specify the following information:
+ the device descriptor (e.g. `#include "stm32f303xc.h"`)
+ the XPD modules to use (e.g. `#define USE_XPD_TIM`)
+ define certain system external information (supply voltages, external oscillator values)
+ define vector table location, which is then used by `SystemInit()`

## Step 4: Create and configure linker file(s)
Depending on the toolchain a separate linker script has to be added to the project. One can acquire a linker script by generating a project using [STM32CubeMX](http://www.st.com/en/development-tools/stm32cubemx.html) (which tool is recommended for peripheral mapping purposes as well) and extracting the resulting file. Alternatively, the linker scripts contained in [Projects](../blob/master/Projects) can be used as template - for GNU ARM Compiler.

## Step 5: Implement user code
A functioning program requires the implementation of a main.c source with the following minimal contents:
```C
int main(void)
{
    while(1) { }
}
```
In order to utilize the XPD provided API, the appropriate XPD module headers shall be included. Further details on the usage of XPD are explained in the other Wiki chapters.

## Step 6: Compile, flash and debug on the target
After having completed the previous steps and properly setting up the toolchain, the project should build successfully. To flash the program on an ST-LINK connected target one can use [STM32 ST Link Utility](http://www.st.com/en/embedded-software/stsw-link004.html). An On-Chip Debugger such as [OpenOCD](http://openocd.org/getting-openocd) is recommended for debugging the application on the device - in case the development environment has no built-in solution.