# 03 - UART transmit on registers

USART2 configured directly on registers: 115200 baud, 8N1, prints `Hello` to a PC over the ST-LINK virtual COM port every second.

## Setup

1. Enable clocks: GPIOA (`AHBENR`), USART2 (`APB1ENR`).
2. PA2/PA3 to alternate function (`MODER` = `10`), AF7 in `AFR[0]`.
3. `USART2->BRR = 69`, then `CR1 |= TE | RE | UE`.
4. `uart_putc()` waits for `TXE`, then writes `TDR`.

## Baud rate

`BRR = 8 MHz / 115200 = 69.44 -> 69`, actual baud 115942, error 0.64 %.

## Notes

- `TXE`: `TDR` is empty, the next byte can be written.
- `BRR` must be written while `UE = 0`.
- Pitfall: `while (USART_ISR_TXE == 0)` never waits; use `(USART2->ISR & USART_ISR_TXE) == 0`.