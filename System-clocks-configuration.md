This tutorial page explains the steps to configure an STM32 device core to run at a desired clock frequency. The necessary API is available by including the _xpd_rcc_cc.h_ file of the respective package. The clock configuration consists of several individual API calls in order to provide means of error root cause detection for the user.

## System clock sources
The STM32 devices all have a fixed frequency internal RC oscillator (_High Speed Internal_, HSI), and an external oscillator input with crystal driving capabilities (_High Speed External_, HSE). These sources can be selected as direct system clock sources, or they can be connected to the input of a PLL, which allows a much wider set of configurable frequencies.

_Some devices have additional internal oscillators which can be configured in a similar manner as the general ones described below._

### HSI configuration
At device startup the device is always clocked directly from HSI. Therefore by default it does not need to be enabled like all other features. Nevertheless it can be enabled by the `XPD_RCC_HSIConfig(ENABLE);` API call.

### HSE configuration
The XPD library requires precompile time information about the system clock sources for correct operation. Therefore the HSE API is only available when the `HSE_VALUE` is defined as the nominal frequency of the input clock in Hz. Two types of external clock sources can be handled by the STM32 devices:
 - When a simple external clock is connected to the OSC_IN pin, the HSE has to be configured in Bypass mode:
`XPD_RCC_HSEConfig(OSC_BYPASS);`

 - When a crystal or ceramic resonator is connected to OSC_IN and OSC_OUT, the HSE crystal driver has to be enabled: `XPD_RCC_HSEConfig(OSC_ON);`

### PLL configuration
The Phase-Locked Loop of the STM32 devices can scale the input oscillator frequency to a desired value by its (STM32 line specific) multiplier and divider parameters. The State parameter shall be set to _ENABLE_, while the Source shall be set to _HSI_ or _HSE_, and the configuration structure pointer shall be passed to the `XPD_RCC_PLLConfig()` function to turn the PLL on.

## System clock selection and prescaling
The STM32 core is clocked by the _HCLK_, which is fed by the _SYSCLK_ with a prescaler in between. The `XPD_RCC_HCLKConfig()` API call handles together
 1. the SYSCLK input selection of the above sources,
 2. the HCLK input prescaler configuration,
 3. and the number of wait states (latency) for the embedded flash memory.

These settings are interdependent therefore have to be managed in one context. The flash latency is dependent on a number of system parameters, refer to the device's reference manual for details.

The peripheral bus clocks also need to be configured with a proper prescaler value, this can be done by the `XPD_RCC_PCLKConfig()` API for each _PCLK_ independently. Keep in mind that the `ClockDividerType` enumeration has a wider set of values than what can actually be configured. For HCLK prescaler _CLK_DIV32_ setting is prohibited, for PCLK prescalers all values above _CLK_DIV16_ are prohibited.