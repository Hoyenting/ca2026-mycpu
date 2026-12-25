# T1 Q1 — Second UART Divider Prediction

## Configuration

- UART_DIVIDER = 2
- Program = strings
- CONSOLE_UART = 1

## Prediction

I predict 36,408 cycles and 36,408 retired instructions,
with zero hardware stall cycles.

## Reasoning

The first experiment with UART_DIVIDER = 4 required
36,639 instructions. The retire log showed 265 status
reads and 232 UART writes.

There were 33 unsuccessful polling iterations.
The disassembly showed that each iteration executed
seven instructions, including RX_OVERRUN handling.

Reducing the divider from 4 to 2 reduces the transmission
time per character from 40 to 20 cycles.

I assume that the faster UART eliminates all additional
polling iterations.

36639 - 33 * 7 = 36408

The driver still checks TX_READY before writing to TXDATA,
so I expect no hardware stalls and a CPI of 1.
