# 02 - SysTick and EXTI interrupt

Non-blocking timing with SysTick and a button handled by an EXTI interrupt, configured directly on registers.

## What it does

- SysTick fires every 1 ms and increments `ms_ticks`; `millis()` returns it.
- LD2 (PA5) blinks without any delay loop: the main loop checks `millis()`.
- B1 (PC13) triggers EXTI line 13 (falling edge). The ISR only stores a timestamp and a flag; the main loop debounces (30 ms) and acts on it.

## Interrupt chain

`PC13 -> EXTI line 13 -> NVIC -> EXTI15_10_IRQHandler`

1. Enable clocks: `GPIOC` (`AHBENR`) and `SYSCFG` (`APB2ENR`)
2. Select port C for line 13: `SYSCFG->EXTICR[3]`, field `EXTI13` = `0010`
3. Unmask the line: `EXTI->IMR`, bit 13
4. Falling edge: `EXTI->FTSR`, bit 13
5. Enable in NVIC: `NVIC_EnableIRQ(EXTI15_10_IRQn)`
6. In the ISR, clear the flag by writing 1 to `EXTI->PR` (`=`, not `|=`)