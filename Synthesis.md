# FPGA Synthesis

One of tenyr's goals is to be [synthesisable](http://en.wikipedia.org/wiki/Logic_synthesis) on a reasonably-sized [FPGA](http://en.wikipedia.org/wiki/Field-programmable_gate_array). The concept has been proven with the [Verilog](http://en.wikipedia.org/wiki/Verilog) implementation found in the [`hw/`](https://github.com/kulp/tenyr/tree/develop/hw) directory, using the [Xilinx](http://www.xilinx.com/) XC6SLX16 FPGA found on the [Digilent Nexys3](http://www.digilentinc.com/nexys3/) development board. The current implementation is an unpipelined, multi-cycle design at eight clocks per instruction, clocked at 80MHz (for a throughput of 10 MIPS). The design can be run up to about 83MHz (limited by the speed of the 32x32-bit multiplier) in my FPGA. Future revisions to tenyr will pursue more sophisticated microarchitectures to avoid limiting the clock speed by a single operation -- the current version of tenyr is intended to be as simple and regular as possible.

The basis of the Verilog implementation is found in [`hw/verilog/`](https://github.com/kulp/tenyr/tree/develop/hw/verilog) ; there are directories with code specific to :

* [Icarus Verilog](http://iverilog.icarus.com/) simulation --- [`hw/icarus/`](https://github.com/kulp/tenyr/tree/develop/hw/icarus)
* [Xilinx ISE](http://www.xilinx.com/products/design-tools/ise-design-suite/ise-webpack.html) synthesis (tested) --- [`hw/xilinx/`](https://github.com/kulp/tenyr/tree/develop/hw/xilinx)
* [Altera Quartus II](http://www.altera.com/products/software/quartus-ii/web-edition/qts-we-index.html) synthesis (untested) --- [`hw/quartus/`](https://github.com/kulp/tenyr/tree/develop/hw/quartus)
* Lattice synthesis (untested) --- [`hw/lattice/`](https://github.com/kulp/tenyr/tree/develop/hw/lattice)
* [VPI](http://en.wikipedia.org/wiki/Verilog_Procedural_Interface) --- [`hw/vpi/`](https://github.com/kulp/tenyr/tree/develop/hw/vpi)