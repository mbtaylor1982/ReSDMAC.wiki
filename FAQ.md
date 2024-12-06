# FAQ

**Q1: Is this project a reproduction/replacement for SDMAC-02, SDMAC-04, or both?**

**A1:** The ReSDMAC is based on what I believe are the schematics for the SDMAC-03 with my interpretation of the fixes implemented in SDMAC-04, therefore it will not implement the features of the SDMAC-02, this includes the XT/AT interface, the `WTC` register and terminal count features, also `data acknowledge width register`.

**Q2: What revision of Ramsey works with the ReSDMAC ?**

**A2:** ReSDMAC can work with either revision of Ramsey, For Ramsey Rev 7 there are no special instructions it is simply PnP. To function correctly with a REV 4 Ramsey, set the transfer mask in HDToolBox to `0x7ffffffc` for each partition.

**Q3: What improvements will the ReSDMAC offer over the original SDMAC?**

**A3:** The ReSDMAC aims to improve compatibility with accelerators by providing more consistent signal timing though the use of a PLL for generating the phase shifted clk signals. Timing often appears to be an issue with the original SDMAC chips.

**Q4: Can you provide details about the SDMAC timing issues?**

**A4:**

> [!NOTE]
> *The following is all speculation; however, it is based on my observations of the SDMAC internal circuitry.*

Inside the SDMAC phase-shifted versions of the 25Mhz system clock are produced by chaining together up to six inverters as shown below.

![image](https://github.com/user-attachments/assets/b833069f-c274-4bdc-b6ed-b4a3d32578d3)

The phase shift in degrees can be calculated using the following formula:

----------

```math
\begin{equation}
ps  = 360 \times \frac{td}{p}
\end{equation}
```

- $p = 40ns$ = *Time period of clk signal @ 25Mhz.*
- $td = n \times pd$ = *Signal delay time.*
- $n = 6$ = *Number of inverters in the chain.*
- $pd = 3ns ± 1ns$ = *Typical propagation delay for similar 2 micron cmos gate arrays of the era*

----------

These propagation delays would likely vary within the tolerance from chip to chip depending on various variables such as location on the wafer during manufacturing, temperature and voltage when operating.

- if we assume that pd = 2ns, then phase shift = 108 degrees.
- if we assume that pd = 3ns, then phase shift = 162 degrees.
- if we assume that pd = 4ns, then phase shift = 216 degrees.

it's clear to see the tolerance in the propagation delay can give rise to significant differences in the phase shift for these clk signals. This I believe is likely the cause of the SDMAC lottery with timing.

Also note other custom chips in the A3000 such as Ramsey, Gary and Buster take a CLK90 signal as an input for their phase-shifted clocks.

For further reading on what variables could affect timing, there is an interesting article here with lots of detail [Propagation Delay in CMOS Inverters](https://technobyte.org/propagation-delay-cmos-inverters/)

**Q5: Why should I set the transfer mask to `0x7ffffffc` when using a Rev 4 Ramsey?**

**A5:** To answer this first you need to understand that the DMA controller is technically split across the two chips (SDMAC & Ramsey). The spit across the IC's is necessitated by the fact that the DMA controller operates with a 32 bit data and address bus. There are simply not enough pins on the PLCC 84 package to accommodate 64 pins required for buses and the pins for the other control signals.

As Ramsey already had the 32 address pins it was logical to make these bidirectional on Ramsey so they can be used to drive the address bus when the SDMAC is the bus master and performing DMA transfers

 Ramsey contains an `ACR (Address Count Register)` which is loaded with the start address of the DMA transfer. When the `_DMAEN` signal from SDMAC is asserted Ramsey drives the address from the `ACR` on to the address bus. After each DMA transfer cycle completes, Ramsey will automatically increment the `ACR` by the correct amount, it achieves this by monitoring the cycle termination signals.

Now comes the important part :P

- **Rev 4 Ramsey:** The `ACR` can only be preset to an even longword boundary (bits 1 and 0 are always written as 0,0)
- **Rev 7 Ramsey:** The `ACR` can only be preset to an even word boundary (bit 0 is always written as 0).

The consequences of this are that a rev 4 ramsey can oinly address memory locations ending in 0x0, 0x4, 0x8 or 0xC.

But a Rev 7 Ramsey and address memory locations ending in  0x0, 0x2, 0x4, 0x6, 0x8, 0xA, 0xC and 0xE

Why does this matter? Well, as far as we can tell the `scsi.device` will detect if you are using a rev 4 or 7 Ramsey, if a rev 7 Ramsey is detected the `scsi.device` will assume you have an SDMAC rev 4 installed.

In this scenario the operating system may try to perform DMA transfers to the additional address alignments that the Rev 7 Ramsey is capable of however only the rev 4 SDMAC and the ReSDMAC have the logic to perform such transfers.

what does this mean for compatibility

Compatibility | Ramsey 4 | Ramsey 7
---------|----------|---------
 **SDMAC 2** | :white_check_mark: | :x:
 **SDMAC 4** | :white_check_mark: | :white_check_mark:
 **ReSDMAC** | :white_check_mark: | :white_check_mark:

 #### *tl-dr*

 So why do I need to set the transfer mask?

 In truth it should not be required, however we do not have the code for the various versions of `scsi.device` to check their behaviour, therefore, setting the transfer mask is a safety precaution to prevent the operating system attempting DMA transfers at alignments not supported by the Rev 4 Ramsey.
