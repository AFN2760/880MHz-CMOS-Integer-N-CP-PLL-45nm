# Design of an 880 MHz CMOS Integer-N Charge-Pump PLL in 45 nm Technology

An analog integrated circuit design project for **EEE 466 (Analog Integrated Circuits Laboratory, January 2026)** at BUET presenting the transistor-level design, simulation, and layout verification of an 880 MHz CMOS integer-N charge-pump phase-locked loop (PLL) in 45 nm CMOS (GPDK045) using Cadence Virtuoso and Spectre.

## Architecture & Framework Components

1. **Phase-Frequency Detector (PFD):** Compares the 55 MHz reference clock (`Vref`) with the divided feedback signal (`Vdiv`) using two D flip-flops, an AND gate, and a dual-inverter reset delay path to eliminate the dead zone (maintaining ~106 ps minimum UP/DOWN pulses down to 0.5 ps phase difference).
2. **Charge Pump (CP):** Single charge-pump topology delivering a nominal 40 µA current using matched current-source/sink mirrors and switching transistors driven by the PFD outputs, maintaining ≤5% UP/DOWN mismatch across $V_{\text{ctrl}} = 0.44\text{--}0.70\text{ V}$.
3. **Passive Loop Filter (LF):** Second-order passive RC network ($R_p = 6.63\text{ k}\Omega$, $C_p = 445\text{ fF}$, $C_2 = 50\text{ fF}$) tuned from an initial MATLAB `fmincon` (SQP) optimization to convert charge-pump current pulses into the VCO control voltage while achieving a 2.82 MHz loop bandwidth and 91.46° phase margin.
4. **Voltage-Controlled Oscillator (VCO):** Nine-stage current-starved ring oscillator providing a 660 MHz–1.10 GHz tuning range, $K_{\text{VCO}} = 809.765\text{ MHz/V}$ at 880 MHz ($V_{\text{ctrl}} \approx 0.613\text{ V}$), and -91.49 dBc/Hz phase noise at 1 MHz offset.
5. **Divide-by-16 Feedback Divider:** Four cascaded true single-phase clock (TSPC) divide-by-2 stages operating at 880 MHz to generate the 55 MHz feedback signal.
6. **Physical Layout & Verification:** Full custom layout occupying $189.85\ \mu\text{m} \times 110.855\ \mu\text{m}$ ($0.02105\text{ mm}^2$) with clean DRC and LVS verification.

## Key Performance Summary

- **Output Frequency:** 880 MHz (from 55 MHz reference, $N = 16$)
- **Supply Voltage / Power:** 1.1 V / 1.75 mW
- **Loop Bandwidth / Phase Margin:** 2.82 MHz / 91.46°
- **Lock Time:** ~2 µs
- **RMS Period Jitter:** 0.1739 ps
- **Reference Spur:** -68.52 dBc
- **VCO Phase Noise (@ 1 MHz offset):** -91.48 dBc/Hz

## References

- B. Razavi, *Design of CMOS Phase-Locked Loops: From Circuit Level to Architecture Level*, Cambridge University Press, 2020.
- M. K. Zulkalnain and Y. C. Wong, "Current mismatch reduction in charge pumps using regulated current stealing-injecting transistors for PLLs," *Indonesian Journal of Electrical Engineering and Computer Science*, vol. 24, no. 1, pp. 61–69, 2021.

## Project Authors (Section G1, Group 02)

- Rejoun Rahi Rad (2106003)
- Abrar Fahim (2106005)
- Md. Yeasir Alif (2106011)
- Al Muktadir Khan (2106012)
```[cite: 55, 58, 59, 61, 63, 65, 66, 70, 77, 79, 81, 82, 88]
