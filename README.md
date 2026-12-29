# CMOS complex gate: schematic to DRC/LVS-clean layout

Full-custom layout of a 4-input static CMOS complex gate, drawn at transistor level in Cadence Virtuoso and checked with Calibre. Assignment 1 of ECE418s ASIC Design and Automation, Ain Shams University, Fall 2026.

**Function:** `OUT = NOT( D + A·(B + C) )`

| Check | Result |
|---|---|
| Calibre DRC | 0 results |
| Calibre LVS | CORRECT: 7/7 ports, 10/10 nets, 8/8 transistors (4 NMOS, 4 PMOS) |

![Layout](images/layout.jpeg)

## Design

All eight transistors are drawn at W = 200 nm, L = 60 nm.

![Schematic](images/schematic.jpeg)

- **Pull-down network:** D in parallel with (A in series with B ∥ C).
- **Pull-up network:** the dual: D in series with (A ∥ (B in series with C)).

## From schematic to layout

The poly gates are ordered **C, B, A, D**. In this order one unbroken diffusion strip serves the four PMOS devices and another serves the four NMOS devices, so neighbouring transistors share source/drain regions and each input is a single straight poly line. The stick diagram was drawn first to find that order.

![Stick diagram](images/stick-diagram.jpeg)

| Poly column | Input | PMOS (top row) | NMOS (bottom row) |
|---|---|---|---|
| 1 (left) | C | M2 | M6 |
| 2 | B | M4 | M0 |
| 3 | A | M3 | M5 |
| 4 (right) | D | M1 | M7 |

`net19` (PMOS side) and `net17` (NMOS side) are the internal nets routed in metal.

![Layout close-up](images/layout-close-up.jpeg)

## Verification

DRC:

![DRC result](images/drc-result.png)

LVS (layout against source schematic):

![LVS result](images/lvs-result.png)

## Authors

Shared work by Abdelrahman Sherif Medhat and Youssef Medhat Ali.

## Not included

The layout database, process design kit and rule files. The images show our own design and its check results.

## License

No license. All rights reserved by the authors.
