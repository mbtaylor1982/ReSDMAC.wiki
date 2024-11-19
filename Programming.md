





### Programming

To program the ReSDMAC board you will need a USB Blaster Cable (clones appear to work well enough)
you will also need a copy of the Quartus Programming software.

> [!NOTE]
> It is important to use the linked version of the Quartus Programmer with the 10M02SCU169C8G as later versions do not work with this FPGA.

Download: 
[QuartusProgrammerSetup-19.1.0.670-windows.exe](https://cdrdv2.intel.com/v1/dl/getContent/664527/664601?filename=QuartusProgrammerSetup-19.1.0.670-windows.exe)




- If your board is fitted with a 10M16SCU169C8G use `RESDMAC_10M16_v0.x.pof`
- If your board is fitted with a 10M04SCU169C8G use `RESDMAC_10M04_v0.x.pof`
- If your board is fitted with a 10M02SCU169C8G use `RESDMAC_10M02_v0.x.pof`

open the Quartus programmer and follow these steps

1. click `Add File`, select the .pof file you downloaded, and click ok.
2. Check the boxes for `Program/Configure`, `Verify` and `Blank-Check`
3. Click the `Start` button
4. after 30 seconds or so the progress bar should show `100% (Successful)`

![image](https://github.com/user-attachments/assets/7bf30a61-c39e-47a5-929d-650a1087bf92)
