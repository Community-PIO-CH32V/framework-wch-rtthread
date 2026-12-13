# RT-Thread: inventory

Each series is WCH's port from the chip's EVT package (`github.com/openwch/<chip>`) plus the
patches below. See `docs/MAINTAINING.md` for how this is kept up to date.

| Series | WCH release | Package | Upstream commit | Mirrors | Files | Patches |
|---|---|---|---|---|---|---|
| ch32l10x | **V2.1** | CH32L103EVT.ZIP | openwch/ch32l103 `bcef80d` | `RT-Thread/rt-thread/rtthread`<br>`RT-Thread/rt-thread/drivers` | 75 | 2 |
| ch32v10x | **V2.8** | CH32V103EVT.ZIP | openwch/ch32v103 `2c29cbd` | `RT-Thread/RT_Thread_Core/rtthread`<br>`RT-Thread/RT_Thread_Core/drivers` | 64 | 2 |
| ch32v20x | **V2.5** | CH32V20xEVT.ZIP | openwch/ch32v20x `b375bbb` | `RT-Thread/rt-thread/rtthread`<br>`RT-Thread/rt-thread/drivers` | 64 | 2 |
| ch32v30x | **V3.2** | CH32V307EVT.ZIP | openwch/ch32v307 `8b3699d` | `RT-Thread/rt-thread/rtthread`<br>`RT-Thread/rt-thread/drivers` | 64 | 2 |
| ch32v4x7 | **V1.5** | CH32V407EVT.ZIP | openwch/ch32v407_ch32v467 `136144c` | `CPU/OS/rt-thread/rt-thread/rtthread`<br>`CPU/OS/rt-thread/rt-thread/drivers` | 75 | 3 |
| ch32x035 | **V2.2** | CH32X035EVT.ZIP | openwch/ch32x035 `63c94c3` | `RT-Thread/rt-thread/rtthread`<br>`RT-Thread/rt-thread/drivers` | 64 | 2 |
| ch32x3x5 | **V1.2** | CH32X315EVT.ZIP | openwch/ch32x315 `9870dc5` | `CPU/OS/RT-Thread/rtthread`<br>`CPU/OS/RT-Thread/drivers` | 75 | 5 |
| ch585 | **V1.9** | CH585EVT.ZIP | openwch/ch585 `bd4cc37` | `RT-Thread/rt-thread`<br>`RT-Thread/Startup/Startup_CH585_RTThread.S` | 47 | 0 |
| ch58x | **V2.4** | CH583EVT.ZIP | openwch/ch583 `bd508ad` | `RT-Thread/rt-thread`<br>`RT-Thread/Startup/startup_CH583.S` | 55 | 0 |
| ch59x | **V1.9** | CH592EVT.ZIP | openwch/ch592 `d839fa1` | `RT-Thread/rt-thread`<br>`RT-Thread/Startup/Startup_CH592_RTThread.S` | 47 | 0 |
| ch643 | **V2.2** | CH643EVT.ZIP | openwch/ch643 `6460fed` | `RT-Thread/rt-thread/rtthread`<br>`RT-Thread/rt-thread/drivers` | 64 | 2 |
| ch32h417 | **V1.8** | CH32H417EVT.ZIP | openwch/ch32h417 `44155a4` | `CPU/OS/RT_Thread/RT_Thread/V3F/rtthread`<br>`CPU/OS/RT_Thread/RT_Thread/V3F/drivers`<br>`CPU/OS/RT_Thread/RT_Thread/V5F/rtthread`<br>`CPU/OS/RT_Thread/RT_Thread/V5F/drivers` | 128 | 2 |

## Updates

| Series | From | To | Notes |
|---|---|---|---|
| ch32l10x | V1.2 | V2.1 | RT-Thread 3.1.3 → 5.0.0 |
| ch32v10x | V2.1 | V2.8 | WCH moved the example to RT_Thread_Core |
| ch32v4x7 | V1.2 | V1.5 | RT-Thread 3.1.3 → 5.0.0 |
| ch32x035 | V1.5 | V2.2 |  |
| ch32x3x5 | V1.1 | V1.2 |  |
| ch585 | V1.6 | V1.9 | RT-Thread 3.1.5 → 4.1.1 |
| ch58x | V1.6 | V2.4 |  |
| ch59x | V1.6 | V1.9 | RT-Thread 3.1.5 → 4.1.1 |
| ch643 | – | V2.2 | new |
| ch32h417 | – | V1.8 | new: one port per core, `_v3f` and `_v5f` |

## Our changes

* **ch32l10x** `0001-Run-interrupt-handlers-on-the-interrupt-stack-withou.patch`: Run interrupt handlers on the interrupt stack without inline switches.
* **ch32v10x** `0001-Run-interrupt-handlers-on-the-interrupt-stack-withou.patch`: Run interrupt handlers on the interrupt stack without inline switches.
* **ch32v20x** `0001-Run-interrupt-handlers-on-the-interrupt-stack-withou.patch`: Run interrupt handlers on the interrupt stack without inline switches.
* **ch32v30x** `0001-Run-interrupt-handlers-on-the-interrupt-stack-withou.patch`: Run interrupt handlers on the interrupt stack without inline switches.
* **ch32v4x7** `0001-Set-hw_pop_off-before-a-thread-switch-hardware-stack.patch`: Set hw_pop_off before a thread switch (hardware stack).
* **ch32v4x7** `0002-Run-interrupt-handlers-on-the-interrupt-stack-withou.patch`: Run interrupt handlers on the interrupt stack without inline switches.
* **ch32x035** `0001-Run-interrupt-handlers-on-the-interrupt-stack-withou.patch`: Run interrupt handlers on the interrupt stack without inline switches.
* **ch32x3x5** `0001-Set-hw_pop_off-before-a-thread-switch-hardware-stack.patch`: Set hw_pop_off before a thread switch (hardware stack).
* **ch32x3x5** `0002-Run-SysTick-from-HCLK-not-the-core-clock.patch`: Run SysTick from HCLK, not the core clock.
* **ch32x3x5** `0003-Fix-round-robin-time-slicing.patch`: Fix round-robin time slicing.
* **ch32x3x5** `0004-Run-interrupt-handlers-on-the-interrupt-stack-withou.patch`: Run interrupt handlers on the interrupt stack without inline switches.
* **ch643** `0001-Run-interrupt-handlers-on-the-interrupt-stack-withou.patch`: Run interrupt handlers on the interrupt stack without inline switches.
* **ch32h417** `0001-Run-interrupt-handlers-on-the-interrupt-stack-withou.patch`: Run interrupt handlers on the interrupt stack without inline switches.
* **ch32h417** `0002-Save-the-FPU-registers-when-the-compiler-targets-the.patch`: Save the FPU registers when the compiler targets the FPU (ARCH_RISCV_FPU from __riscv_flen).
* **ch32l10x** `0002-Save-the-FPU-registers-when-the-compiler-targets-the.patch`: Save the FPU registers when the compiler targets the FPU (ARCH_RISCV_FPU from __riscv_flen).
* **ch32v10x** `0002-Save-the-FPU-registers-when-the-compiler-targets-the.patch`: Save the FPU registers when the compiler targets the FPU (ARCH_RISCV_FPU from __riscv_flen).
* **ch32v20x** `0002-Save-the-FPU-registers-when-the-compiler-targets-the.patch`: Save the FPU registers when the compiler targets the FPU (ARCH_RISCV_FPU from __riscv_flen).
* **ch32v30x** `0002-Save-the-FPU-registers-when-the-compiler-targets-the.patch`: Save the FPU registers when the compiler targets the FPU (ARCH_RISCV_FPU from __riscv_flen).
* **ch32v4x7** `0003-Save-the-FPU-registers-when-the-compiler-targets-the.patch`: Save the FPU registers when the compiler targets the FPU (ARCH_RISCV_FPU from __riscv_flen).
* **ch32x035** `0002-Save-the-FPU-registers-when-the-compiler-targets-the.patch`: Save the FPU registers when the compiler targets the FPU (ARCH_RISCV_FPU from __riscv_flen).
* **ch32x3x5** `0005-Save-the-FPU-registers-when-the-compiler-targets-the.patch`: Save the FPU registers when the compiler targets the FPU (ARCH_RISCV_FPU from __riscv_flen).
* **ch643** `0002-Save-the-FPU-registers-when-the-compiler-targets-the.patch`: Save the FPU registers when the compiler targets the FPU (ARCH_RISCV_FPU from __riscv_flen).
