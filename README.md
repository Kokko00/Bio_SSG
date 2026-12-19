# Bio-SSG: Open-Source Synthesizable Sinusoidal-Signal Generator for Bio-Impedance

![](https://img.shields.io/badge/Tiny%20Tapeout-ttsky26b-blue) ![](https://img.shields.io/badge/PDK-SKY130-green) ![](https://img.shields.io/badge/status-awaiting%20silicon-orange)

Bio-SSG (`tt_um_Bio_SSG_`) is a 20 kHz sinusoidal-signal generator for bio-impedance excitation. The whole signal chain, analog blocks included, is built only from standard cells of the SkyWater SKY130 digital library (`sky130_fd_sc_hd`). No custom analog layout was drawn. The design was implemented with open-source tools and fabricated through [Tiny Tapeout](https://tinytapeout.com) on the **ttsky26b** shuttle.

**Institution:** Universidad Autónoma de Baja California (UABC)
**Designed by:** Abel Soto Rodríguez and Álvaro Soto Rentería
**Supervised by:** José Luis Valtierra Sánchez de la Vega

---

## Architecture

![Bio-SSG block diagram](docs/block_diagram.png)

| Block | Implementation |
|---|---|
| Direct digital synthesizer (DDS) | 7-bit phase counter and a 128 × 9-bit sine look-up table. A 2.56 MHz clock gives a 20 kHz output (128 samples per period). Written in RTL Verilog and implemented with OpenLane. |
| Level-shifting buffer bank | `bufbuf_8` / `bufinv_8` cells supplied from a separate DAC supply, `V_DD,DAC`. |
| DAC | Pseudo-differential segmented inverter DAC: 5-bit unary part (`inv_16` cells) and 4-bit binary part (`inv_1/2/4/8`). |
| Reconstruction filter | 2nd-order gm-C Butterworth low-pass filter built from Nauta transconductors made of `inv_1` cells, with MIM capacitors C1 ≈ 1 pF and C2 ≈ 2 pF. |
| Output buffers | Two unity-gain buffers based on the digital OTA of Della Sala et al. (2022), each driving an on-chip 2 pF MIM load capacitor. |

The analog blocks are described as structural Verilog netlists of standard cells. They skip synthesis and are only placed and routed with OpenROAD. The DDS, DAC and filter/buffer macros were then merged and connected in KLayout and Magic. The DAC has its own supply so that its output swing can be tuned independently of the core supply.

---

## Pinout

### Analog pins

| Pin | Signal | Description |
|---|---|---|
| `ua[0]` | `V_DD,DAC` | DAC / level-shifter supply (external, tunable) |
| `ua[1]` | `V_AGND` | Analog ground / reference of the output buffers |
| `ua[2]` | `V_CM` | Common-mode voltage of the DAC outputs |
| `ua[3]` | `V_CM` | Common-mode voltage of the DAC outputs |
| `ua[4]` | `V_OUT2` | Output 2 (buffered) |
| `ua[5]` | `V_OUT1` | Output 1 (buffered) |

### Digital pins

| Pin | Description |
|---|---|
| `clk` | DDS clock, 2.56 MHz for a 20 kHz output (f_out = f_clk / 128) |
| `rst_n` | Not used by the design |
| `ui_in`, `uo_out`, `uio_*` | Not used |

The core supply `VDPWR` and ground `VGND` come from the Tiny Tapeout power stripes.

---

## How to test

1. Supply the chip through the Tiny Tapeout demo board as usual (`VDPWR` = 1.8 V).
2. Apply a 2.56 MHz clock on `clk`. The output frequency scales with the clock (f_out = f_clk / 128), so other excitation frequencies can be set from the clock.
3. Apply the common-mode voltage `V_CM` on `ua[2]` and `ua[3]` and the analog ground `V_AGND` on `ua[1]`.
4. Apply the DAC supply `V_DD,DAC` on `ua[0]`. In post-layout simulation, the lowest THD was reached at about 0.65 V (typical corner), 0.75 V (slow corner) and 0.55 V (fast corner). Sweep `V_DD,DAC` around these values on each die to find the lowest-distortion setting.
5. Observe `V_OUT1` (`ua[5]`) and `V_OUT2` (`ua[4]`) on an oscilloscope or spectrum analyzer, either single-ended or as a differential pair.

> Note: the Tiny Tapeout analog pins pass through on-chip analog switches and board parasitics, which load the outputs. See the [Tiny Tapeout analog specifications](https://tinytapeout.com/specs/analog/).

---

## Comparison with layout-automation approaches

Comparison of approaches that lay out analog circuits with digital place-and-route tools.

| | Stas et al. (2016) | Wei and Murmann (2021) | Zhou et al. (2025) | Huang et al. (2026) | Oh and Theogarajan (2026) | **This work** |
|---|---|---|---|---|---|---|
| Analog cells | Custom transistor, MIM and poly-resistor cells | Custom transistor stem cells | Custom abuttable device cells (Acells) | Custom matched macros of Acells | Custom circuit-level (CLAS) and stem cells | Unmodified foundry digital cells |
| Target application | General-purpose analog blocks | n.a. | General-purpose AMS blocks | General-purpose AMS blocks | Clocking, references, probabilistic computing | Biomedical (bio-impedance excitation) |
| Scope | Circuit blocks | Circuit blocks<sup>a</sup> | Circuit blocks | Circuit blocks | System level | System level |
| Process | 28 nm FDSOI | n.a. | 28 nm, 65 nm | 28 nm | 180 nm, 65 nm | 130 nm |
| Place-and-route tool | Cadence Encounter | n.a. | Not named | Commercial, not named | Cadence Innovus | OpenLane, OpenROAD |
| Open-source PDK and tools | No | n.a. | No | No | No | Yes |
| Verified on silicon | No | Yes<sup>a</sup> | No | Yes | Yes | Fabricated (ttsky26b) |

<sup>a</sup> As classified by Oh and Theogarajan (2026).

---

## Tools

- **PDK:** SkyWater SKY130 (`sky130A`, `sky130_fd_sc_hd`), via open_pdks
- **Digital implementation (DDS):** OpenLane (Yosys, OpenROAD)
- **Analog place-and-route:** OpenROAD
- **Layout assembly and verification:** KLayout, Magic (DRC, extraction), Netgen (LVS)
- **Simulation:** ngspice

---

## Status

Fabricated on the **ttsky26b** shuttle.

## References

- F. Stas, G. de Streel, D. Bol, "Sizing and layout integrated optimizer for 28nm analog circuits using digital PnR tools," *Proc. IEEE NEWCAS*, 2016, pp. 1–4.
- P.-H. Wei, B. Murmann, "Analog and mixed-signal layout automation using digital place-and-route tools," *IEEE Trans. VLSI Syst.*, vol. 29, no. 11, pp. 1838–1849, 2021, doi:10.1109/TVLSI.2021.3105028.
- T. Zhou et al., "Abuttable analog cell library and automatic AMS layout," *Proc. ISPD '25*, 2025, pp. 191–199, doi:10.1145/3698364.3705352.
- L. Huang et al., "Automated recognition and generation of abuttable macros for analog layout," *IEEE Trans. Comput.-Aided Des. Integr. Circuits Syst.*, 2026, doi:10.1109/TCAD.2026.3755984.
- W. Oh, L. Theogarajan, "AMS layout automation using circuit-level analog standard cells and self-biasing techniques in digital PnR tools," *Proc. DAC '26*, 2026, doi:10.1145/3770743.3803972.
- R. Della Sala, F. Centurelli, G. Scotti, "A novel differential to single-ended converter for ultra-low-voltage inverter-based OTAs," *IEEE Access*, vol. 10, pp. 98179–98190, 2022, doi:10.1109/ACCESS.2022.3206014.
- B. Nauta, "A CMOS transconductance-C filter technique for very high frequencies," *IEEE J. Solid-State Circuits*, vol. 27, no. 2, pp. 142–153, 1992.
- Tiny Tapeout analog specifications: https://tinytapeout.com/specs/analog/

## Acknowledgements

We thank the Tiny Tapeout project for providing access to fabrication, and the developers of the open-source EDA tools and of the SKY130 PDK.
