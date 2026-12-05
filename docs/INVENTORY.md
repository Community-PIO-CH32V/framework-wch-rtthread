# RT-Thread: inventory

Each series is WCH's port from the chip's EVT package (`github.com/openwch/<chip>`) plus the
patches below. See `docs/MAINTAINING.md` for how this is kept up to date.

| Series | WCH release | Package | Upstream commit | Mirrors | Files | Patches |
|---|---|---|---|---|---|---|
| ch32l10x | **V1.2** | CH32L103EVT.ZIP | openwch/ch32l103 `264ec45` | `RT-Thread/rt-thread/rtthread`<br>`RT-Thread/rt-thread/drivers` | 64 | 0 |
| ch32v10x | **V2.1** | CH32V103EVT.ZIP | openwch/ch32v103 `0071c38` | `RT-Thread/rtthread`<br>`RT-Thread/drivers` | 64 | 0 |
| ch32v20x | **V2.5** | CH32V20xEVT.ZIP | openwch/ch32v20x `b375bbb` | `RT-Thread/rt-thread/rtthread`<br>`RT-Thread/rt-thread/drivers` | 64 | 0 |
| ch32v30x | **V3.2** | CH32V307EVT.ZIP | openwch/ch32v307 `8b3699d` | `RT-Thread/rt-thread/rtthread`<br>`RT-Thread/rt-thread/drivers` | 64 | 0 |
| ch32v4x7 | **V1.2** | CH32V407EVT.ZIP | openwch/ch32v407_ch32v467 `8d259fe` | `CPU/OS/rt-thread/rt-thread/rtthread`<br>`CPU/OS/rt-thread/rt-thread/drivers` | 64 | 1 |
| ch32x035 | **V1.5** | CH32X035EVT.ZIP | openwch/ch32x035 `0f6d66e` | `RT-Thread/rt-thread/rtthread`<br>`RT-Thread/rt-thread/drivers` | 64 | 0 |
| ch32x3x5 | **V1.1** | CH32X315EVT.ZIP | openwch/ch32x315 `1b288e0` | `CPU/OS/RT-Thread/rtthread`<br>`CPU/OS/RT-Thread/drivers` | 75 | 3 |
| ch585 | **V1.6** | CH585EVT.ZIP | openwch/ch585 `3ce6015` | `RT-Thread/rt-thread`<br>`RT-Thread/Startup/Startup_CH585_RTThread.S` | 55 | 0 |
| ch58x | **V1.6** | CH583EVT.ZIP | openwch/ch583 `182b128` | `RT-Thread/rt-thread`<br>`RT-Thread/Startup/startup_CH583.S` | 55 | 0 |
| ch59x | **V1.6** | CH592EVT.ZIP | openwch/ch592 `83967eb` | `RT-Thread/rt-thread`<br>`RT-Thread/Startup/startup_CH592.S` | 55 | 0 |

## Our changes

* **ch32v4x7** `0001-Set-hw_pop_off-before-a-thread-switch-hardware-stack.patch`: Set hw_pop_off before a thread switch (hardware stack).
* **ch32x3x5** `0001-Set-hw_pop_off-before-a-thread-switch-hardware-stack.patch`: Set hw_pop_off before a thread switch (hardware stack).
* **ch32x3x5** `0002-Run-SysTick-from-HCLK-not-the-core-clock.patch`: Run SysTick from HCLK, not the core clock.
* **ch32x3x5** `0003-Fix-round-robin-time-slicing.patch`: Fix round-robin time slicing.
