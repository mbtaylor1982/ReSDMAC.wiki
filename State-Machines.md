# SCSI FSM
csi (newer version?!?)
`-- __________________________________________

-- DMAC SCSI Interface state machine
-- __________________________________________

INPUTS:
    DREQ_       -- data request from SCSI chip
    FIFOFULL    -- FIFOCNT = 8
    FIFOEMPTY   -- FIFOCNT = 0
    BOEQ3       -- byte offset = 3
    DMADIR      -- DMA direction (low=write to DISK)
    CPUREQ      -- CPU request. Cpu wants to read/write a SCSI register
    DSACK_      -- DSACK to CPU
    RIFIFO_o    -- Request to Increment FIFO counter (when this becomes invalid, then the increment was done)
    RDFIFO_o    -- Request to Decrement FIFO counter (when this becomes invalid, then the decrement was done)
    RW          -- Read/Write line from 68030.  
;

OUTPUTS:
    DACK        -- Data Acknowledge to SCSI chip
    INCBO       -- increment byte offset
    INCNI       -- increment pointer to next longword in
    INCNO       -- increment pointer to next longword out
    RE          -- read enable to SCSI chip
    WE          -- write enable to SCSI chip
    SCSI_CS     -- Chip select to SCSI chip
    SET_DSACK   -- Make DSACK active
    RIFIFO_d    -- Request to Increment FIFO counter (out to CPU state machine)
    RDFIFO_d    -- Request to decrement FIFO counter (out to CPU state machine)
    S2F         -- Turn input buffers on so data can be read from SCSI chip (SCSI to FIFO)
    F2S         -- Turn output buffers on so data can be written to SCSI chip (FIFO to SCSI)
    S2CPU       -- Turn internal data buffers on to route data to be read from SCSI to the CPU
    CPU2S       -- Turn internal data buffers on to route data to be written to SCSI from the CPU
;


# CPU FSM