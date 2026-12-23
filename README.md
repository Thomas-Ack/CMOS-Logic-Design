# CMOS Logic Circuits

A collection of digital logic gates and circuits built from CMOS transistors and simulated in LTspice. This project started with a simple question: **how do individual transistors work together to perform the logic operations we use in digital circuits?**

Starting with basic gates and working up to a multiplexer, half adder, and D latch, each circuit explores how PMOS and NMOS transistors can be combined to process or store digital information.

## Project overview

| Category | Circuits | What they demonstrate |
| --- | --- | --- |
| Logic gates | NOT, NAND, NOR, AND, OR, XOR, XNOR | Building Boolean operations from transistors |
| Combinational circuits | Half adder, 4-to-1 multiplexer | Combining logic to perform arithmetic and select data |
| Sequential circuit | D latch | Storing a single bit using feedback |

The schematics use a **5 V supply**, with approximately **0 V for logic 0** and **5 V for logic 1**. Four-terminal NMOS and PMOS symbols make their body connections visible: NMOS bodies connect to ground and PMOS bodies connect to VDD in these designs.

## 1. CMOS logic gates

The starting point for the project is the relationship between the **pull-up network** and the **pull-down network**. In standard static CMOS gates, PMOS transistors form a path from VDD to the output, while NMOS transistors form a path from the output to ground. The arrangement of these transistors determines the gate's logic.

### NOT gate (inverter)

The inverter uses one PMOS and one NMOS transistor. When the input is low, the PMOS pulls the output high; when the input is high, the NMOS pulls it low. This circuit also appears throughout the project wherever an inverted signal is needed.

![CMOS NOT gate schematic](Logic-Gates/CMOS-NOT/Gate-NOT.png)

### NAND and NOR gates

The two-input NAND gate uses PMOS transistors in parallel and NMOS transistors in series. Its output goes low only when both inputs are high.

![CMOS NAND gate schematic](Logic-Gates/CMOS-NAND/Gate-NAND.png)

The NOR gate reverses the arrangement: PMOS transistors are in series and NMOS transistors are in parallel. Its output is high only when both inputs are low.

![CMOS NOR gate schematic](Logic-Gates/CMOS-NOR/Gate-NOR.png)

### Building the remaining gates

The AND and OR gates build on the earlier designs: an AND gate combines a NAND gate with an inverter, and an OR gate combines a NOR gate with an inverter. The XOR and XNOR gates use complementary inputs and transistor networks to determine whether the two inputs differ or match.

![CMOS XOR gate schematic](Logic-Gates/CMOS-XOR/Gate-XOR.png)

<details>
<summary>View the other logic gate schematics</summary>

**AND gate**

![CMOS AND gate schematic](Logic-Gates/CMOS-AND/Gate-AND.png)

**OR gate**

![CMOS OR gate schematic](Logic-Gates/CMOS-OR/Gate-OR.png)

**XNOR gate**

![CMOS XNOR gate schematic](Logic-Gates/CMOS-XNOR/Gate-XNOR.png)

</details>

## 2. Combinational circuits

A combinational circuit's outputs depend on its current inputs. These two circuits put the logic explored above to work.

### Half adder

The half adder adds two single-bit inputs, `A` and `B`. An XOR network produces the **sum**, and an AND network produces the **carry**.

| A | B | Sum | Carry |
| --- | --- | --- | --- |
| 0 | 0 | 0 | 0 |
| 0 | 1 | 1 | 0 |
| 1 | 0 | 1 | 0 |
| 1 | 1 | 0 | 1 |

![CMOS half adder schematic](Combinational-Circuits/Half-Adder/Circuit-Half-Adder.png)

### 4-to-1 multiplexer

The multiplexer selects one of four data inputs, `D0`–`D3`, using two select signals, `S1` and `S0`. Its design uses **CMOS transmission gates**: parallel NMOS and PMOS transistors controlled by complementary signals. Together, they allow the selected input's low or high voltage to pass to the output.

The circuit uses two stages of transmission gates. The first stage selects within each input pair, and the second selects which pair reaches the output.

| S1 | S0 | Selected input |
| --- | --- | --- |
| 0 | 0 | D0 |
| 0 | 1 | D1 |
| 1 | 0 | D2 |
| 1 | 1 | D3 |

![CMOS 4-to-1 multiplexer schematic](Combinational-Circuits/4-to-1-MUX/Circuit-MUX-4-1.png)

## 3. Sequential circuit: D latch

Unlike the combinational circuits above, a D latch can **hold a previous value**. This design uses transmission gates, two inverters, and a feedback path to store one bit.

- When **CLK is high**, the input transmission gate is on and `Q` follows `D`.
- When **CLK is low**, the input gate turns off and the feedback gate turns on, maintaining the previously stored value.

The two inverters restore the stored signal around the feedback loop. A separate inverter generates the complementary clock signal used to control the transmission gates.

![CMOS D latch schematic](Sequential-Circuits/D-Latch/Circuit-D-Latch.png)

A transient simulation shows the latch in action: `Q` follows changes to `D` while the clock is high and holds its value while the clock is low.

![D latch transient simulation showing clock, input, and output](Sequential-Circuits/D-Latch/Simulation-D-Latch.png)

## Opening and simulating the circuits

1. Install [LTspice](https://www.analog.com/en/resources/design-tools-and-calculators/ltspice-simulator.html).
2. Download or clone this repository and open a circuit's `.asc` file in LTspice.
3. For the logic gates and combinational circuits, use the schematic's simulation settings to check the input combinations and output voltages. A DC operating-point (`.op`) analysis can be used for fixed input values.
4. For the D latch, run a **transient (`.tran`) analysis** and plot `CLK`, `D`, and `Q` to see how the circuit responds over time.



## What I learned

This project helped me connect the digital logic I had worked with at the gate level to the transistor circuits underneath. In particular, it gave me practice with:

- Designing complementary PMOS pull-up and NMOS pull-down networks.
- Using transmission gates to select and route signals.
- Building feedback into a circuit to hold a logic state.
- Testing logic behavior and reading voltage waveforms in LTspice.

The circuits use **generic LTspice transistor models** to demonstrate how the logic works. They are educational simulations rather than predictions of a particular manufactured chip's timing, power, or physical layout.
