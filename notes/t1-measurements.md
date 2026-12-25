# T1 measurements

[Predictions at d32fce0](https://github.com/Hoyenting/ca2026-mycpu/commit/d32fce0ba5630430be44b79f287c0b715027e853)

## Q1 — UART console

| Console | Cycles | Retired instructions | Difference |
| --- | ---: | ---: | ---: |
| SimCtrl | 33624 | 33624 | 0 |
| UART divider 4 | 36639 | 36639 | 0 |
| UART divider 2 | 36408 | 36408 | 0 |

The first prediction matched the run. The UART run retired 3015 extra instructions. The log contains 265 status reads, including 33 with TX_READY clear, and 232 writes to TXDATA. The polling loop in `uart_putc` executes instructions while it waits. The log contains no idle cycles.

The [second prediction](https://github.com/Hoyenting/ca2026-mycpu/blob/9338fb308ed240c99ab17c75954b03c921cf5268/notes/t1-q1-second.md) matched both measured counts. At divider 2 all 232 status reads found TX_READY set. Both runs wrote the same 232 values to TXDATA in the same order and had zero idle cycles. Each retry at divider 4 retired seven instructions from PC 0x8000133c through 0x80001354. Removing 33 retries accounts for the entire reduction of 231 instructions and cycles.

Without polling, the driver would retire fewer instructions. If a write reached a full FIFO, the store would wait for space and cycles could exceed instret. The net cycle count depends on how often this happens. Exercise 1.6 controls completion, Exercise 1.7 routes the device response, and Exercise 1.1 holds the PC until commit. These allow the pending store to finish before execution advances.

## Q2 — 64 KiB RAM

The predicted halt was correct. The address was eight bytes lower than predicted. At PC 0x80000190, main subtracts 32 from the initial stack pointer 0x80400000. The next instruction, `sw s1,20(sp)`, targets 0x803fffe0 + 20 = 0x803ffff4. This address lies outside 0x80000000–0x8000ffff. The halted record has no completed memory write. The address follows from the previous register value and the store offset.

~~~text
pc=80000190 inst=fe010113 next=80000194 rd=2 val=803fffe0 mem=- csr=- trap=- halt=0 mip=-
pc=80000194 inst=00912a23 next=80000194 rd=0 val=00000000 mem=- csr=- trap=- halt=5 mip=-
idle 1
end cycles=820 instret=819 halt=5
sim: halted: cause=5 (bad-address) pc=0x80000194 cycles=820 instret=819
~~~

DataBus reports an unmapped request as an error. MemoryAccess reports a fault and CPU selects BadAddress. The harness exits with 64 + 5 = 69. The outer make process returns 2.

A separate linker script sets RAM to 64 KiB and reserves 16 KiB for the stack. Keeping the original 64 KiB reservation would leave no room below the stack for the program. The hardware remains unchanged. The rebuilt program exited with code 0.

~~~text
sorted=1 checksum=0xbbb77bac
cycles=31237 instret=31237
~~~

## Q3 — Dhrystone

| Loops | perf cycles | perf instret | Reported cycles/loop |
| ---: | ---: | ---: | ---: |
| 900 | 440183 | 440182 | 489 |
| 1200 | 586883 | 586882 | 489 |

The measured slope is (586883 − 440183) / 300 = 489 cycles per loop. The fixed cost is 440183 − 900 × 489 = 83 cycles. Integer division drops the fractional contribution of 83 / N in both builds.

The 900-loop log below shows the low-word reads of CYCLE and INSTRET at each boundary. The prefix counts retire records from 1, excluding markers.

~~~text
11052 pc=80000044 inst=00052503 next=80000048 rd=10 val=00002b2b mem=r:10001008:4:00002b2b csr=- trap=- halt=0 mip=-
11092 pc=80000044 inst=00052503 next=80000048 rd=10 val=00002b53 mem=r:10001010:4:00002b53 csr=- trap=- halt=0 mip=-
451235 pc=80000044 inst=00052503 next=80000048 rd=10 val=0006e2a2 mem=r:10001008:4:0006e2a2 csr=- trap=- halt=0 mip=-
451274 pc=80000044 inst=00052503 next=80000048 rd=10 val=0006e2c9 mem=r:10001010:4:0006e2c9 csr=- trap=- halt=0 mip=-
~~~

The distances are 40 and 39 retired instructions (39 and 38 strictly between reads). The INSTRET interval starts 40 instructions later and ends 39 later, so it is one instruction shorter. Both runs agree with the prediction.

## Reproduction from the repository root

~~~sh
mkdir -p work/t1-20261224/d32fce0 work/t1-20261224/9338fb3
make -C software quicksort
make -C software strings CONSOLE_UART=1 BUILD=../build/uart
make -C 1-single-cycle sim UART_DIVIDER=4 ELF=../build/uart/sw/mycpu/rv32i/strings.elf SIM_ARGS=+retire-log=../work/t1-20261224/d32fce0/q1.retire
make -C 1-single-cycle sim RAM_BYTES=65536 ELF=../build/sw/mycpu/rv32i/quicksort.elf SIM_ARGS=+retire-log=../work/t1-20261224/d32fce0/q2.retire
make -C software dhrystone LOOPS=900 BUILD=../build/loops900
make -C 1-single-cycle sim ELF=../build/loops900/sw/mycpu/rv32i/dhrystone.elf SIM_ARGS=+retire-log=../work/t1-20261224/d32fce0/q3-900.retire
make -C software dhrystone LOOPS=1200 BUILD=../build/loops1200
make -C 1-single-cycle sim ELF=../build/loops1200/sw/mycpu/rv32i/dhrystone.elf SIM_ARGS=+retire-log=../work/t1-20261224/d32fce0/q3-1200.retire
sed -e 's/LENGTH = 4M/LENGTH = 64K/' -e 's/__stack_top - 64K/__stack_top - 16K/' -e 's/4 MiB/64 KiB/' -e 's/64 KiB reserved/16 KiB reserved/' -e 's/64 KiB of stack/16 KiB of stack/' software/runtime/link.ld > work/t1-20261224/d32fce0/link64.ld
make -C software quicksort BUILD=../build/q2small 'LDFLAGS=-march=rv32i -mabi=ilp32 -nostdlib -static -T ../work/t1-20261224/d32fce0/link64.ld -Wl,--no-warn-rwx-segments'
make -C 1-single-cycle sim RAM_BYTES=65536 ELF=../build/q2small/sw/mycpu/rv32i/quicksort.elf SIM_ARGS=+retire-log=../work/t1-20261224/d32fce0/q2-fixed.retire
make -C 1-single-cycle sim UART_DIVIDER=2 ELF=../build/uart/sw/mycpu/rv32i/strings.elf SIM_ARGS=+retire-log=../work/t1-20261224/9338fb3/q1-second.retire
~~~
