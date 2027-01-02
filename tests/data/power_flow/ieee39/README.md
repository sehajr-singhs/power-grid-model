<!--
SPDX-FileCopyrightText: Contributors to the Power Grid Model project <powergridmodel@lfenergy.org>

SPDX-License-Identifier: MPL-2.0
-->

# Validation case: IEEE 39-bus (New England) system

This validation case models the public IEEE 39-bus (New England) power-flow test system as a symmetrical
Newton-Raphson power-flow case for Power Grid Model (PGM).

## Source and scope

The source data are the MATPOWER case `case39.m`, the 10-machine New England system as given by Bills et al. (1970)
and Pai, *Energy Function Analysis for Power System Stability* (1989), with the modifications listed in the case file.

- MATPOWER case file: https://github.com/MATPOWER/matpower/blob/master/data/case39.m
- System base power: 100 MVA

The case has 39 buses, 46 branches (34 lines and 12 transformers, 11 of them with an off-nominal ratio, no phase
shifters), 21 loads, 9 voltage-controlled generators, no fixed shunts and one slack bus (bus 31).
The expected output validates bus voltage magnitude and angle.

## Conversion to PGM

The conversion follows the [IEEE 14-bus case](../ieee14/README.md), the [IEEE 57-bus case](../ieee57/README.md) and
the [IEEE 118-bus case](../ieee118/README.md): all nodes have a nominal voltage of 100 kV, which gives an impedance
base of 100 ohm on the 100 MVA system base.
All 46 branches, lines and transformers, are represented by `generic_branch`, with the off-nominal transformer ratio
in `generic_branch.k` (`k = 1` for lines) and the total branch charging susceptance in `generic_branch.b1`.
PQ demands are represented by `sym_load`.
The 9 generators outside the slack bus are represented by `sym_gen` together with active `voltage_regulator`
components at the generator voltage setpoint, so that Newton-Raphson treats those buses as PV nodes.
Reactive power limits of the generators are not modelled, as in a MATPOWER power flow without `pf.enforce_q_lims`.
The slack generator at bus 31 is represented by a stiff `source` (`sk = 1e40` VA) with `u_ref = 0.982`.

Node ids are the MATPOWER bus numbers.
Lines have ids 10001 to 10034 and transformers 11001 to 11012, each numbered in MATPOWER branch order.
The other components have ids offset by 20000 (loads), 30000 (generators), 40000 (voltage regulators) and 60000
(source), plus the bus number.

## Expected output

The expected output is the Newton-Raphson power flow solution of `case39` from a flat start, without reactive power
limits, with voltage angles relative to the slack bus, which is at angle 0 in PGM.
It was computed with an independent polar Newton-Raphson power flow in NumPy on the bus admittance matrix built from
the MATPOWER branch model, solved to a power mismatch below 1e-12 p.u. (this case reaches the floating-point floor
just above 1e-13 p.u.).
pandapower 3.3.2, converting the same MATPOWER data with its own converter (`from_ppc`) and solving with
Newton-Raphson without reactive power limits, reproduces this solution within 6e-13 p.u. in magnitude and 2.2e-12 rad
in angle at its default 1e-10 MVA tolerance.

Unlike `case57.m`, the voltages stored in `case39.m` already are the no-limit solution: they agree with the expected
output within 4.8e-8 p.u. in magnitude and 5.0e-7 degrees in angle.
Without reactive power limits, the generator at bus 37 absorbs 1.4 Mvar, slightly below its lower limit of 0 Mvar;
all other generators stay within their reactive power limits.

From the default linear start, PGM converges in 7 iterations on this case at the 1e-8 tolerance in `params.json`.
