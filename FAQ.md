# FAQ

## Q1: Is this project a reproduction or replacement for SDMAC Rev 2, Rev 3, or Rev 4?

ReSDMAC is based primarily on the **SDMAC schematics labelled “Rev C”**, which represent the most complete surviving internal design documentation for the Super-DMA Controller.

### About SDMAC revisions

Official Commodore documentation does **not clearly define a distinct “Rev 3” SDMAC**. In practice, SDMAC revisions are discussed in terms of early silicon (e.g. Rev 2) and later production behaviour (Rev 4).

The **Rev C schematics**:

* Were **not widely circulated** and, until relatively recently, were **not publicly available**
* Contain several known schematic errors and omissions
* Appear to incorporate fixes beyond early SDMAC silicon
* Are generally regarded as being **functionally equivalent to, or representative of, SDMAC Rev 4 behaviour**

For these reasons, ReSDMAC should be considered **Rev 4-compatible**, rather than a literal reproduction of a formally documented intermediate ASIC revision.

### Revision compatibility summary

* SDMAC Rev 2 (XT/AT support, legacy terminal count): **Not implemented**
* SDMAC Rev C schematics: **Primary design reference**
* SDMAC Rev 4 behaviour: **Target compatibility**

ReSDMAC aims to reproduce the *intended final behaviour* of SDMAC as deployed in the Amiga 3000 family, rather than strictly mirroring any single undocumented intermediate revision.

---

### DSP register support (Rev 4 behaviour)

The **Rev C schematics do not document any DSP-related registers**. However, later SDMAC silicon clearly exposes DSP status information that some software and diagnostic tools expect to be readable.

To address this, ReSDMAC implements **basic DSP status register support** based on:

* observed behaviour on **A3000+ systems**
* **AA3000** hardware documentation
* expectations of **software and diagnostics** that query SDMAC/DSP status

This allows DSP presence and status to be detected correctly.
DSP status register functionality has been **confirmed working on the AA3000+**.

---

### Known schematic error: DMADIR polarity

One known error in the Rev C schematics concerns the **`DMADIR` flag polarity**, which is shown inverted relative to actual hardware behaviour.

This discrepancy is corroborated by **Greg Berlin**, the original SDMAC designer, in a recorded interview where he explicitly notes the inversion error in the documentation:

* Interview reference (timestamped):
  [https://youtu.be/vvTOFYykBTQ?si=T_GIcIYDPFHGtTF0&t=2813](https://youtu.be/vvTOFYykBTQ?si=T_GIcIYDPFHGtTF0&t=2813)

ReSDMAC corrects this error to match **real SDMAC silicon behaviour**, rather than the schematic representation.

The correction is documented in the following commit:

* DMADIR polarity fix:
  [https://github.com/mbtaylor1982/ReSDMAC/commit/b0c5e0a2bfa6b64f0dcd6e1191dd663e973540dc](https://github.com/mbtaylor1982/ReSDMAC/commit/b0c5e0a2bfa6b64f0dcd6e1191dd663e973540dc)

---

## Q2: What revision of Ramsey works with the ReSDMAC ?

ReSDMAC can work with either revision of Ramsey, For Ramsey Rev 7 there are no special instructions it is simply PnP. To function correctly with a Rev 4 Ramsey, it is recomended to set the transfer mask in HDToolBox to `0x7ffffffc` for each partition.

## Q3: What improvements will the ReSDMAC offer over the original SDMAC?

The ReSDMAC aims to improve compatibility with accelerators by providing more consistent signal timing though the use of a PLL for generating the phase shifted clk signals. Timing often appears to be an issue with the original SDMAC chips.

## Q4: Can you provide details about the SDMAC timing issues?

> [!NOTE]
> *The following is all speculation; however, it is based on my observations of the SDMAC internal circuitry.*

The SDMAC timing issues stem from the way the original Super-DMAC was implemented as a late-1980s custom gate array, and from the assumptions made about signal timing, clocking, and interaction with other system components such as the CPU, accelerators, and the Ramsey memory controller.

These issues do **not** usually indicate a faulty chip; rather, they are the result of design trade-offs that lead to **variation between individual SDMAC devices**.

---

### Asynchronous signal handling

SDMAC interfaces with several signals that are **not synchronous** to its internal clock, including:

* DMA request (`DREQ_`) from the WD33C93A SCSI controller
* CPU arbitration signals (`BREQ`, `BGACK`, `BGRANT_`)
* Various CPU and system request/status lines

In the original design, many of these signals are sampled using **single flip-flops**, rather than multi-stage synchronisers.

Sampling asynchronous signals with a single flip-flop introduces a risk of **metastability**, where the output may resolve late or unpredictably. While metastability does not usually cause outright failure, it can shift internal timing by fractions of a clock cycle, affecting when SDMAC responds to requests.

---

### Clock phasing and inverter-derived clocks

Rather than using a single clean clock, SDMAC internally derives multiple clock phases (e.g. `BBCLK`, `nCLK`) by passing the main clock through **chains of inverters**.

This technique:

* introduces small but intentional propagation delays
* spaces internal events apart to reduce the impact of metastability
* relies on **physical gate delays**, not explicit timing guarantees

Because these delays depend on silicon process variation, temperature, voltage, and exact layout, **different SDMAC chips exhibit slightly different internal timing behaviour**.

---

### Impact on CPU accelerator compatibility

CPU accelerator cards often operate close to the limits of the Amiga bus timing specification. They may:

* assert or sample arbitration and handshake signals earlier or later than expected
* reduce internal wait states
* assume tighter setup/hold margins than Commodore’s original designs

Small timing variations inside SDMAC—especially in arbitration response, DMA grant timing, or handshake recognition—can therefore lead to:

* intermittent lockups
* DMA not starting or completing correctly
* systems that work with some SDMAC chips but not others

This explains why certain accelerator combinations are reported to be “picky” about which SDMAC revision or even which individual chip is installed.

---

### Interaction with Ramsey

SDMAC and Ramsey together form the DMA engine that drives addresses onto the CPU address bus.

Their interaction depends on:

* precise sequencing of address presentation
* alignment assumptions in Ramsey’s Address Count Register (ACR)
* correct interpretation of DMA direction and transfer size

Timing variation in SDMAC can affect when address updates occur relative to Ramsey’s internal state, particularly on later Ramsey revisions that assume stricter longword alignment and tighter timing windows.

As a result:

* some SDMAC/Ramsey combinations are more tolerant than others
* certain system configurations require software workarounds (such as restricting DMA alignment)
* behaviour can vary subtly between machines even with identical board revisions

---

### Why this varies between chips

The key reasons SDMAC timing behaviour varies are:

* reliance on **single-flip-flop sampling of asynchronous signals**
* use of **inverter-derived clock phasing**
* lack of explicit metastability resolution
* sensitivity to **process, voltage, and temperature variation**

These were reasonable design choices at the time, but they inevitably lead to **non-uniform behaviour across production silicon**.

---

### In summary

* SDMAC timing issues arise from how asynchronous signals and clock phasing were handled in the original gate-array design
* Small internal timing differences exist between individual SDMAC chips
* These differences affect compatibility with CPU accelerators and certain Ramsey revisions
* The behaviour observed in the field is a consequence of design trade-offs, not defective hardware

---

## Q5: Why should I set the transfer mask to `0x7ffffffc` when using a Rev 4 Ramsey?

To answer this first you need to understand that the DMA controller is technically split across the two chips (SDMAC & Ramsey). The spit across the IC's is necessitated by the fact that the DMA controller operates with a 32 bit data and address bus. There are simply not enough pins on the PLCC 84 package to accommodate 64 pins required for buses and the pins for the other control signals.

As Ramsey already had the 32 address pins it was logical to make these bidirectional on Ramsey so they can be used to drive the address bus when the SDMAC is the bus master and performing DMA transfers

 Ramsey contains an `ACR (Address Count Register)` which is loaded with the start address of the DMA transfer. When the `_DMAEN` signal from SDMAC is asserted Ramsey drives the address from the `ACR` on to the address bus. After each DMA transfer cycle completes, Ramsey will automatically increment the `ACR` by the correct amount, it achieves this by monitoring the cycle termination signals.

Now comes the important part :P

- **Rev 4 Ramsey:** The `ACR` can only be preset to an even longword boundary (bits 1 and 0 are always written as 0,0)
- **Rev 7 Ramsey:** The `ACR` can only be preset to an even word boundary (bit 0 is always written as 0).

The consequences of this are that a Rev 4 ramsey can only address memory locations ending in 0x0, 0x4, 0x8 or 0xC.

But a Rev 7 Ramsey and address memory locations ending in  0x0, 0x2, 0x4, 0x6, 0x8, 0xA, 0xC and 0xE

Why does this matter? Well, as far as we can tell the `scsi.device` will detect if you are using a Rev 2 or 4 SDMAC, if a Rev 4 SDMAC is detected the `scsi.device` will assume you have a Rev 7 Ramsey installed.

In this scenario the operating system may try to perform DMA transfers to the additional address alignments that the Rev 7 Ramsey is capable of however the system may well be fitted with a Rev 4 Ramsey as there is no check to see which revision of Ramsey is present.

what does this mean for compatibility

| Compatibility | Ramsey 4 | Ramsey 7 |
| --- | --- | --- |
| **SDMAC 2** | :white_check_mark: | :white_check_mark: |
| **SDMAC 4** | :x: except when setting the transfer mask | :white_check_mark: |
| **ReSDMAC** | :x: except when setting the transfer mask | :white_check_mark: |

### tl-dr

So why do I need to set the transfer mask?

Setting the mask tells the `scsi.device` to restrict DMA transfers to longword aligned transfers that both revisions of Ramsey can support.

## Q6: What skill level is required to build this?

- **Using JLCPCB assembly**: Beginner-friendly. You only need to solder the PLCC plug (through-hole).
- **Full manual assembly**: Advanced. Requires BGA soldering experience for the FPGA.
- **Programming**: Beginner-friendly. Just requires installing Quartus Programmer and following the guide.

## Q7: Where can I get help or ask questions?

- **Discord**: Join the community Discord server (link in the main repository README)
- **GitHub Issues**: For bug reports or technical issues
- **GitHub Discussions**: For general questions and community support
- See also the [Troubleshooting](https://github.com/mbtaylor1982/ReSDMAC/wiki/Troubleshooting) page for common issues
