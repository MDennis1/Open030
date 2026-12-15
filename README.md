# Open030

**An open-source 68030 accelerator with PDS passthrough for the Macintosh SE/30.**

Developed by [Cowdog Technologies](https://cowdogtech.com).

## Overview

Open030 is an open-source hardware project aimed at developing a modern, reproducible processor accelerator for the Apple Macintosh SE/30, featuring a PDS passthrough for daisy-chaining additional PDS expansion cards.

Inspired by the Interware Booster and Booster 2.0, and motivated by their limited availability, this project aims to provide improved performance while retaining compatibility with existing PDS expansion cards, including the Micron Xceed series (which I have in my own SE/30!).

The goal is to make the hardware designs, programmable logic, documentation, and manufacturing files publicly available to the vintage Macintosh community so anyone can build their own accelerator. :)

## Project Status

**Early Development — Research and Hardware Design**

The project is currently in the research and design phase. No functional prototypes have been produced or validated.

## Design Goals

- Motorola MC68030 processor
- Motorola MC68882 floating-point coprocessor
- Target processor frequency of approximately 47–50 MHz
- 120-pin SE/30 PDS interface
- PDS expansion passthrough
- Micron Xceed graphics card compatibility
- Internal grayscale compatibility
- Compatibility with original SE/30 hardware
- Compatibility with SE/30 Reloaded motherboards
- Installation without permanent chassis modifications
- Affordable and readily available components where practical
- Fully documented and reproducible hardware
- Open-source programmable logic
- KiCad schematic and PCB design files

## Development Roadmap

### Phase 1 — Research

- [ ] Document the SE/30 PDS interface
- [ ] Study existing accelerator architectures
- [ ] Determine mechanical constraints
- [ ] Evaluate programmable logic options
- [ ] Establish bus timing requirements
- [ ] Identify suitable components

### Phase 2 — Hardware Design

- [ ] Design passive PDS passthrough prototype
- [ ] Design processor and FPU circuitry
- [ ] Design clock generation circuitry
- [ ] Implement bus arbitration and synchronization
- [ ] Complete PCB layout

### Phase 3 — Prototyping

- [ ] Manufacture initial prototype
- [ ] Validate electrical operation
- [ ] Boot at stock processor frequency
- [ ] Validate accelerated operation
- [ ] Test PDS expansion compatibility
- [ ] Test Micron Xceed and internal grayscale compatibility
- [ ] Verify mechanical fitment
- [ ] Perform stability and performance testing

### Phase 4 — Public Release

- [ ] Publish validated schematics
- [ ] Publish PCB manufacturing files
- [ ] Publish bill of materials
- [ ] Publish programmable logic source
- [ ] Publish assembly and testing documentation
- [ ] Publish benchmarks and compatibility results

## References and Acknowledgments

- [Interware Booster 30 SE50F](https://github.com/ZigZagJoe/Interware-Booster-30-SE50F)
- [Booster 2.0](https://zigzagjoe.com/Booster_2.0.html)
- [Macintosh 68030 PDS Template](https://github.com/ZigZagJoe/Booster-PDS-Template)
- [SE/30 Reloaded](https://github.com/mishimasensei/macse30mlb)

Special thanks to the vintage Macintosh community and the developers, engineers, and enthusiasts who continue to document and preserve these systems.

## Contributing

Contributions, technical discussions, documentation, and hardware research are welcome!

Please use GitHub Issues to report findings, propose improvements, or discuss design considerations.

## License

The intended hardware license is CERN-OHL-S-2.0. Formal licensing will be established as development progresses.

## Disclaimer

Open030 is an independent, experimental hardware project. It is not affiliated with Apple, Interware, or the developers of Booster 2.0.

Hardware compatibility and performance have not yet been validated.

---

**Cowdog Technologies**

[www.cowdogtech.com](https://cowdogtech.com)
