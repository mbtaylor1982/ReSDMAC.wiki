# SCSI FSM - DMAC SCSI Interface state machine

## Summary

This FSM (Finite State Machine) controls the access cycles used to transfer data to and from the WDC33C93A SCSI controller.
It is responsible for accessing the WDC33C93A registers and for responding to DMA cycles in coordination with the CPU FSM.

### INPUTS

| Signal    | Description                                                                                |
| --------- | ------------------------------------------------------------------------------------------ |
| DREQ_     | data request from SCSI chip                                                                |
| FIFOFULL  | FIFOCNT = 8                                                                                |
| FIFOEMPTY | FIFOCNT = 0                                                                                |
| BOEQ3     | byte offset = 3                                                                            |
| DMADIR    | DMA direction (low=write to DISK)                                                          |
| CPUREQ    | CPU request. Cpu wants to read/write a SCSI register                                       |
| DSACK_    | DSACK to CPU                                                                               |
| RIFIFO_o  | Request to Increment FIFO counter (when this becomes invalid, then the increment was done) |
| RDFIFO_o  | Request to Decrement FIFO counter (when this becomes invalid, then the decrement was done) |
| RW        | Read/Write line from 68030.                                                                |

### OUTPUTS

| Signal    | Description                                                                    |
| --------- | ------------------------------------------------------------------------------ |
| DACK      | Data Acknowledge to SCSI chip                                                  |
| INCBO     | increment byte offset                                                          |
| INCNI     | increment pointer to next longword in                                          |
| INCNO     | increment pointer to next longword out                                         |
| RE        | read enable to SCSI chip                                                       |
| WE        | write enable to SCSI chip                                                      |
| SCSI_CS   | Chip select to SCSI chip                                                       |
| SET_DSACK | Make DSACK active                                                              |
| RIFIFO_d  | Request to Increment FIFO counter (out to CPU state machine)                   |
| RDFIFO_d  | Request to decrement FIFO counter (out to CPU state machine)                   |
| S2F       | Turn input buffers on so data can be read from SCSI chip (SCSI to FIFO)        |
| F2S       | Turn output buffers on so data can be written to SCSI chip (FIFO to SCSI)      |
| S2CPU     | Turn internal data buffers on to route data to be read from SCSI to the CPU    |
| CPU2S     | Turn internal data buffers on to route data to be written to SCSI from the CPU |

#### Schematic

![image](https://github.com/user-attachments/assets/e7de709c-911e-46a2-8221-991c4fa50190)

#### Timing diagram

```console
--              |<-------- 5 clocks per byte ------- >|

--              S0,7  | S1,8  | S2,9  | S3,10 | S6,13 | S0,7  | S1,8  | S2,9  |
--                  ___     ___     ___     ___     ___     ___     ___     ___
-- CPUCLK       ___/   \___/   \___/   \___/   \___/   \___/   \___/   \___/
--                          _____________________                   ___________
-- *DREQ        ___________/_________/   \_______\_________________/_________/
--              ___                 _______________________                 ___
-- *DSACK          \_______________/                       \_______________/
--              ___                 _______________________                 ___
-- *WE             \_______________/                       \_______________/
--              ___                 _______________________                 ___
-- *RE             \_______________/                       \_______________/
```

#### State Diagram

```mermaid
---
title: SCSI FSM
---
stateDiagram-v2
    
    [*] --> IDLE_DMA_RD
    
    IDLE_DMA_RD --> S2F_1 :SCSI to FIFO       
    IDLE_DMA_RD --> CPUREQ
    IDLE_DMA_RD --> IDLE_DMA_WR
    IDLE_DMA_RD --> IDLE_DMA_RD

    
    IDLE_DMA_WR --> CPUREQ
    IDLE_DMA_WR --> F2S_1 :FIFO to SCSI


    CPUREQ --> S2C_1 :SCSI to CPU
    CPUREQ --> C2S_1 :CPU to SCSI

    C2S_1 --> C2S_2
    C2S_2 --> C2S_3
    C2S_3 --> C2S_4
    C2S_4 --> C2S_5
    C2S_5 --> C2S_5  : wait for DSACK



    S2C_1 --> S2C_2
    S2C_2 --> S2C_3
    S2C_3 --> S2C_4
    S2C_4 --> S2C_5
    S2C_5 --> S2C_6
    S2C_6 --> S2C_6 : wait for DSACK



    F2S_1 --> F2S_2
    F2S_2 --> F2S_3
    F2S_3 --> F2S_4
    F2S_4 --> IDLE_DMA_WR

    S2F_1 --> S2F_2
    S2F_2 --> S2F_3
    S2F_3 --> S2F_4

    state end <<join>>
    IDLE_DMA_WR --> end
    C2S_5 --> end
    S2C_6 --> end
    S2F_4 --> end
    end --> IDLE_DMA_RD
```

* s0 = IDLE_DMA_RD

* s1 = S2F_1
* s2 = S2F_2
* s3 = S2F_3
* s6 = S2F_4

* s7 = IDLE_DMA_WR

* s8 = F2S_1
* s9 = F2S_2
* s10 = F2S_3
* s13 = F2S_4

* s50 = CPUREQ

* s51 = C2S_1
* s52 = C2S_2
* s53 = C2S_3
* s54 = C2S_4
* s55 = C2S_5

* s60 = S2C_1
* s61 = S2C_2
* s62 = S2C_3
* s63 = S2C_4
* s64 = S2C_5
* s65 = S2C_6

#### DMA read from SCSI device

```console
s0: 
    case (CPUREQ DREQ_ FIFOFULL DMADIR RIFIFO_o)
        0 1 ? 1 ? => s0; -- no data to get.
        0 0 0 1 0 => s1( RE DACK S2F); -- data ready, & room, & no incr. req. pending, so read it
        0 0 0 1 1 => s0; -- data ready, and room, but increment req is pending, so wait
        0 0 1 1 ? => s0; -- data ready, but no place to put it.
        0 ? ? 0 ? => s7; -- go to DMA write mode
        1 ? ? ? ? => s50; -- CPU wants access to a SCSI register
    endcase => ANY;

s1: 
    if FIFOFULL then s2 (INCNI INCNO) -- This can NEVER happen! It is here to keep INCNI/RIFIFO_d & INCNO/RDFIFO_d -- output logic different (gfl to dfd converter would eliminate one).
    else s2(RE DACK S2F); -- RE to scsi chip (This is the only line really necessary)

-- NOTE: Ending edge of RE is used to latch data in. SCSI spec says that it holds
-- read data valid for min of 5 nsecs, which SHOULD be enough hold time to latch it in.
-- Also, ensure BYTE OFFSET ptr & NEXT IN ptr don't change before data is latched in.

s2: 
    goto s3(S2F);

s3: 
    if BOEQ3 then s6(RIFIFO_d INCBO INCNI) -- if last byte in lword, increment the pointer
    else s6(INCBO);

s6: 
    goto s0;
```

#### DMA write to SCSI device

```console
s7: 
    case (CPUREQ DREQ_ FIFOEMPTY DMADIR RDFIFO_o)
        0 1 ? 0 ? => s7; -- SCSI chip doesn't want data yet.
        0 0 1 0 ? => s7; -- SCSI ready for data, but nothing in FIFO yet.
        0 0 0 0 0 => s8(DACK WE F2S); -- Data to send to SCSI, & no decrement pending, so send it
        0 0 0 0 1 => s7; -- Data to send to SCSI, but decrement is pending, so wait
        0 ? ? 1 ? => s0; -- go to DMA read mode
        1 ? ? ? ? => s50; -- CPU wants access to a SCSI register
    endcase => ANY;

s8: 
    goto s9(DACK WE F2S);

s9: 
    goto s10(F2S);

s10: 
    if BOEQ3 then s13(RDFIFO_d INCBO INCNO) -- if last byte in lword, increment the pointer
    else s13(INCBO);

s13: 
    goto s7;
```

#### CPU access to the SCSI internal registers

```console
s50:    
    case (RW)
        0 => s51(SCSI_CS WE CPU2S); -- Write to SCSI chip register.
        1 => s60(SCSI_CS RE S2CPU); -- Read from SCSI chip register.
    endcase => ANY;
```

#### Write to SCSI chip register

```console
s51: 
    goto s52(SCSI_CS WE CPU2S); -- Write to SCSI register
s52: 
    goto s53(SCSI_CS WE CPU2S);
s53: 
    goto s54(SCSI_CS CPU2S SET_DSACK);
s54: 
    goto s55;
s55: 
    if NOT DSACK_ then s55 -- Wait for write cycle to finish
    else s0;
```

#### Read from SCSI chip register

```console
s60: 
    goto s61(SCSI_CS RE S2CPU); -- Read from SCSI register
s61: 
    goto s62(SCSI_CS RE S2CPU); -- Read from SCSI register
s62: 
    goto s63(SCSI_CS RE S2CPU); -- Read from SCSI register
s63: 
    goto s64(SCSI_CS RE S2CPU SET_DSACK);
s64: 
    goto s65( S2CPU );
s65: 
    if NOT DSACK_ then s65(S2CPU) -- Wait for read cycle to finish
    else s0;
```

# CPU FSM

## Overview
The `CPU_SM.v` and `CPU_SM_INTERNALS.v` files implement a finite state machine (FSM) for managing Direct Memory Access (DMA) operations between a CPU and a FIFO buffer. The FSM handles:
- DMA reads from the FIFO to the CPU.
- DMA writes from the CPU to the FIFO.
- Special cases like flushing the FIFO or handling unaligned data transfers.
- Coordination of control signals for the CPU, FIFO, and DMA operations.

---

## Key Components

### Inputs
- **Clock Signals**: `CLK`, `CLK45`, `CLK90`, `CLK135` (phase-shifted versions of the main clock).
- **Control Signals**: `DMAENA` (DMA enable), `DMADIR` (DMA direction), `FLUSHFIFO` (flush FIFO), `FIFOEMPTY`, `FIFOFULL`.
- **Handshake Signals**: `DSACK0_`, `DSACK1_`, `STERM_`, `DREQ_` (data request).
- **Reset**: `nRESET`.

### Outputs
- **Control Outputs**: `BREQ` (bus request), `BGACK` (bus grant acknowledge), `PAS` (pre-address strobe), `PDS` (pre-data strobe), `F2CPUH`, `F2CPUL` (FIFO to CPU data signals), `PLHW`, `PLLW` (latch signals).
- **FIFO Management**: `INCFIFO`, `DECFIFO`, `STOPFLUSH`.

---

## FSM States

The FSM is implemented in `CPU_SM_INTERNALS.v` using a `case` statement with 27 defined states. Key states include:

### DMA Read from FIFO to CPU
- **`s0`**: Idle state. Waits for `DMAENA` to be asserted and checks FIFO status.
- **`s1`**: Requests the bus (`BREQ`) and waits for a grant (`nBGRANT`).
- **`s2`**: Starts a CPU cycle to write an aligned longword from the FIFO to the CPU.
- **`s3`**: Handles the first cycle of a CPU access. If the cycle is not terminated (`nSTERM`), it transitions to `s4`.
- **`s4`**: Waits for the cycle to end. If terminated, decrements the FIFO pointer (`DECFIFO`).

### DMA Write from CPU to FIFO
- **`s20`**: Idle state for write mode. Waits for `DMAENA` and checks FIFO status.
- **`s21`**: Requests the bus and waits for a grant.
- **`s22`**: Starts a CPU cycle to read an aligned longword from the CPU to the FIFO.
- **`s23`**: Handles the first cycle of a CPU access. If the cycle is not terminated, it transitions to `s24`.
- **`s24`**: Waits for the cycle to end. If terminated, increments the FIFO pointer (`INCFIFO`).

### Special Cases
- **`s6` to `s8`**: Handle unaligned data transfers (e.g., 16-bit oddword writes).
- **`s10` to `s12`**: Handle flushing the FIFO during a DMA read.
- **`s15`**: Checks if there is more data to process. If not, transitions to `letgo`.
- **`letgo`**: Returns to the idle state (`s0`).

---

## Signal Coordination

The FSM coordinates several signals to manage the DMA process:
- **Bus Request and Grant**: `BREQ` is asserted to request the bus, and `BGACK` acknowledges the grant.
- **FIFO Management**: `INCFIFO` and `DECFIFO` increment or decrement the FIFO pointer based on the direction of the DMA.
- **Data Latching**: `PLHW` and `PLLW` latch high and low words during data transfers.
- **Cycle Termination**: Handshake signals like `DSACK` and `STERM` determine when a cycle is complete.

---

## Integration with `CPU_SM.v`

The module `CPU_SM.v` instantiates the FSM from `CPU_SM_INTERNALS.v` and provides:
- Clock synchronization for inputs and outputs.
- Reset handling.
- Signal mapping between external inputs/outputs and the FSM.

---

## Summary of Operation

1. **Idle State**: The FSM starts in an idle state (`s0` or `s20`) and waits for `DMAENA` to be asserted.
2. **Bus Request**: The FSM asserts `BREQ` and waits for `BGACK` to gain control of the bus.
3. **Data Transfer**: Depending on the direction (`DMADIR`), the FSM either reads from the FIFO to the CPU or writes from the CPU to the FIFO.
4. **Cycle Management**: The FSM uses handshake signals (`DSACK`, `STERM`) to manage cycle termination and transitions between states.
5. **Special Cases**: Handles unaligned transfers, flushing the FIFO, and other edge cases.
6. **Completion**: Once all data is processed, the FSM transitions back to the idle state.

This FSM ensures efficient and synchronized DMA operations between the CPU and FIFO while handling various edge cases.

## State Diagram
```mermaid
---
title: CPU FSM
---
stateDiagram-v2
    [*] --> s0

    %% DMA Read from FIFO to CPU
    s0: Idle
    s0 --> s0: DMAENA=0 or FIFOFULL=0
    s0 --> s1: DMAENA=1 and FIFOFULL=1 and DMADIR=0
    s0 --> s20: DMAENA=1 and FIFOFULL=1 and DMADIR=1

    s1: Wait for Bus Grant
    s1 --> s1: nBGRANT=1 or CYCLEDONE=0
    s1 --> s2: CYCLEDONE=1 and A1=0
    s1 --> s6: CYCLEDONE=1 and A1=1
    s1 --> s10: CYCLEDONE=1 and LASTWORD=1

    s2: Start CPU Cycle (Aligned Longword)
    s2 --> s3

    s3: First Cycle of CPU Access
    s3 --> s4: nSTERM=1
    s3 --> s15: nSTERM=0

    s4: Wait for Cycle Termination
    s4 --> s15: DSACK=1 or nSTERM=0
    s4 --> s6: DSACK=0 and nDSACK1=1 and nDSACK0=1

    s6: Write 16-bit Oddword
    s6 --> s7

    s7: First Cycle of CPU Access (Unaligned)
    s7 --> s8: nSTERM=1
    s7 --> s15: nSTERM=0

    s8: Wait for Cycle Termination (Unaligned)
    s8 --> s15: DSACK=1 or nSTERM=0

    s10: Write Last Byte/Word
    s10 --> s11

    s11: First Cycle of CPU Access (Last Byte/Word)
    s11 --> s12: nSTERM=1
    s11 --> s15: nSTERM=0

    s12: Wait for Cycle Termination (Last Byte/Word)
    s12 --> s15: DSACK=1 or nSTERM=0

    s15: Check for More Data
    s15 --> letgo: FIFOEMPTY=1
    s15 --> s3: FIFOEMPTY=0

    letgo: Return to Idle
    letgo --> s0

    %% DMA Write from CPU to FIFO
    s20: Idle (Write Mode)
    s20 --> s21: DMAENA=1 and DMADIR=1 and FIFOEMPTY=1 and nDREQ=0
    s20 --> s0: DMAENA=1 and DMADIR=0

    s21: Wait for Bus Grant (Write Mode)
    s21 --> s21: nBGRANT=1 or CYCLEDONE=0
    s21 --> s22: CYCLEDONE=1 and A1=0
    s21 --> s30: CYCLEDONE=1 and A1=1

    s22: Start CPU Cycle (Aligned Longword)
    s22 --> s23

    s23: First Cycle of CPU Access (Write Mode)
    s23 --> s24: nSTERM=1
    s23 --> s35: nSTERM=0

    s24: Wait for Cycle Termination (Write Mode)
    s24 --> s35: DSACK=1 or nSTERM=0
    s24 --> s26: DSACK=0 and nDSACK1=1 and nDSACK0=1

    s26: Read 16-bit Oddword
    s26 --> s27

    s27: First Cycle of CPU Access (Unaligned Write)
    s27 --> s28

    s28: Wait for Cycle Termination (Unaligned Write)
    s28 --> s35: DSACK=1

    s30: First Oddword Access
    s30 --> s31

    s31: First Cycle of CPU Access (First Oddword)
    s31 --> s32: nSTERM=1
    s31 --> s35: nSTERM=0

    s32: Wait for Cycle Termination (First Oddword)
    s32 --> s35: DSACK=1 or nSTERM=0
    s32 --> s33: DSACK=0 and nDSACK1=1 and nDSACK0=1

    s33: Bridge Data
    s33 --> s34

    s34: Complete Bridging
    s34 --> s35

    s35: Check FIFO Full
    s35 --> letgo: FIFOFULL=1
    s35 --> s23: FIFOFULL=0
```