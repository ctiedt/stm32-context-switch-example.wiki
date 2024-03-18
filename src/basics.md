# Hardware Basics and embedded Rust introduction

This project targets the [STM32 Nucleo-64 development board with STM32F446RE MCU](https://www.st.com/en/evaluation-tools/nucleo-f446re.html) by ST. 
![An image of the development board](https://www.st.com/bin/ecommerce/api/image.PF262063.en.feature-description-include-personalized-no-cpn-large.jpg)

It is equipped with an [STM32F446RE](https://www.st.com/en/microcontrollers-microprocessors/stm32f446re.html) microcontroller with 512 KiB of [flash memory](https://en.wikipedia.org/wiki/Flash_memory), an 180 MHz [ARM Cortex-M4](https://developer.arm.com/Processors/Cortex-M4) CPU and 128 KiB of RAM.
Additionally, it features a built-in LED on pin PA5, a button on pin PC13 and a reset button.

Also included are an ST-LINK and a serial port for easy programming and interfacing with a terminal.
This part also provides an 8 MHz clock signal to the main chip.

## CPU and Instruction Set

The Cortex-M4 supports the [ARMv7-M Thumb instruction set](https://developer.arm.com/documentation/ddi0439/b/Programmers-Model/Instruction-set-summary/Cortex-M4-instructions?lang=en) and two different [modes of operation](https://developer.arm.com/documentation/ddi0439/b/Programmers-Model/Modes-of-operation-and-execution/Operating-modes?lang=en): **Handler** and **Thread** mode. In handler mode, code is privileged and may alter certain protected registers, This mode will be used to implement "kernel-mode" and is also automatically selected 

## Hardware Configuration

Performance and energy consumption are out of scope for now so the bare minimum is done to initialize the hardware to run at 8 MHz and set up PA5 as output and USART2 with 9600 Baud, 8 bits, 1 stop bit and no parity.
Communication with the underlying peripheral hardware is realized through the [stm32f4xx_hal crate](https://docs.rs/stm32f4xx-hal/latest/stm32f4xx_hal/), which itself is an implementation of the [embedded_hal crate](https://docs.rs/embedded-hal/1.0.0/embedded_hal/index.html) and provides wrappers around the raw peripherals. Writing directly to configuration registers is avoided where possible for readability.

For accessing CPU-internal registers, the [cortex_m crate](https://docs.rs/cortex-m/latest/cortex_m/) is used. It provides some assembly intrinsics and easy to use accessors for setting up exception handler priorities and privilege levels.

## Helpful Links

- [Cortex-M4 instruction set summary](https://developer.arm.com/documentation/ddi0439/b/CHDDIGAC)
- 