## How it works

This project implements a 4-bit Arithmetic Logic Unit (ALU) using Verilog HDL.

The ALU receives two 4-bit operands (A and B) and a control signal to select the desired arithmetic or logical operation. The result is provided through the output ports.

### Pin description

- `ui_in[7:0]`: Input signals used for operands A, B, and operation selection.
- `uo_out[7:0]`: Output signals containing the ALU result and status flags, if implemented.
- `uio_in[7:0]`: Bidirectional input signals.
- `uio_out[7:0]`: Bidirectional output signals.
- `uio_oe[7:0]`: Controls the direction of bidirectional pins.
- `ena`: Enables the design.
- `clk`: Clock input.
- `rst_n`: Active-low reset.

## How to test

1. Apply two 4-bit operands (A and B) through the input pins.
2. Select the desired operation using the control signals.
3. Read the result from the output pins (`uo_out`).
4. Repeat with different operands and operations to verify the ALU functionality.

The design can be tested using the Tiny Tapeout simulation environment and its automated testbench.

## External hardware

No external hardware is required. The ALU is a standalone digital circuit that uses the Tiny Tapeout input and output pins.
