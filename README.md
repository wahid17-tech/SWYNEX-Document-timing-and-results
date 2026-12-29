# SWYNEX-Document-timing-and-results

**VLSI Design Internship — Task 4: Document timing and results**
Simulated Digital controller, concluding the four-task series:
Task 1 Specify logic → Task 2 Write Verilog → Task 3 Simulate testbench →
Task 4 Document timing and results.
All inputs are synthetic practice data; no real client data is used.

## Design summary

```verilog
assign y = (~reset) & enable & input_a & input_b;
```

- `reset` — active-high, dominant: `reset=1` forces `y=0` regardless of
  every other input.
- `enable` — active-high gate: `enable=0` forces `y=0`.
- `input_a`, `input_b` — both must be 1 for `y=1`.
- Only 1 of the 16 input combinations asserts `y`
  (`reset=0, enable=1, input_a=1, input_b=1`, case T08).

## Timing documentation

### 1. Combinational core (`digital_controller`)

- **No clock.** The core is pure combinational logic (a 4-input AND with
  an inverted reset input). There is no state, no edge, and no cycle.
- **Output follows inputs.** Whenever any input changes, `y`
  re-evaluates to the new truth-table value after the gate propagation
  delay. In simulation (zero-delay RTL) this appears instantaneous;
  in hardware it would be one AND-gate delay.
- **Reset dominance in time:** asserting `reset` at any moment drives
  `y` to 0 as soon as the change propagates — no waiting for a clock.
  De-asserting reset lets `y` rise again only if `enable`, `input_a`
  and `input_b` are all 1 at that moment.
- **Enable gating in time:** dropping `enable` mid-operation turns
  `y` off immediately; raising it re-enables the output path.
- **Glitch note:** because inputs can change at different times, brief
  transient values are possible in real hardware while signals settle.
  The registered wrapper below exists for systems that must sample a
  clean, settled value.

Timing behaviour (combinational):

| Event | `y` response | Clock needed? |
|---|---|---|
| Inputs become 0,1,1,1 | `y` rises to 1 | No |
| `reset` 0→1 (any inputs) | `y` falls to 0, dominant | No |
| `enable` 1→0 | `y` falls to 0 | No |
| `input_a` or `input_b` 1→0 | `y` falls to 0 | No |
| Any input change | `y` = new truth-table value | No |

### 2. Registered wrapper (`digital_controller_reg`)

- **Rising-edge clocked.** On each rising edge of `clk` (with
  `reset=0`), `y_reg` samples the combinational result.
- **1-cycle latency.** Inputs applied during cycle N appear on
  `y_reg` after the clock edge that ends cycle N — i.e. the registered
  output is delayed by exactly one clock cycle relative to the
  combinational output. This is the price of a clean, synchronous
  output, and it must be budgeted in any pipeline that consumes `y_reg`.
- **Asynchronous active-high reset.** `reset=1` clears `y_reg` to 0
  **immediately**, without waiting for a clock edge (verified in
  simulation). While reset is held, clock edges have no effect.
- **Reset release:** after `reset` returns to 0, the next rising edge
  samples the current combinational result normally.

Registered timing sequence (verified in Task 3 simulation):

| Step | Stimulus | `y_reg` | Why |
|---|---|---|---|
| 1 | Inputs 0,1,1,1 applied, no clock yet | unchanged (0) | Register only updates on an edge |
| 2 | Rising clock edge | 1 | Samples combinational result (1-cycle latency) |
| 3 | `reset` asserted between edges | 0 immediately | Asynchronous reset, no clock needed |
| 4 | Clock edges while `reset=1` | stays 0 | Reset dominant over clock |

See `docs/01_timing_diagram_light.png` (combinational timing) and
`docs/02_registered_timing_light.png` (clocked timing, latency, async reset).

## Results summary (all four tasks)

| Task | Deliverable | Result |
|---|---|---|
| 1. Specify logic | Truth table (16 rows), clock/reset assumptions, validation | Logic derived: `y=(~reset)&enable&input_a&input_b`; 16/16 practice cases match — **Approved** |
| 2. Write Verilog | Synthesizable module + registered wrapper, self-checking testbench | Icarus Verilog simulation PASS, 16/16 combinations — **Approved** |
| 3. Simulate testbench | Exhaustive + directed + registered checks, VCD waveform | **PASS: all 23 checks** (16 exhaustive + 5 directed + 2 registered), 100% truth-table coverage — submitted, in review at time of writing |
| 4. Document timing and results | This report: timing behaviour, latency, reset timing, limitations | Combinational: no clock, immediate response. Registered: 1-cycle latency, async reset |

Key numbers:
- Truth-table coverage: **16/16 (100%)**
- Directed corner cases: **5/5 PASS** (normal assert, reset-dominant,
  enable-off, input_a low, input_b low)
- Registered checks: **2/2 PASS** (1-cycle latency, async reset)
- Total simulation checks: **23/23 PASS**
- Practice-data cross-check: **16/16 match**; missing and non-binary
  inputs rejected with an error, never silently replaced

See `docs/03_results_summary_light.png` and
`docs/04_final_summary_light.png`.

## Validation

`validation/validation.csv` summarises expected vs. observed behaviour
with evidence references (`outputs/simulation_log.txt`,
`outputs/simulation_results.csv`, `outputs/digital_controller.vcd`).

## How to reproduce

```bash
iverilog -o sim src/digital_controller.v src/digital_controller_tb.v
vvp sim
# PASS: all 23 checks match (16 exhaustive + 5 directed + 2 registered)

gtkwave outputs/digital_controller.vcd   # optional waveform view
python3 scripts/validate.py              # practice-data cross-check
```

## Repository contents

| Path | Contents |
|---|---|
| `src/digital_controller.v` | Combinational core + registered wrapper |
| `src/digital_controller_tb.v` | Self-checking testbench (23 checks, VCD dump) |
| `truth_table.md` / `truth_table.csv` | 16-row truth table (Task 1) |
| `outputs/` | Simulation log, results table, VCD waveform |
| `validation/validation.csv` | Timing/results validation summary |
| `data/` | Supplied synthetic inputs, unchanged |
| `scripts/validate.py` | Practice-data cross-check |
| `docs/` | Light-theme timing/results images + LinkedIn draft |

## Assumptions and limitations

- Synthetic inputs only; clean binary signals assumed. No credentials
  or personal information are included.
- **No synthesis or timing closure was performed.** Propagation delay,
  setup/hold times, clock-to-Q delay, maximum clock frequency, and
  power were not characterised against any target library or FPGA/ASIC
  flow; RTL simulation is zero-delay, so all timing statements are
  functional (cycle-level), not nanosecond-level sign-off numbers.
- Metastability and synchronisation of asynchronous inputs (including
  reset release near a clock edge) are out of scope.
- The design is a small combinational function; conclusions do not
  extend to larger controllers with state machines or datapaths.
