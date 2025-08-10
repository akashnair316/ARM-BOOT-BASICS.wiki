**# Understanding steps**

**## Open Reference Manual of SoC.**

- In my case it is **STM32F405/415, STM32F407/417, STM32F427/437 and STM32F429/439 advanced Arm®-based 32-bit MCUs & STM32F100xx
advanced Arm®-based 32-bit MCUs.**
- Find the section related to MEMORY MAP.

<img width="1040" height="462" alt="image" src="https://github.com/user-attachments/assets/591dc775-5ebc-48e0-a503-151e104810fb" />

- Here, from **0x0000_0000 to 0x000F_FFFF(1MB)** which is flash memory. 
- Inside that from address, **0x2000_0000 to 0x2001_BFFF** which is **112 KB** is mapped with STATIC RAM area.
- This means, I can place my code in 0x0000_0000 and HW is mapped such a way that it will copy things from 0x00... to 0x2000_0000.

- We are using board : stm32vldiscovery which is **STM32F100** Value line microcontrollers.
<img width="383" height="168" alt="image" src="https://github.com/user-attachments/assets/cdf817eb-e4c7-4f2c-b0d5-01de3ce1b85e" />

- STM32F100RBT6B microcontroller, 128 KB Flash memory, 8 KB RAM in 64-pin LQFP.
<img width="577" height="122" alt="image" src="https://github.com/user-attachments/assets/6470fae5-ea52-499c-a9ac-7cdae3d2c09b" />


## Mapping assembly and linker file together.

```bash
    .section .**vectors**
vector_table:
    .word 0xabcd
    .word reset_handler
    .zero 400
```
- A **section** named **vectors** is defined. (matches the linker script so it ends up at the start of FLASH).
```bash
SECTIONS
{
    .text : {
        ***(.vectors*)**
        *(.text)
    } > FLASH
}
```
- Now in assembly : 
```bash
vector_table: → This is a label (address reference point).
```
```bash
.word 0xabcd
```
- In ARM Cortex-M, **first word** in vector table is supposed to be **initial stack pointer value**. I am putting 0xABCD here → totally fine for QEMU testing, but in real MCU, this would be an **SRAM address (like 0x20002000)**.
<img width="769" height="127" alt="image" src="https://github.com/user-attachments/assets/c5c44458-b847-444c-921e-e72d8fc3e06c" />


```bash
.word reset_handler
```
- This is the address of the **Reset Handler function** (**entry point after reset**). 
- In real MCU, this is what the CPU reads from the second word in the vector table and jumps to. This is the **PROGRAM COUNTER.**

<img width="769" height="127" alt="image" src="https://github.com/user-attachments/assets/10b953e9-a658-47f2-84db-dd21e9dd2940" />


### Imagine the **linker script is the “city map”** and your **assembly code is “building addresses”.**
```bash
The MEMORY block says:
"This city has a neighborhood called FLASH at 0x0 with 128K houses."
The SECTIONS block says:
"Put all .vectors houses first in FLASH, then .text houses right after."
The .section .vectors part says:
"Here’s the list of important buildings (vector table) so the CPU knows where to start after reset."
The .section .text part says:
"Here’s the main building where execution actually happens."
```
```bash
Address     Content                  Meaning
---------------------------------------------------------
0x00000000  0x0000ABCD               Initial Stack Pointer (fake here)
0x00000004  <address of reset_handler>  Reset vector (entry point)
0x00000008  0x00000000               Unused/empty (start of .zero 400)
0x0000000C  0x00000000               Unused/empty
...         ...                      ...
0x00000198  0x00000000               Last zero in .zero 400
---------------------------------------------------------
(End of .vectors section — now comes .text)
---------------------------------------------------------
0x000001A0  mov r1, #1                reset_handler code start
0x000001A2  mov r2, #2
0x000001A4  add r3, r1, r2
0x000001A6  b .                       Infinite loop
---------------------------------------------------------
```




