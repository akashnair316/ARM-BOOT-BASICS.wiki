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

- Mapping assembly and linker file together.

```bash
    .section .vectors
vector_table:
    .word 0xabcd
    .word reset_handler
    .zero 400
```
- A **section** named **vectors** is defined.





