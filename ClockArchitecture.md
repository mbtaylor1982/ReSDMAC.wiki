# 100MHz Clock Architecture

This document explains the conversion from phase-shifted 25MHz clocks to a single 100MHz clock with phase tracking in the ReSDMAC design.

## Table of Contents
1. [Multi-Stage Synchronizers](#multi-stage-synchronizers)
2. [Clock Domain Comparison](#clock-domain-comparison)
3. [Phase Mapping Reference](#phase-mapping-reference)
4. [Benefits Summary](#benefits-summary)

---

## Multi-Stage Synchronizers

### The Problem
Asynchronous inputs from external peripherals (like `_DREQ`, `INTA` from WD33C93) can cause metastability when sampled directly by flip-flops. This leads to:
- Unpredictable logic states
- System hangs or crashes
- Intermittent failures

### The Solution: 2-Stage Synchronizer Chain

**Best Practice Pattern:**
```verilog
// Multi-stage synchronizer for async input
reg dreq_sync1, dreq_sync2;

always @(posedge CLK100 or negedge nRESET) begin
    if (~nRESET) begin
        dreq_sync1 <= 1'b1;  // Initialize to inactive state
        dreq_sync2 <= 1'b1;
    end
    else begin
        dreq_sync1 <= aDREQ_;      // First stage: may go metastable
        dreq_sync2 <= dreq_sync1;  // Second stage: stable output
    end
end

// Use dreq_sync2 in all logic (NEVER use dreq_sync1 or aDREQ_ directly)
wire DREQ_synchronized = dreq_sync2;
```

**Why 2 Stages?**
- Stage 1: Captures the async signal (may be metastable)
- Stage 2: Allows metastability to resolve before use
- MTBF (Mean Time Between Failures) increases exponentially with each stage
- 2 stages = ~10^12 hours MTBF (sufficient for most applications)

**Latency:** 2 clock cycles (20ns @ 100MHz) - acceptable for these control signals

---

## Clock Domain Comparison

### OLD Architecture (Phase-Shifted Clocks)

```
25MHz Reference Clock
        ↓
      [PLL]
        ↓
   ┌────┴────┬────────┬────────┐
   ↓         ↓        ↓        ↓
 CLK(0°)  CLK45   CLK90   CLK135
   |         |        |        |
   |         |        |        └─→ Input sampling (CLK135 @ 135°)
   |         |        └──────────→ Output registration (CLK90 @ 90°)
   |         └───────────────────→ Special operations (CLK45 @ 45°)
   └─────────────────────────────→ State transitions (CLK/SCLK @ 0°)

4 separate clock domains!
```

**Issues:**
- Complex clock domain crossing (CDC) logic required
- Difficult timing closure (multiple clock relationships)
- Hard to implement proper synchronizers
- Synthesis tools struggle with multi-clock optimization

### NEW Architecture (100MHz with Phase Tracking)

```
25MHz Reference Clock
        ↓
      [PLL]
        ↓
     CLK100 (single clock domain!)
        ↓
  [Phase Counter] → phase[1:0]
        ↓
   phase_defs.vh (defines PHASE_0/1/2/3)
        ↓
All logic uses: if (phase == `PHASE_N)

All logic on single CLK100 clock!
Phase comparisons used as ENABLES, not separate clocks.
```

**Benefits:**
- Single clock domain = no CDC issues
- All logic runs at 100MHz with phase-based enables
- Easy to implement proper 2-stage synchronizers
- Better timing closure (tools optimize single-clock designs)
- Same 10ns timing granularity as before
- Cleaner code with named phase constants

---

## Phase Mapping Reference

Based on phase_counter.v, the phase counter initializes to 3 and increments on each posedge CLK100:

| Original Clock | Timing | 100MHz Equivalent | Usage |
|----------------|--------|-------------------|-------|
| **posedge CLK** | 0° (0ns, 40ns...) | `posedge CLK100 when phase == 3` | Base timing, state machines |
| **posedge CLK45** | 45° (5ns, 45ns...) | `negedge CLK100 when phase == 0` | Special operations |
| **posedge CLK90** | 90° (10ns, 50ns...) | `posedge CLK100 when phase == 0` | Output registration, FIFO ops |
| **posedge CLK135** | 135° (15ns, 55ns...) | `negedge CLK100 when phase == 1` | Input sampling |
| **negedge CLK** | 180° (20ns, 60ns...) | `posedge CLK100 when phase == 1` | State machine sampling |
| **negedge CLK45** | 225° (25ns, 65ns...) | `negedge CLK100 when phase == 2` | (rarely used) |
| **negedge CLK90** | 270° (30ns, 70ns...) | `posedge CLK100 when phase == 2` | (rarely used) |
| **negedge CLK135** | 315° (35ns, 75ns...) | `negedge CLK100 when phase == 3` | (rarely used) |

### Key Timing Points

**Phase Counter Behavior:**
- Reset value: `phase = 3` (aligns with 0° of 25MHz cycle)
- Increments on each posedge CLK100: `3→0→1→2→3→0...`
- Complete cycle every 40ns (one 25MHz period)
- Phase value indicates which quarter-cycle interval we're in:
  - `phase=0`: 0-10ns interval (0-89° of 25MHz)
  - `phase=1`: 10-20ns interval (90-179° of 25MHz)
  - `phase=2`: 20-30ns interval (180-269° of 25MHz)
  - `phase=3`: 30-40ns interval (270-359° of 25MHz)

**Important Note:**
When checking `phase == N` in clocked logic, the value seen is from BEFORE the clock edge.
Example: At the posedge at 10ns, checking `phase == 0` sees the value from the 0-10ns interval.

**Code Pattern:**
```verilog
`include "phase_defs.vh"

// Instead of: @(posedge CLK90)
// Now use:
always @(posedge CLK100) begin
    if (phase == `PHASE_0) begin
        // Operations that were on posedge CLK90
    end
end
```

**Same timing precision, cleaner implementation!**

---

## Benefits Summary

### Technical Benefits
1. **Eliminates Clock Domain Crossing Issues**
   - All logic on single CLK100 domain
   - No CDC timing constraints needed
   - No metastability from multi-clock operation

2. **Enables Proper Synchronizers**
   - Easy to implement 2-stage synchronizers
   - All on same clock = reliable MTBF calculations
   - Fixes async input metastability risks

3. **Better Timing Closure**
   - Modern FPGA tools optimize single-clock designs better
   - Simpler static timing analysis
   - Easier to meet timing requirements

4. **Easier to Debug**
   - Single clock in simulation = faster, clearer waveforms
   - No phase relationship issues
   - Deterministic behavior

5. **Same Timing Precision**
   - 10ns granularity maintained (4 phases per 25MHz cycle)
   - Exact timing equivalence to original design
   - Can fine-tune phase timing if needed

### Practical Benefits
1. **More Maintainable**
   - Easier to understand (standard single-clock pattern)
   - New developers can contribute easier
   - Less error-prone

2. **More Flexible**
   - Can add new features without CDC complexity
   - Easy to add wait states or adjust timing
   - Phase-based enables are intuitive

3. **Better Testing**
   - Simulation runs faster (single clock)
   - Easier to write testbenches
   - Formal verification possible

---

## Implementation Status

The 100MHz clock architecture conversion has been completed:

1. ✅ **PLL Modified** - Reconfigured to generate single 100MHz clock
2. ✅ **phase_counter Created** - Tracks phases 0-3, initializes to phase 3
3. ✅ **phase_defs.vh Created** - Shared phase definitions (PHASE_0/1/2/3)
4. ✅ **RESDMAC Updated** - Top-level infrastructure converted
5. ✅ **CPU_SM Conversion** - Converted to phase-based enables
6. ✅ **SCSI_SM Conversion** - Converted to phase-based enables
7. ✅ **FIFO Conversion** - Converted with correct phase mappings
8. ✅ **Datapath Conversion** - All submodules converted

---

## See Also

- [Timing Constraints](https://github.com/mbtaylor1982/ReSDMAC/wiki/TimingConstraints) - CDC notes and timing specs
- [State Machines](https://github.com/mbtaylor1982/ReSDMAC/wiki/State-Machines) - CPU and SCSI FSM documentation
- [Developer Guide](https://github.com/mbtaylor1982/ReSDMAC/wiki/DeveloperGuide) - Architecture overview
