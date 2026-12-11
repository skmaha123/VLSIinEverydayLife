[Zoom in](#zoom) [A day of chips](#day) [The switch](#switch) [Logic](#logic) [Moore's law](#moore) [Making a chip](#fab) [Design flow](#flow) [Power](#power) [India & careers](#india) [Quiz](#quiz)

# VLSI in everyday life

Very Large Scale Integration means putting billions of tiny switches, called transistors, on one piece of silicon smaller than your fingernail. Drag the slider to zoom from your phone down to a single transistor.

Level 1 of 5

15 cm

### Your phone

Inside the case is a circuit board. The biggest chip on it, under a metal shield, is the system-on-chip (SoC): the phone's brain.

The board also carries memory (LPDDR DRAM, UFS flash), a power-management IC, RF front-end and Wi-Fi/Bluetooth chips, and many sensors made with MEMS technology.

**\~19 billion** transistors in a recent phone processor

**1,000+** chips in a typical modern car

**\~3 nm** name of today's most advanced process node

**\~3 months** for a wafer to go through a fab

## A day of chips

From the alarm in the morning to the TV at night, every moment touches dozens of chips. Pick a time of day to see which chips are at work.

### Car or scooter

A modern car carries more than a thousand chips: engine control, ABS brakes, airbags, infotainment.

Engine and battery control units (microcontrollers)

Airbag and ABS controllers with safety checks

Power transistors in electric-vehicle motor drives

Automotive chips meet AEC-Q100 qualification and ISO 26262 functional safety, with lock-step CPU cores that check each other.

## A transistor is a switch with no moving parts

A MOSFET has three terminals. When the **gate** voltage passes a threshold, it pulls electrons to the surface of the silicon and forms a thin **channel**. Current can then flow from **source** to **drain**: the switch is ON. Remove the gate voltage and the channel vanishes: OFF. That is a 1 and a 0.

Gate voltage VGS 0.75 V

Drain voltage VDS 0.80 V

ON · ID = 0.122 mA

Saturation: ID = ½k(VGS − VT)² = 0.122 mA

Long-channel square-law model with VT = 0.40 V and k′W/L = 2 mA/V². Real short-channel devices show velocity saturation, so ID grows more nearly linearly with overdrive.

## Switches make logic, logic makes a computer

Put one p-type transistor on top and one n-type below and you get a CMOS inverter. Arrange four and you get a NAND gate, the brick from which every digital chip can be built. Tap the inputs: green transistors are ON.

### Truth table: NAND

| A | B | Y |
| --- | --- | --- |
| 0 | 0 | 1 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

4 transistors. The pull-up (PMOS) network and pull-down (NMOS) network are never both on, so a CMOS gate draws almost no current when it is not switching.

### Add two bits: a full adder

Every calculation your phone does starts here. Two XOR, two AND and one OR gate (28 transistors in standard CMOS) add bits A + B + carry-in.

Sum **0**

Carry out **1**

A+B+Cin in decimal **2**

S = A ⊕ B ⊕ Cin, Cout = AB + Cin(A ⊕ B). Chain 64 of these (with carry look-ahead for speed) and you have the adder in a 64-bit CPU.

## Transistor counts have doubled about every two years

2024 **208 billion**

NVIDIA B200, AI accelerator (two dies).

Gordon Moore predicted this trend in 1965. From 2,300 transistors in 1971 to over 200 billion is a factor of nearly 100 million. Counts are the makers' published figures, rounded.

## From sand to chip in ten steps

Step 5 of 10

### Expose through a mask

Ultraviolet light shines through a mask carrying the circuit pattern, shrunk by a lens.

Resolution ≈ k₁λ/NA. Leading fabs use EUV light at 13.5 nm; 193 nm immersion tools use multiple patterning.

## How engineers design a chip

No one draws billions of transistors by hand. Engineers describe behaviour in a hardware language, and software tools turn it into a layout, checked at every step. Follow one small circuit, a 4-bit counter, down the flow.

Stage 7 of 8

### Is it fast enough?

Static timing analysis checks that every signal arrives before the next clock tick, at every voltage and temperature corner.

STA reports setup/hold slack; physical verification runs DRC (design rules) and LVS (layout vs schematic). Negative slack must be fixed.

```
Path: q0_reg/CK -> q3_reg/D
  data arrival    0.42 ns
  required time   1.93 ns
  slack (MET)    +1.51 ns
DRC: clean   LVS: match   IR drop: 2.1 %
```

## Why lower voltage means longer battery life

Every time a transistor switches it charges a tiny capacitor. The power used is P = α·C·V²·f: activity × capacitance × voltage squared × clock frequency. Because voltage is squared, lowering it is the strongest lever chip designers have.

Activity α (fraction switching each cycle) 0.15

Switched capacitance C 2.0 nF

Supply voltage V 0.80 V

Clock frequency f 2.0 GHz

Processor power **384 mW**

Phone battery lasts **19.6 h**

Assumes a 5,000 mAh, 3.85 V battery (19.3 Wh) and 0.6 W for the screen, radio and the rest of the phone.

P = 0.15 × 2.0 nF × (0.80 V)² × 2.0 GHz = 0.384 W. Halving V cuts dynamic power to ¼; dynamic voltage and frequency scaling (DVFS) lowers V and f together when load is light. Leakage power, not modelled here, grows as threshold voltage falls.

## India is building the whole chain, and it needs engineers

A chip passes through design, fabrication and packaging. India has long been strong in design; under the India Semiconductor Mission it is now adding fabs and assembly plants.

**Design** Thousands of engineers in Bengaluru, Hyderabad, Noida and Pune design chips for companies worldwide.

**Fabrication** A Tata Electronics and PSMC fab at Dholera, Gujarat, and compound-semiconductor fabs are under construction.

**Assembly & test** Micron, Kaynes and CG Semi units at Sanand, Gujarat are in commercial production; more plants are coming in Uttar Pradesh, Odisha, Rajasthan and elsewhere.

**Scale** About a dozen approved projects with roughly US$17 billion of investment (mid-2026).

### What VLSI engineers do

**RTL design** Write Verilog / SystemVerilog for processors and accelerators

**Verification** Prove the design works: testbenches, UVM, coverage

**Physical design** Floorplan, place, route and close timing

**Analog & mixed signal** Amplifiers, data converters, PLLs, power management

**DFT & test** Make chips testable and screen faulty ones

**Process & device** Run the fab: lithography, etch, yield

**Subjects to enjoy now:** physics (electricity, semiconductors), mathematics (Boolean algebra, calculus) and programming.

## Quick quiz

Question 1 of 8 · score 0

### What does VLSI stand for?

Pick an answer first.

VLSI in everyday life · an interactive explainer for open-house visitors and first-year B.Tech VLSI Design & Technology students. Figures are rounded public values; the circuit models are simplified for teaching.