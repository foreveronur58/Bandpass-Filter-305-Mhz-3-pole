# 305 MHz 3-Pole LC Bandpass Filter (LTspice, KiCad, ANSYS HFSS)

Capacitively coupled, 3-resonator lumped LC bandpass filter, 50 Ω in/out.
Designed in LTspice, laid out on a 2-layer FR4 PCB in KiCad, and simulated in ANSYS HFSS.

**Status:** simulation and PCB design only. The board has **not** been fabricated or measured.

## Circuit

Series path: `J1 → C1 → node1 → C2 → node2 → C3 → node3 → C4 → R1 (50 Ω)`.
Each node has a parallel L‖C resonator to GND.

| Ref | Value | Part number |
|---|---|---|
| L1, L2, L3 | 33 nH | Murata LQW18AN33NG00D |
| C1, C4 | 3 pF | Murata GRM1885C1H3R0BZ01D |
| C2, C3 | 0.75 pF | Yageo CC0603BRNPO9BNR75 |
| C5, C7 | 4.7 pF | Vishay VJ0603A4R7BXACW1BC |
| C6 | 6.7 pF | Murata GRM1886T1H6R7DD01D |
| R1 | 50 Ω | Vishay RCP0603W50R0GEB |
| J1 | SMA edge mount | Samtec SMA-J-P-H-ST-EM1 |

All passives are 0603 (inch) / 1608 (metric). Starting values were hand-calculated
(resonator 33 nH with ~8.25 pF total, coupling ~0.75 pF for ~10 % fractional bandwidth)
and are initial estimates, not an optimized design.

## Results

| | LTspice (ideal) | HFSS (EM + ideal lumped RLC) |
|---|---|---|
| Lower -3 dB | ~288 MHz | ~271 MHz |
| Upper -3 dB | ~329 MHz | ~311 MHz |
| Center | ~309 MHz | ~291 MHz |
| Bandwidth | ~41 MHz | ~39 MHz |

- LTspice values were read with cursors on the `I(R1)` curve (proportional to S21 with 50 Ω source and load).
- HFSS S21 peak: -0.28 dB at 300.6 MHz. Markers: 271.25 MHz (-2.94 dB), 310.63 MHz (-3.22 dB).
- HFSS S11: deepest null -36.15 dB at 302.5 MHz. Three nulls inside the band (~278, ~286, ~302 MHz), typical for a 3-pole response. Between them S11 rises to roughly -13 dB (read by eye).
- The LTspice center (~309 MHz) is already ~4 MHz above the 305 MHz target, so the starting values are not perfectly centered.
- In HFSS the whole response is shifted down by ~18 MHz while the bandwidth stays almost the same. Likely cause: pad, trace and via capacitance adding to the resonators. This is a hypothesis and was not isolated.

![HFSS S21](hfss/305Mhz%20S21%20ANSYS.jpg)
![HFSS S11](hfss/305Mhz%20S11%20ANSYS.jpg)

## Debugging note: double peak and S11 anomaly

The first HFSS run showed a distorted response: S21 with two peaks (~285 MHz at about -5 dB and ~340 MHz near 0 dB,
dipping to about -11 dB in between), and S11 close to 0 dB almost everywhere with a single null near 340 MHz.
Cause: the middle resonator capacitor **C6 was entered as 4.7 pF instead of 6.7 pF** in the Lumped RLC boundary.
After correcting it, the response became the expected flat bandpass. Keeping the "before" plot in the repo as a reminder to check every lumped value.

## HFSS setup

1. Exported the PCB from KiCad as STEP and imported it into HFSS (Terminal Network solution).
2. Deleted the 3D bodies of all components and of the SMA connector. Components are replaced by lumped elements.
3. Materials: PCB solid = `FR4_epoxy`, copper = `copper`.
   Board size ≈ 19.6 × 15.3 mm. FR4 solid is 1.51 mm thick plus ~0.04 mm copper per side (≈1.6 mm total).
4. Air box: `Region` (vacuum) with 30 mm padding on all sides, radiation boundary (`Rad1`) on it.
   30 mm is much smaller than a quarter wavelength at 305 MHz (~245 mm), chosen for solve size; the region size was not swept.
5. Ports: two 50 Ω lumped ports on vertical sheets (about 0.77 mm wide, 1.59 mm tall), from the top of the signal pad down to the bottom copper plane.
   - Port 1 at the input pad (where the SMA center pin connected).
   - Port 2 at the R1 signal pad. R1 is not modeled, the port acts as the 50 Ω load.
6. Components: one horizontal sheet in each pad gap with a `Lumped RLC` boundary (parallel type, single element each):
   C1 3 pF, C2 0.75 pF, C3 0.75 pF, C4 3 pF, C5 4.7 pF, C6 6.7 pF, C7 4.7 pF, L1-L3 33 nH. Component Q and ESR are not included.
7. Solution setup at 305 MHz, interpolating sweep 200-450 MHz.

## Known limitations

- Board is not fabricated or measured. No measured data exists.
- SMA connector is not modeled in HFSS. Connector effects are missing.
- Lumped elements are ideal (lossless), so insertion loss is not realistic. Real inductors will lower the peak by a few dB.
- The bottom copper Z position was assumed (-0.04 to 0 mm) when sizing the port sheets and was not verified by measurement.
- R1: footprint is the standard `R_0603_1608Metric`, while the Vishay RCP0603W part has wide terminals. Land pattern compatibility needs checking.
- C6 (GRM1886T1H6R7DD01D) has ±0.5 pF tolerance and its dielectric was not confirmed as C0G. This matters for the middle resonator.
- Part identification in HFSS (which pad pair is which component) was inferred from position.
- Region size and mesh settings were not studied for convergence.

## Repository layout

- `LTSpiece/` LTspice schematic
- `Kicad/` schematic and PCB
- `hfss/` HFSS project and plots
- `BOM.csv` bill of materials

## Next steps

Add inductor Q to LTspice and HFSS, study region/mesh convergence, retune values to center at 305 MHz,
and design a following board with impedance matching to an antenna.
