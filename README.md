# USB-C-Li-Ion-Charger-Module
 
> **Status: not working (rev 1)**
>
> Debugging found three faults:
> - A solder bridge shorted the BQ24074's ILIM pin to ground.
> - The ground pour is split into three areas that never connect.
> - The TPS61088 feedback divider is wired wrong: R10 goes from FB to ground, and R11 is in series with the output.
>
> A second revision would join the grounds and rewire the divider.
 
A 2-layer PCB, designed in KiCad, meant to charge a single Li-ion cell from USB-C and boost its voltage to 5.1 V.
 
## Specs
 
| | |
|---|---|
| Input | USB-C, 5 V |
| Battery | 1-cell Li-ion, 3.7 V nominal |
| Charger | TI BQ24074 (linear charger with power-path management) |
| Boost | TI TPS61088 synchronous boost |
| Output | 5.1 V (design target) |
| Board | 2-layer |
 
