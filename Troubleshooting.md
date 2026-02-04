# Troubleshooting

This page covers common issues and solutions when building, programming, or using the ReSDMAC.

## Programming Issues

### USB Blaster Not Detected

**Symptoms**: Quartus Programmer doesn't see the USB Blaster device.

**Solutions**:
- Ensure USB Blaster drivers are installed (included with Quartus)
- Try a different USB port (preferably USB 2.0)
- On Windows, check Device Manager for driver issues
- Restart the Quartus Programmer application

### Programming Fails or Times Out

**Symptoms**: Programming starts but fails to complete or times out.

**Solutions**:
- Verify the correct `.pof` file is selected for your FPGA variant (10M02, 10M04, or 10M16)
- Check that the JTAG connections are secure
- Ensure the ReSDMAC board has proper power (3.3V from USB Blaster or external)
- Try reducing the JTAG clock speed in Quartus Programmer settings

### Blank Check Fails After Programming

**Symptoms**: Programming appears successful but verification fails.

**Solutions**:
- Reprogram the device
- Check for stable power supply during programming
- Verify the `.pof` file isn't corrupted (re-download from releases)

## Hardware Issues

### Board Doesn't Power On

**Symptoms**: No activity when installed in A3000 or connected to USB Blaster.

**Solutions**:
- Check for solder bridges, especially around the voltage regulator (U2)
- Verify continuity between VCC and GND is open (no short)
- Inspect BGA solder joints under magnification if possible
- Check the LM1117-3.3V regulator orientation

### SCSI Devices Not Detected

**Symptoms**: A3000 boots but doesn't see SCSI drives.

**Solutions**:
- Verify the ReSDMAC is programmed with the correct firmware
- Check PLCC plug is fully seated in the socket
- Ensure Ramsey compatibility settings are correct (see [FAQ](https://github.com/mbtaylor1982/ReSDMAC/wiki/FAQ))
- If using Ramsey Rev 4, set transfer mask to `0x7ffffffc` in HDToolBox

### Intermittent SCSI Errors

**Symptoms**: Random read/write errors, system hangs during disk access.

**Solutions**:
- Check SCSI cable and termination
- Verify SCSI device IDs don't conflict
- Ensure proper grounding between ReSDMAC and motherboard
- Check for cold solder joints on the bus switches (U3-U6)

### System Won't Boot

**Symptoms**: A3000 fails to boot or shows abnormal behavior with ReSDMAC installed.

**Solutions**:
- Remove ReSDMAC and verify system boots with original SDMAC (if available)
- Reprogram the FPGA with fresh firmware
- Check PLCC plug pins for bent or damaged contacts
- Verify no pins are bridged on the PLCC plug

## Build Issues

### Docker Build Fails

**Symptoms**: Build process fails when using Docker container.

**Solutions**:
- Ensure Docker Desktop is running
- Check you have sufficient disk space for the container image
- Try pulling the container image manually: `docker pull`
- On Windows, ensure WSL2 is properly configured

### Quartus Compilation Errors

**Symptoms**: Build fails with Quartus errors in the terminal.

**Solutions**:
- Ensure you're using the correct Quartus version (V19.1 recommended for 10M02)
- Check for sufficient disk space
- Verify all source files are present (git clone was complete)

## Getting Help

If you're still having issues:

1. Check the [FAQ](https://github.com/mbtaylor1982/ReSDMAC/wiki/FAQ) for known compatibility notes
2. Search existing [GitHub Issues](https://github.com/mbtaylor1982/ReSDMAC/issues)
3. Ask in the Discord server (link in main README)
4. Open a new GitHub issue with detailed information about your problem
