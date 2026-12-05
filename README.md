# 4-Bit Arithmetic Logic Unit (ALU)

![Tiny Tapeout](https://img.shields.io/badge/Tiny%20Tapeout-GF180MCU-blue)
![Verilog](https://img.shields.io/badge/HDL-Verilog-green)
![Design](https://img.shields.io/badge/Design-Digital%20ASIC-orange)

![](../../workflows/gds/badge.svg) ![](../../workflows/docs/badge.svg) ![](../../workflows/test/badge.svg) ![](../../workflows/fpga/badge.svg)

## Overview

This project implements a **4-bit Arithmetic Logic Unit (ALU)** using Verilog HDL, targeting the Tiny Tapeout platform and the **GF180MCU** open-source semiconductor process.

The ALU is a compact digital circuit designed to perform arithmetic and logical operations on two 4-bit input operands. It uses combinational logic to select and execute operations according to a control signal, producing a 4-bit result.

The design focuses on demonstrating fundamental digital design concepts, including arithmetic circuits, Boolean logic, combinational datapaths, and hardware description using Verilog.

## Key Features

- **4-bit datapath:** Processes two 4-bit operands.
- **Arithmetic operations:** Supports basic binary arithmetic.
- **Logical operations:** Implements fundamental bitwise logic functions.
- **Operation selection:** Uses control inputs to select the desired function.
- **Verilog implementation:** Designed using synthesizable Verilog HDL.
- **ASIC-ready design:** Prepared for the Tiny Tapeout fabrication flow.

## Architecture

The ALU receives two 4-bit operands and a control signal that determines which operation is executed.

### Block Diagram

```text
       A[3:0]          B[3:0]
          |               |
          v               v
     +-----------------------+
     |                       |
     |     4-BIT ALU         |
     |                       |
     |  Arithmetic Unit      |
     |  Logic Unit            |
     |  Operation Selector   |
     |                       |
     +-----------------------+
                |
                v
           RESULT[3:0]
```

### Operations

The ALU is designed around arithmetic and logical functions.

The exact operation encoding is defined by the Verilog implementation.

| Category | Operation |
|---|---|
| Arithmetic | Addition |
| Arithmetic | Subtraction |
| Logic | AND |
| Logic | OR |
| Logic | XOR |
| Logic | NOT |

*Note: The supported operations and their control encodings should match the final implementation in `src/project.v`.*

## Hardware Interface

The design follows the Tiny Tapeout interface convention.

| Signal | Width | Description |
|---|---:|---|
| `ui_in` | 8 bits | Input signals |
| `uo_out` | 8 bits | Output signals |
| `uio_in` | 8 bits | Bidirectional input signals |
| `uio_out` | 8 bits | Bidirectional output signals |
| `uio_oe` | 8 bits | Bidirectional output enable |
| `ena` | 1 bit | Design enable |
| `clk` | 1 bit | Clock input |
| `rst_n` | 1 bit | Active-low reset |

The internal signal mapping determines how the operands, operation selector, and ALU result are connected to the Tiny Tapeout interface.

## Project Structure

```text
.
├── src/
│   └── project.v          # Main Verilog design
├── test/
│   └── test.py            # Automated testbench
├── docs/
│   └── info.md            # Project documentation
├── info.yaml              # Tiny Tapeout configuration
└── README.md              # Project overview
```

## Verification and Testing

The design can be verified through simulation using the Tiny Tapeout testbench environment.

The verification process includes:

- Testing each arithmetic operation.
- Testing each logical operation.
- Checking the output for different operand combinations.
- Verifying operation selection through control signals.
- Checking reset and enable behavior where applicable.

To run the tests locally:

```bash
cd test
make
```

Refer to [test/README.md](test/README.md) for the complete testing instructions.

## ASIC Implementation

The project targets the **GF180MCU** open-source process through Tiny Tapeout.

The physical implementation flow uses LibreLane to transform the Verilog design into the final ASIC layout.

The main implementation stages include:

1. RTL design using Verilog.
2. Functional simulation and verification.
3. Logic synthesis.
4. Floorplanning and placement.
5. Clock and routing stages, as applicable.
6. Design Rule Check (DRC).
7. Layout generation (GDS).

## Tools and Technologies

- **Verilog HDL:** Hardware description language.
- **Tiny Tapeout:** ASIC fabrication platform.
- **GF180MCU:** Open-source 180 nm process technology.
- **LibreLane:** RTL-to-GDS implementation flow.
- **Icarus Verilog / Verilator:** Digital simulation.
- **GTKWave:** Waveform visualization.

## Resources

- [Tiny Tapeout Documentation](https://tinytapeout.com/)
- [GF180MCU PDK](https://github.com/google/gf180mcu-pdk)
- [LibreLane Documentation](https://librelane.readthedocs.io/)
- [Tiny Tapeout Digital Design Lessons](https://tinytapeout.com/digital_design/)
- [Tiny Tapeout FAQ](https://tinytapeout.com/faq/)
- [Tiny Tapeout Community](https://tinytapeout.com/discord)

## Author

**Erik Paucar**

Digital Design | Verilog HDL | ASIC Development

---

**Project:** 4-Bit Arithmetic Logic Unit (ALU)  
**Platform:** Tiny Tapeout  
**Technology:** GF180MCU  
**Language:** Verilog HDL
