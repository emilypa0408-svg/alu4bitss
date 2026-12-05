<!---

This file is used to generate your project datasheet. Please fill in the information below and delete any unused
sections.

You can also include images in this folder and reference them in the markdown. Each image must be less than
512 kb in size, and the combined size of all images must be less than 1 MB.
-->

## How it works

This project implements a 4-bit Arithmetic Logic Unit (ALU) using Verilog HDL.

The ALU receives two 4-bit operands (A and B) and a control signal to select the arithmetic or logical operation. The result is a 4-bit output.

The Tiny Tapeout interface uses the following ports:

ui_in[7:0]: General-purpose input signals. Used to provide the operands and operation selection.

uo_out[7:0]: General-purpose output signals. Used to display the ALU result and status flags, if implemented.

uio_in[7:0]: Bidirectional input signals.

uio_out[7:0]: Bidirectional output signals.

uio_oe[7:0]: Configures the direction of the bidirectional pins (1 = output, 0 = input).

ena: Enables the design.

clk: Clock input.

rst_n: Active-low reset.

The internal logic processes the inputs and generates the corresponding ALU result.

How to test

The project can be tested using the Tiny Tapeout simulation environment.

Apply the two 4-bit operands through the input ports.

Set the control signal to select the desired operation.

Check the output ports to verify the ALU result.

Repeat with different operands and operations.

The testbench verifies the functionality of the arithmetic and logical operations.

External hardware

No external hardware is required. The ALU is a standalone digital circuit that operates through the Tiny Tapeout input and output pins.
