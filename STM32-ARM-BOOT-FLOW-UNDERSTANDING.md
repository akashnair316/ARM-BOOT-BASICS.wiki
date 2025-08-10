**# Understanding steps**

**## Open Reference Manual of SoC.**

- In my case it is **STM32F405/415, STM32F407/417, STM32F427/437 and STM32F429/439 advanced Arm®-based 32-bit MCUs.**
- Find the section related to MEMORY MAP.

<img width="1040" height="462" alt="image" src="https://github.com/user-attachments/assets/591dc775-5ebc-48e0-a503-151e104810fb" />

- Here, from **0x0000_0000 to 0x000F_FFFF(1MB)** which is flash memory. 
- Inside that from address, **0x2000_0000 to 0x2001_BFFF** which is **112 KB** is mapped with STATIC RAM area.
- This means, I can place my code in 0x0000_0000 and HW is mapped such a way that it will copy things from 0x00... to 0x2000_0000.

