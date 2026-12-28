# 04 - UART receive interrupt and ring buffer

When a byte arrives, `RXNE` is set and (with `RXNEIE` enabled) `USART2_IRQHandler` runs, reads `RDR` and stores the byte in a 64-byte ring buffer (`head` written only by the ISR, `tail` only by the main loop, so no locking). The main loop pops bytes and echoes them back, so it can be busy for a few milliseconds without losing data.