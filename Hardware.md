# Rev. 1A

> [!warning]
> Please note this project requires BGA soldering, unless you have the appropriate equipment and experience we highly recommend you have the PCBs populated & assembled by your preferred vendor.

[:desktop_computer: Click Here for the Interactive BOM](https://github.com/mbtaylor1982/ReSDMAC/wiki/ReSDMAC-ibom.html)

## Bill Of Materials (BOM)

> [!NOTE]
> You need to choose between a [DIY PLCC plug (U8)](https://github.com/jbilander/PLCC-84-plug) or Winslow plug (U7) before ordering parts.

| Reference        | Name/Value                                | Package                         | LCSC Part Num                                      | Qty | Notes                                                                                                                                             |
|------------------|-------------------------------------------|---------------------------------|----------------------------------------------------|-----|---------------------------------------------------------------------------------------------------------------------------------------------------|
| U1               | 10M04SCU169C8G                            | BGA-169 11.0x11.0mm_Layout13x13 | [C1521951](https://jlcpcb.com/partdetail/C1521951) | 1   | FPGA Intel MAX 10 [10M04SCU169C8G](https://www.mouser.com/ProductDetail/989-10M04SCU169C8G)                                                       |
| U2               | LM1117-3.3                                | SOT-223                         | [C126027](https://jlcpcb.com/partdetail/C126027)   | 1   | Low-Dropout Linear Regulator 3.3 Volt                                                                                                             |
| U3-U6            | SN74CBTD16210                             | TSSOP-48 6.1x12.5mm_P0.5mm      | [C2674762](https://jlcpcb.com/partdetail/C2674762) | 4   | 20-BIT FET Bus switch with level shifting, high-speed TTL-compatible. [74CBTD16210DGGR](https://www.mouser.com/ProductDetail/595-74CBTD16210DGGR) |
| U7               | Winslow PLCC-84 Plug                      | W9328                           |                                                    | 1   | ZC160 with 7.2mm pins or ZC158 with 9.3mm pins [W9328](https://www.winslowadaptics.com/app/uploads/2019/03/PLCC-Plug-Range-Datasheet.pdf)         |
| U8               | PLCC-84_TH_pin_holes                      | TH_plug_pins                    |                                                    | 1   | Pins that could be used with the DIY-plug rev1d PCBs for manual fitting, L8.7mm [Aliexpress](https://www.aliexpress.com/item/32893608810.html)    |
| RN1-RN2          | CAY16-103J4LF RES ARRAY 4 Resistors 10k Ω | 1206                            | [C784821](https://jlcpcb.com/partdetail/C784821)   | 2   | [CAY16-103J4LF](https://www.mouser.com/ProductDetail/652-CAY16-103J4LF)                                                                           |
| C1-C3            | Capacitor 10uF                            | 1206                            | [C13585](https://jlcpcb.com/partdetail/C13585)     | 3   |                                                                                                                                                   |
| C4,C5,C8,C11     | Capacitor 1uF                             | 0805                            | [C28323](https://jlcpcb.com/partdetail/C28323)     | 4   |                                                                                                                                                   |
| C6,C7,C9,C10     | Capacitor 0.1uF  = 100nF                  | 0805                            | [C49678](https://jlcpcb.com/partdetail/C49678)     | 4   |                                                                                                                                                   |
| C12-C19, C21-C24 | Capacitor 0.01uF = 10nF                   | 0603                            | [C57112](https://jlcpcb.com/partdetail/C57112)     | 12  |                                                                                                                                                   |
| C20              | Capacitor 0.1uF  = 100nF                  | 0603                            | [C14663](https://jlcpcb.com/partdetail/C14663)     | 1   |                                                                                                                                                   |

## Ordering PCBs

The gerbers for ordering PCBs can be found in the `Manufacturers` folder within `Kicad_Outputs_vx.x.zip` in the [latest release](https://github.com/mbtaylor1982/ReSDMAC/releases/latest)

### Layer Sequence

- L1(Top layer):    F_Cu.gbr
- L2(Inner layer1): GND_Cu.gbr
- L3(Inner layer2): VCC_Cu.gbr
- L4(Bottom layer): B_Cu.gbr

#### JLC PCB

1. Upload the gerber file labeled `ReSDMAC-_PCBWay_compress.zip`, this contains the gerbers specific to JLCPCB
2. Select `Material Type` = `FR-4 TG155`, this is recommended for 4 layer PCBs like this
3. Set `Mark on PCB` to `Order Number (Specify Position)`. "JLCJLCJLCJLC" will be replaced with the order number on the silkscreen.

##### PCB Assembly

1. Set `PCBA Type` = `Standard`
2. Set `Assembly Side` = `Both Sides`
3. Set `PCBA Qty` to match the previous step.
4. click next
5. Upload the [BOM file](https://github.com/mbtaylor1982/ReSDMAC/wiki/bom_JLC.csv)
6. Upload the [positions cpl file](https://github.com/mbtaylor1982/ReSDMAC/wiki/positions_JLC.csv)

## Assembly Notes

### If Using JLCPCB Assembly Service

JLCPCB will assemble most SMD components. You will need to manually install:

- **U7 or U8**: The PLCC-84 plug (either Winslow or DIY version)

### Manual Assembly Tips

If assembling components yourself:

- Use a hot air rework station or reflow oven for the BGA FPGA (U1)
- TSSOP-48 packages (U3-U6) can be hand soldered with fine-tip iron and flux
- Start with smaller components (capacitors, resistors) before larger ICs
- Use the [Interactive BOM](https://github.com/mbtaylor1982/ReSDMAC/wiki/ReSDMAC-ibom.html) to locate component positions

### Tools Required

- Soldering iron with fine tip (for through-hole and TSSOP)
- Hot air station or reflow capability (for BGA)
- Flux and solder (leaded solder recommended for easier reflow)
- Magnification (loupe or microscope for inspection)
- Multimeter (for continuity checks)

## Testing After Assembly

1. **Visual Inspection**: Check for solder bridges, especially on fine-pitch components
2. **Continuity Check**: Verify no shorts between VCC and GND
3. **Program the FPGA**: Follow the [Programming Guide](https://github.com/mbtaylor1982/ReSDMAC/wiki/Programming)
4. **Install in A3000**: Insert the ReSDMAC into the SDMAC socket
5. **Boot Test**: Power on and verify the system boots normally with SCSI devices detected
