<!---

This file is used to generate your project datasheet. Please fill in the information below and delete any unused
sections.

You can also include images in this folder and reference them in the markdown. Each image must be less than
512 kb in size, and the combined size of all images must be less than 1 MB.
-->

## How it works

This project implements a two-class mixed-signal classifier built from Gaussian bump circuits.

A 4-bit code on `ui[0:3]` drives a PMOS current-steering DAC, which produces a complementary voltage pair `Vdac0`/`Vdac1`. Each output feeds a cascade of two Delbrück bump circuits, whose output current peaks when the input approaches the reference. Class 0 is referenced to the external pin `Vr`, making the decision boundary user-adjustable; class 1 is referenced to `Vref4`, generated internally by a diode-connected PMOS ladder. NMOS current conveyors pass both class currents to a PMOS winner-take-all, and each of its outputs develops a voltage across an on-chip poly load resistor. A master bias comes from `ref_gen_tt`, gated by `En`, which is routed to the harness `ena` signal.

The datapath is entirely DC and requires no clock. The tile runs from VDPWR at 1.8 V (`uses_3v3: false`) and has no digital outputs, so all results appear on the analog pins: `ua[0]` (PCB pin W) is the `Vr` input, `ua[1]` (PCB pin T) is `Iout0` for class 0, and `ua[2]` (PCB pin U) is `Iout1` for class 1.

## How to test

Select the project on the mux, then set the mode to `ASIC_RP_CONTROL` so the microcontroller drives the inputs — note that selecting a design resets the mode to `ASIC_MANUAL_INPUTS`, so enable `ui_in` afterwards. Leave all input DIP switches open, both to avoid contention and so the chip ID ROM reads correctly at boot. No clock or reset is needed.

Apply a 4-bit code on `ui[0:3]` and a reference voltage between 0 and 1.8 V on `Vr`, then measure `Iout0` and `Iout1`. The class carrying more current is the decision. Sweeping `Vr` at a fixed code and locating the crossover where the two outputs are equal gives the decision boundary; repeating across all 16 codes maps the transfer characteristic. Keep `Vr` within the 1.8 V core range, as the analog pins connect directly to gate nodes with no protection beyond an ESD diode.

## External hardware

A voltage source for `Vr` — a 10 kΩ trimmer across the 1.8 V rail is sufficient and allows the boundary to be swept by hand. Outputs are best read with a source-measure unit or a picoammeter, since the currents are in the low microamp range; a multimeter on its lowest DC ranges also works, but the output voltages are near its noise floor. Measure at the demoboard analog header. No signal generator or oscilloscope is required for static characterisation.

## Results

Silicon measurements on ttsky25a give pin T at 0.7 mV / 2.4 µA and pin U at 0.9 mV / 3.1 µA. Both values remain fixed across all four tested corners (`Vr` at VSS or VCCD, code `0b0000` or `0b1111`). The board path is verified: `ui[0:3]` swing correctly at the header, the design enables on the mux, and `En` is confirmed routed to `ena` through the full via stack. A fixed but input-independent asymmetry of this kind points to residual device mismatch in the winner-take-all output pair rather than class discrimination.

The confirmed defect is a lost resistor multiplier. Both load resistances were set in the schematic using a fractional SPICE multiplicity factor, which has no geometric realisation, so only the drawn L/W reached silicon. The winner-take-all output resistors are 1000× low (`W=10 L=10 m=0.001` against 1.0 drawn square) and the DAC load resistors are 60× low (`W=1 L=1 m=0.01` against 1.65 drawn squares). Three sources agree: the extracted netlist omits `m`, the layout instantiates a single resistor cell per node with no series chain, and the GDS poly measures 10.0 × 14.3 µm and 1.0 × 5.95 µm including contact heads.

This was visible before tapeout. The netgen report ends with "Circuits match uniquely. Property errors were found." and lists `wta_pmos_tt` among four affected cells, reporting `M circuit1: 1  circuit2: -755914244` — the tool failing to hold `m=0.001` in an integer field. Connectivity matched, so LVS passed overall and the property errors went unheeded.

The likely mechanism, still to be verified against the extracted netlist, is that the undersized DAC load collapses the `Vdac` swing to a few millivolts. A bump input pair needs on the order of 100 mV to respond, so neither the code nor `Vr` can move it, and with both class paths contributing nothing the winner-take-all settles on mismatch alone. For a future revision, resistance should be set by geometry rather than by `m`, and CI should fail on any netgen property error.
