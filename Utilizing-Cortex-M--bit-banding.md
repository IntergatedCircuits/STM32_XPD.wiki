
## What is bit-banding

A [bit-band operation](http://infocenter.arm.com/help/index.jsp?topic=/com.arm.doc.ddi0337h/Behcjiic.html) lets a single load/store operation access a single bit in the memory. In the ARM Cortex M3, M4 and M7 cores, the bit-band operations are supported via separate address regions. The first 1MB of the SRAM and peripheral memory regions (**bit-band regions**) have separate 32MB **bit-band alias** address spaces. It means that in addition to being accessible as normal memory fields, their bits can be individually addressed and read/written.

Bit-banding does not mean that the selected regions have a special memory interface that would let them be accessed in a bitwise way. The CPU detects that a load/store operation uses the bit-band alias address, translates the address to the normal memory region and executes the operation as follows:
* Load: the memory word is read and the selected bit is shifted to the LSB.
* Store: the written bit is shifted to the selected position, then a READ-MODIFY-WRITE is performed on the memory word.


## Why it is useful

There are two main benefits to using bit-banding, **reduced number of operations** and **atomicity** of bit manipulation.

* All masking operations normally associated with bit manipulation on word values can be excluded due to direct bit-accessibility. It takes only one operation (instead of 3) to modify a bit of a memory word, and two operations (read and compare, no masking AND) to determine if a bit field is set or not.
* As bit-band load/store operations are atomic, the bit fields of memory words can be modified by several concurrent threads without race condition, which can happen with normal READ-MODIFY-WRITE operations.


## How to use it
This is the part that in my opinion is not well thought through in the [official documentation](http://infocenter.arm.com/help/index.jsp?topic=/com.arm.doc.dai0179b/CHDJHIDF.html). It uses two macros to produce the separate SRAM and peripheral bit-band alias address based on the original address and the bit offset. This solution results in the recalculation of the alias address every time there is a load/store operation executed, therefore losing the speed advantage of bit-banding.

The XPD library includes a more efficient and elegant way of using bit-band alias addresses. It is a [separate header](../blob/master/CMSIS/Include/core_cmBitband.h) as part of the CMSIS library, and included by the core headers. The transforming of the address to the alias region is separated for the SRAM and the peripheral addresses. They give the correct alias address for SRAM and peripheral bit-band memory regions. The programmer must ensure that the addresses used with these operations are in the bit-band region (typically the SRAM memory is smaller than its 1MB region, so the primary concern is not to use flash and out of range peripheral memory addresses). The macro `PERIPH_BB(Address)` is intended for use with peripheral addresses (which are fixed, known in compile time), while the inline function `SRAM_BB(Address)` is for SRAM addresses (which are determined at link time, therefore they should be calculated in run time).

In the alias region every bit has a word address (the least significant two address bits must always be zero). For this reason the alias addresses should only be used as word-size (32 bit) pointers, as this way the bit offset can be given as the index of the array represented by the alias pointer. The value read from the alias address can only be 1 or 0, and writing a value to an alias address will only consider the LSB of the value. Below are some typical use cases for separate peripheral and SRAM memory types.

### For SRAM addresses
As SRAM memory objects are only given address at link-time (unless it is fixed by linker flags and script), their alias addresses cannot be computed by the compiler, they must be calculated by the CPU during run time. The programmer should keep this difference in mind.
```C
/**
 * @brief Calculates the Hamming-weight of a variable using the function parameter on the SRAM stack.
 */
uint32_t BitCount(uint32_t Variable)
{
	/* variable is on stack (in SRAM), bit-band accessible */
	uint32_t * var_alias = SRAM_BB(&Variable);
	uint32_t count = 0, BitRange = 32;

	while (BitRange--)
		count += *(var_alias++);
	return count;
}
```

### For peripheral addresses
In the case of peripheral addresses (which are predefined, unlike variable addresses) the alias address can be calculated in compile-time (using the macro), saving both program memory size and run time. The device peripheral headers in the CMSIS/Device folder contain bit-band alias remapped structures for the peripherals which are located in the peripheral bit-band region. A simple example is given here:

```C
/* CRC peripheral */
typedef struct {
    __IO uint32_t DR;
    __IO uint8_t IDR;
         uint8_t __RESERVED0;
         uint16_t __RESERVED1;
    union {
        struct {
            __IO uint32_t RESET : 1;
                 uint32_t __RESERVED0 : 2;
            __IO uint32_t POLYSIZE : 2;
            __IO uint32_t REV_IN : 2;
            __IO uint32_t REV_OUT : 1;
                 uint32_t __RESERVED1 : 24;
        } b;
        __IO uint32_t w;
    } CR;
         uint32_t __RESERVED2;
    __IO uint32_t INIT;
    __IO uint32_t POL;
} CRC_TypeDef;

typedef struct {
    __IO uint32_t DR[32];
    __IO uint32_t IDR[8];
         uint32_t __RESERVED0[8];
         uint32_t __RESERVED1[16];
    struct {
        __IO uint32_t RESET;
             uint32_t __RESERVED0[2];
        __IO uint32_t POLYSIZE[2];
        __IO uint32_t REV_IN[2];
        __IO uint32_t REV_OUT;
             uint32_t __RESERVED1[24];
    } CR;
         uint32_t __RESERVED2[32];
    __IO uint32_t INIT[32];
    __IO uint32_t POL[32];
} CRC_BitBand_TypeDef;

#define CRC_BB          ((CRC_BitBand_TypeDef *) PERIPH_BB(CRC_BASE))

#define CRC_RESET()     (CRC_BB->CR.RESET = 1)
```

Each register bit is interpreted as a 32 bit variable. Multiple bit fields and registers with no bit fields are defined as arrays, where the lowest index corresponds to the least significant bit. When writing the alias mapped bits, the least significant bit of the assignment is stored in the bit. Reading these bits can only result in 0 or 1.

## How XPD utilizes bit-banding

The CMSIS compliant device descriptor files have been modified for the XPD library to include peripheral register bit-fields in their access structures and a bit-band alias remapping of these structures as well. Additionally, [...]_BB macros are created which not only calculate the alias address, but also typecast it to the remapped structure (see example above). These bit-banding extensions only appear for peripheral types which have at least one instance in the peripheral bit-band region. Therefore the XPD drivers can determine the bit-band alias addressability of each peripheral type via precompile macros.

The scheme of XPD drivers switching between bit-banding and regular bit manipulation:
```C
#ifdef RCC_BB
#define RCC_REG_BIT(REG_NAME, BIT_NAME) (RCC_BB->REG_NAME.BIT_NAME)
#else
#define RCC_REG_BIT(REG_NAME, BIT_NAME) (RCC->REG_NAME.b.BIT_NAME)
#endif
```

The XPD drivers define *handles* to manage peripheral types which have multiple instances. If bit-banding addressing is possible, a bit-band alias address field is added to the handle structure, and the address is assigned to it as part of the `NEW_[...]_HANDLE(Address)` initializer macro:
```C
#ifdef DMA_Channel_BB
#define NEW_DMA_HANDLE(INSTANCE)                {.Inst = (INSTANCE), .Inst_BB = DMA_Channel_BB(INSTANCE)}
#define DMA_REG_BIT(HANDLE, REG_NAME, BIT_NAME) ((HANDLE)->Inst_BB->REG_NAME.BIT_NAME)
#else
#define NEW_DMA_HANDLE(INSTANCE)                {.Inst = (INSTANCE)}
#define DMA_REG_BIT(HANDLE, REG_NAME, BIT_NAME) ((HANDLE)->Inst->REG_NAME.b.BIT_NAME)
#endif

/* Example of handle definition */
DMA_HandleType dmauarT = NEW_DMA_HANDLE(DMA1_Channel2);
```
The driver implementation is therefore completely independent of the availability of bit-band addressing (excepting GPIO, EXTI modules), and these R/W bit accessing macros can also be used in the application code.