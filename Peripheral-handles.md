In the XPD drivers, handles are the central reference that facilitate the global control of a peripheral instance. They achieve this by holding references to:
1. The address of the peripheral register space (including a [bit-band alias address](Utilizing-Cortex-M--bit-banding#how-xpd-utilizes-bit-banding), where applicable)
2. The peripheral's clocking control function
3. Lower-level dependencies (e.g. NVIC interrupt lines, pins, DMA channels) setup and teardown callouts
4. User-subscribed callback functions
5. DMA handles for each transfer request

Additionally the handles may contain certain (e.g. data transfer) state information in order to provide a more integrated API.

Using the handle-based API calls to control the peripherals allows the programmer to have two distinct layers of firmware code, one being the device pinout specific board support layer, the other being the peripheral-user application.

# Walkthrough

The following chapters will introduce the reader to the proper use of XPD peripheral handles, demonstrating all common use cases step-by-step through a simple timer example.

> In order to compile the XPD TIM driver, the symbol `USE_XPD_TIM` shall be defined either in _xpd_config.h_, or as a build symbol.

## 1 - Defining a handle

A handle itself is a global variable which should always be initialized using the peripheral specific macro:
```C
/** @file bsp.c */
#include <xpd_tim.h>

TIM_HandleType demoTmr = NEW_TIM_HANDLE(TIM1, NULL, NULL);
```
The `NEW_TIM_HANDLE()` macro sets all of the handle variables to a safe initial value, therefore the handle variable is instantly ready for use by the application. The first parameter of this macro is always the peripheral instance itself, and it should always be written without macro aliasing (e.g. defining _TIMx_ as _TIM1_, then passing _TIMx_ as parameter here), as this would prevent setting the clocking control function reference. The second parameter is the dependency setup callback function reference (invoked during `XPD_TIM_Init()`), while the third is the teardown one (invoked during `XPD_TIM_Deinit()`). In case the peripheral doesn't have any dependencies, these fields can be set to _NULL_, and no callbacks will occur.

## 2 - Using a handle for API calls

Now that the handle has been defined in a (board-specific) source file, the peripheral can be managed by the application code. The below code demonstrates how a timer can be used in polling mode to periodically execute a specified function each millisecond.

```C
/** @file app.c */
#include <xpd_tim.h>

extern TIM_HandleType demoTmr;

int main(void)
{
  /* This form of initialization sets unspecified fields to zero */
  TIM_Counter_InitType timerSetup = 
  { 
    .Mode = TIM_COUNTER_UP,
    /* Multiply Prescaler and divide Period with x > 0 
     * in case Period value exceeds timer resolution */
    .Prescaler = 1,
  };

  /* Period = timer frequency / desired update frequency */
  timerSetup.Period = XPD_TIM_GetClockFreq(&demoTmr) / 1000;

  /* Return value explicitly ignored - init is always successful */
  (void) XPD_TIM_Init(&demoTmr, &timerSetup);

  XPD_TIM_Counter_Start(&demoTmr); /* Timer is started */

  while (1)
  {
    while (XPD_TIM_GetFlag(&demoTmr, U) == 0) { /* Wait for the timer period to elapse */ }
    XPD_TIM_ClearFlag(&demoTmr, U); /* Clear update flag */

    msAction(); /* Perform action each millisecond */
  }
}
```
The generic handle control model requires the first API call of any peripheral to be the __Init()_ function - the only exception being the [peripheral clock configuration](XPD-Clock-Management#3---clock-source-configuration-of-selected-peripherals) functions, as seen here as well. This function enables the clocking for the peripheral, sets up the peripheral according to the provided generic configuration data, and calls the dependency initialization (if exists). The __Start()_ function actually commences a certain peripheral action (in this case it starts the timer's counter). Any process that has been started can be stopped using the corresponding __Stop()_ API call.

Getting and clearing peripheral flags is implemented with simple macros, therefore the flag names are always peripheral specific, nevertheless they can be found in the code's doxygen documentation as well as in the reference manuals.

## 3 - Using interrupt-based handle callbacks

As it has been mentioned before, the handles provide callback services which the application can subscribe to. These callbacks are implemented with the use of interrupt service routines. Care must be taken as even though the XPD API performs the peripheral interrupt request setup, the interrupt line has to be enabled in the NVIC module as well to be functional. As these interrupt lines are allocated differently throughout the STM32 devices, they are bound to the board-specific firmware level. The updated implementation would look like this:

```C
/** @file bsp.c */
#include <xpd_tim.h>

static void demoTmr_depInit(void * callerHandle)
{
  XPD_NVIC_EnableIRQ(TIM1_BRK_UP_TRG_COM_IRQn);
}
static void demoTmr_depDeinit(void * callerHandle)
{
  XPD_NVIC_DisableIRQ(TIM1_BRK_UP_TRG_COM_IRQn);
}
TIM_HandleType demoTmr = NEW_TIM_HANDLE(TIM1, demoTmr_depInit, demoTmr_depDeinit);

/* Global interrupt handler related to the timer's interrupt line */
void TIM1_BRK_UP_TRG_COM_IRQHandler(void)
{
  XPD_TIM_UP_IRQHandler(&demoTmr);
}
```
The above code demonstrates how to implement simple dependency callback functions, which change the interrupt line control status depending on the peripheral initialization state. It also shows how to map an interrupt handler to a peripheral handle-based interrupt-servicing XPD call. Each peripheral with interrupt-triggering capabilities has at least one `XPD_{PERIPH}_IRQHandler()` function, which should be called with the interrupt line related handle reference. In case of multiple such functions, the naming similarities give away the solution.

For the application side, things get much easier. The callback function has to be implemented, and its reference has to be set in the handle's appropriate field (always within its Callbacks structure).

```C
/** @file app.c */
#include <xpd_tim.h>

extern TIM_HandleType demoTmr;

static void OnPeriodElapsed(void * callerHandle)
{
  msAction(); /* Perform action each millisecond - in interrupt context */
}

int main(void)
{
  /* This form of initialization sets unspecified fields to zero */
  TIM_Counter_InitType timerSetup = 
  { 
    .Mode = TIM_COUNTER_UP,
    /* Multiply Prescaler and divide Period with x > 0 
     * in case Period value exceeds timer resolution */
    .Prescaler = 1,
  };

  /* Period = timer frequency / desired update frequency */
  timerSetup.Period = XPD_TIM_GetClockFreq(&demoTmr) / 1000;

  /* Return value explicitly ignored - init is always successful */
  (void) XPD_TIM_Init(&demoTmr, &timerSetup);

  demoTmr.Callbacks.Update = OnPeriodElapsed; /* Set callback function pointer */
  XPD_TIM_Counter_Start_IT(&demoTmr); /* Timer is started with Update interrupt request */

  while (1) {}
}
```
The callback function can be used as any handle's any callback, as long as the function prototypes are matching. A callback can be discontinued by stopping the interrupt-triggering operation, by disabling the peripheral interrupt request or the NVIC line, or by setting the handle's field to _NULL_.