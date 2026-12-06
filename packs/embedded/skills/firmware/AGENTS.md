# Firmware skills

Writing STM32 and general embedded C safely.

| Skill | Use it for |
|---|---|
| [`stm32-hal-registers`](stm32-hal-registers/SKILL.md) | Choosing HAL, LL or direct registers, CubeMX `USER CODE` regions, clocks, GPIO, UART, SPI, I2C, timers, ADC and DMA setup. |
| [`embedded-c-safety`](embedded-c-safety/SKILL.md) | `volatile`, ISR rules, shared data, critical sections, no dynamic allocation, stack use, watchdog, fault handling. |

To add a skill here: create `<name>/SKILL.md` with `name` and `description` frontmatter and add a row above. The installer finds it on its own.
