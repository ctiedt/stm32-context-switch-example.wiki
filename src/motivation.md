# Project Motivation

This project was started by Clemens Tiedt and Lukas Wenzel and continued by Philipp Keese for the Winter Term 203/24 incarnation of the OSIS Research Seminar by Prof. Polze.
It was meant to serve as a fun project to implement operating system principles such as hardware abstraction and mulitasking.

## Why even build a kernel?

Why not? It is a fun project to try and implement a subset of common OS concepts.
We don't want to write the next Linux, but we can still learn from actually building a kernel and developing some of its features.
The main goal of this project is to provide a small, easily understood implementation of core OS concepts such as context switching, system calls, operating modes and hardware abstraction.

## Ok, but why build a kernel for a **microcontroller**?

The STM32 platform is small in scope in comparison to instruction sets like x86 or AArch64. There are no 16 bit modes to switch out of, no bootloader required to run and no memory mapping. While this makes some features, such as virtual memory harder, if not impossible to implement, it also allows us to focus on the parts we actually want to implement, instead of having to wade through boilerplate code.
We are interested in context switches, kernel- vs. user-mode, system calls and abstraction of hardware resources.

The board we chose includes some basic I/O like an LED and a serial port, but most crucially, it also includes a debugger. The built-in ST-Link allows us to upload code and step through its execution without any other hardware and the abundance of GPIO pins pose interesting opportunities for future expansion, without having to talk to a peripheral bus like PCIe (though there is a bus inside the STM32 chip).

**In short:** because blinking LEDs is more fun than just printing text and easier than talking to a GPU.

## Project Scope

As mentioned before, we want to implement a small but crucial set of OS concepts, namely:

1. Preemptive Multitasking with Context Switching  
We want to ba able to write our code in a way, that it does not need to know anything about other tasks running at the same time[^parallelism]. This means we can spend as much time as we want computing or wasting CPU cycles without blocking other tasks from running, provided we do not hold an exclusive lock to a resource other tasks are also waiting on.
2. Abstraction of hardware access  
As a user, we do not care *how* the little LED on our board gets toggled on and off or *how* our data is sent out over the serial port. All we care about is *that* it works. As such, the OS needs to implement higher-level interfaces that abstract away the underlying hardware and integrate nicely with user code.
3. Talking to the kernel  
User code needs to be able to trigger kernel-functionality without requiring kernel-level rights itself. This is realized through system calls.


Another set of nice-to-have, but not required features is:

4. Kernel memory protection  
To properly abstract away underlying hardware, the kernel needs to have absolute control over who gets to access what. The chosen microcontroller features a memory protection unit which can be used to protect the kernel and peripheral memory from accesses from user-code.

[^parallelism]: "at the same time" here refers to an execution model, where tasks are executed in an interleaved fashion for small slices at a time. Actual parallel execution would require a multi-core system and is an entirely different beast. We will focus on single-core execution for now.
