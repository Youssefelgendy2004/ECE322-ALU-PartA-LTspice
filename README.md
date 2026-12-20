# ECE322 Part A: 4-bit Signed CMOS ALU (LTspice)

Transistor-level static CMOS ALU for ECE322 (Nile University). Two 4-bit signed inputs A and B, a 3-bit mode, an 8-bit signed result C and three flags (Sign, Zero, Divide-by-Zero). Everything is built from two cells, an inverter and a 2-input NAND (2,890 MOSFETs), at 1.8 V with level-1 models.

| Mode | Operation |
|---|---|
| 000 | ADD, C = A + B |
| 001 | SUB, C = A - B |
| 010 | MUL, C = A x B |
| 011 | MOD, C = A % B (sign of A; B = 0 gives C = 0 and DivZ = 1) |
| 100 | ASR, C = A >>> B (B unsigned) |
| 101-111 | C = 0 |

## Folders

- `ltspice/ALU_design/`: the ALU schematics and symbols, `alu_cells.lib`, and the functional testbench `RUN_ALU.asc` (13 demo vectors).
- `ltspice/testbenches/`: the delay and power benches, with their own copy of the design sheets so each folder runs on its own. LTspice logs (`.log`) from our runs are kept; waveform files (`.raw`) are not, because LTspice regenerates them.
- `report/`: LaTeX source of the Part A report (`main.tex`, `figures/`) and the compiled PDF.

## Design files (`ltspice/ALU_design/`)

| File | What it is |
|---|---|
| `alu_cells.lib` | supply value, NM/PM models, transistor sizes |
| `ece_inv`, `ece_nand` | transistor-level inverter and NAND2 |
| `G_AND`, `G_OR`, `G_XOR`, `G_MUX` | gates built from the two cells |
| `HALF_ADDER`, `FULL_ADDER` | adders |
| `ADD_SUB` | shared 5-bit add/subtract unit |
| `MULTIPLIER` | Baugh-Wooley signed 4x4 multiplier |
| `REMAINDER`, `DIV_STAGE`, `NEGATE_IF` | MOD unit (restoring division on magnitudes) |
| `ARITH_SHIFT` | MUX barrel shifter |
| `SELECT_FLAGS` | mode decoder, output selector, Sign/Zero/DivZ |
| `ALU_CORE` | top level: the four units and the selector |

## Testbenches (`ltspice/testbenches/`, `RUN_ALU` in `ltspice/ALU_design/`)

| Bench | Purpose | Result |
|---|---|---|
| `RUN_ALU.asc` | 13 demo vectors, 100 ns each (`.tran 0 1.3u 0 20p`) | 13/13 match |
| `DELAY_ADD/SUB/MUL/MOD/ASR.asc` | best case at 5 ns, worst case at 15 ns, `.meas` 50% to 50% | see table below |
| `DELAY_ALU.asc` | whole-ALU best case at 5 ns (mode switch MUL to MOD, A = -2, B = 0) and worst case at 15 ns (mode 101 with A = 7, B = 0 to MOD with A = -5, B = 1) | 37.3 / 398.3 ps |
| `POWER_<OP>_SHORT.asc` | 64 random (A,B) pairs, one every 1.5 ns, `.meas` Pavg, E/op, Pstatic (numbers used in the report) | see table below |
| `POWER_ALU_MIXED.asc` | whole-ALU power: 64 random (mode,A,B), mode picked from the 5 ops, one every 1.5 ns | 914.7 uW, 1.372 pJ |
| `POWER_<OP>.asc` | longer version, all 256 (A,B) pairs (385.5 ns, slow to run) | |
| `ADD_SUB_TB.asc`, `CHECK_*_HIER.asc` | small unit checks | |

Open a bench from its own folder (so LTspice finds the sub-sheets and `alu_cells.lib`), run it, then View > SPICE Error Log for the `.meas` values.

## Results (LTspice, 1.8 V, 10 fF loads)

| Op | Best delay (ps) | Worst delay (ps) | Avg power (uW) | Energy/op (pJ) |
|---|---|---|---|---|
| ADD | 64.2 | 166.1 | 857.3 | 1.286 |
| SUB | 66.0 | 180.2 | 887.9 | 1.332 |
| MUL | 55.2 | 181.4 | 890.5 | 1.336 |
| MOD | 52.5 | 398.4 | 1001.0 | 1.502 |
| ASR | 54.4 | 145.5 | 827.0 | 1.240 |
| Whole ALU | 37.3 | 398.3 | 914.7 (mixed modes) | 1.372 |

## Team

Youssef Abdellatif, Rawda Mansour, Youssef Abdelaziz, Abeer Awad.
