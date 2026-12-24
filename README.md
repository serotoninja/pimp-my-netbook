
# Pimp My Netbook

> **Obsolescence Is Optional.**
>
> Don't repair the past. Rebuild it for the future.

![Status](https://img.shields.io/badge/status-experimental-orange)
![Platform](https://img.shields.io/badge/platform-ARM-red)
![Hardware](https://img.shields.io/badge/hardware-repurposed-blue)
![Software](https://img.shields.io/badge/software-Linux-green)

## About

**Pimp My Netbook** is an independent hardware exploration project
focused on transforming obsolete netbooks and compact laptops into
modern, custom-built computing devices and cyberdecks.

Rather than restoring outdated computers to their original state,
this project explores how their mechanical components can be
repurposed using modern computing platforms, displays, electronics,
and manufacturing techniques.

The journey is as important as the destination.

## Motivation

Many obsolete laptops still feature perfectly usable components:

- Compact and well-engineered enclosures
- Comfortable keyboards
- Touchpads and pointing devices
- Mechanical hinges
- Structural components
- Display assemblies

While their original computing hardware may no longer meet modern
requirements, their physical design can remain valuable.

Why discard an entire device when only its computing platform
has become obsolete?

Beyond the technical objectives, this project is also a personal
learning journey:

- Expanding my knowledge of hardware and electronics.
- Learning how to solder and developing practical electronics skills.
- Exploring unfamiliar technologies through hands-on experimentation.
- Enjoying the creative process of building something new.

And, perhaps most importantly, because it's a hell of a lot of fun.

## Objectives

- Repurpose existing netbook and laptop enclosures.
- Reverse-engineer proprietary keyboard interfaces.
- Reuse or replace integrated pointing devices.
- Integrate modern ARM-based computing platforms.
- Upgrade displays to modern high-resolution IPS panels.
- Minimize display bezels where mechanically feasible.
- Explore custom RGB keyboard backlighting.
- Develop modular power and battery solutions.
- Design custom mechanical components using CAD and 3D printing.
- Document successful experiments as well as failed approaches.
- Share reproducible solutions with the community.

## Project Status

**Early exploration and hardware acquisition.**

No final hardware architecture or enclosure has been selected yet.
Multiple donor devices will be evaluated before committing to
specific implementations.

## Donor Hardware

### Incoming Devices

| Manufacturer | Model | Color | Status |
| --- | --- | --- | --- |
| ASUS | R209H | Black | Incoming |
| Toshiba | Netbook (TBD) | Orange | Incoming |
| Samsung | NC10 | Black | Incoming |
| ASUS | Eee PC (TBD) | Black | Incoming |

### Hardware Wanted

The following devices are currently being considered as potential
donors for future experiments.

| Manufacturer | Model / Series | Display |
| --- | --- | ---: |
| ASUS | E210 / L210 / R214 / VivoBook 12 | 11.6" |
| ASUS | E203MA / E203NA | 11.6" |
| Lenovo | IdeaPad S130 / 130S / 120S | 11.6" |
| Lenovo | ThinkPad 11e Gen 3 / 4 | 11.6" |
| Lenovo | 100e Gen 1 / 2 / 3 | 11.6" |
| Acer | TravelMate B117 | 11.6" |
| Acer | Aspire One Cloudbook 11 | 11.6" |
| HP | Stream 11-ak | 11.6" |
| Samsung | Chromebook 3 | 11.6" |
| Dell | Latitude 3180 / 3190 | 11.6" |
| Xiaomi | Mi Notebook Air 12.5 | 12.5" |

Defective and incomplete devices are explicitly welcome.

The original processor, motherboard, memory, storage, battery,
and operating system are generally irrelevant to this project.

### Donor Selection Criteria

| Criterion | Target |
| --- | --- |
| Enclosure width | Ideally ≤ 280 mm |
| Maximum enclosure width | Approximately 300 mm |
| Display size | Preferably 10–12.5" |
| Keyboard | Intact and mechanically usable |
| Keyboard layout | German ISO preferred |
| Hinges | Intact and mechanically stable |
| Touchpad | Reusable or replaceable |
| Display bezels | As narrow as possible |
| Device type | Conventional clamshell |
| Original electronics | Optional |
| Reversibility | Not required |
| Target acquisition cost | €30–40 |

These criteria are guidelines rather than strict requirements.
Exceptions may be made for particularly interesting designs.

## Target Architecture

The initial architecture is centered around the Raspberry Pi
Compute Module 5 (CM5), while remaining open to alternative
computing platforms.

```mermaid
flowchart TD
    BAT[Battery] --> PM[Power Management]
    PM --> SBC[Compute Module / SBC]
    PM --> BL[Display Backlight]
    PM --> RGB[Keyboard Backlight]

    SBC --> DISP[Display Panel]
    SBC --> USB[USB Hub]
    SBC --> NET[Wireless Connectivity]
    SBC --> IO[External Interfaces]
    SBC --> AUDIO[Audio]

    USB --> MCU[Keyboard Controller]
    USB --> TP[Touchpad]
    USB --> EXT[USB Peripherals]

    MCU --> KB[Original Keyboard Matrix]
```

This architecture is conceptual and subject to change based on
the available space, electrical interfaces, and donor hardware.

## Target Specifications

| Component | Target |
| --- | --- |
| Computing platform | Raspberry Pi CM5 or alternative ARM platform |
| Operating system | Linux |
| Display | Full HD IPS preferred |
| Display integration | Maximum usable lid area |
| Keyboard | Repurposed original keyboard |
| Keyboard controller | USB HID-compatible microcontroller |
| Keyboard backlight | Custom RGB, where feasible |
| Pointing device | Original touchpad or replacement |
| Touchpad candidate | MNT Reform Capacitive Trackpad |
| Storage | NVMe SSD where supported |
| Connectivity | Wi-Fi, Bluetooth, USB-C |
| Power | Rechargeable battery system |
| Battery capacity | Up to 100 Wh, where feasible |
| Mechanical parts | Custom CAD and 3D-printed components |

These are design goals, not confirmed specifications.

## Research Areas

### Mechanical Engineering

- Enclosure dimensions and internal clearances
- Structural integrity
- Component mounting
- Hinge mechanisms
- Display lid modifications
- Custom bottom covers
- Thermal management
- Cable routing
- 3D-printed replacement parts

### Keyboard Reverse Engineering

- Keyboard matrix identification
- FPC connector identification
- Pinout documentation
- Matrix scanning
- USB HID implementation
- Firmware development
- Keyboard layout mapping
- RGB backlight integration

### Display Integration

- Panel dimensions
- Active display area
- LVDS and eDP interfaces
- HDMI and MIPI DSI alternatives
- Display controller boards
- Backlight control
- Custom display mounting
- Bezel modifications

### Pointing Devices

- Original touchpad identification
- USB, I2C and PS/2 interfaces
- Linux compatibility
- Multitouch support
- Alternative touchpad modules
- Mechanical integration

### Power Management

- Battery configuration
- Battery management systems
- USB-C Power Delivery
- Charging and load sharing
- Voltage regulation
- Power consumption
- Battery runtime
- Thermal and electrical safety


## Tools & Equipment

This section documents the tools, equipment, and software used
throughout the project.

The workshop will evolve alongside my knowledge, practical skills,
and the requirements of individual experiments.

### Mechanical Tools

- Precision screwdriver sets
- Plastic opening tools and spudgers
- Precision tweezers
- Digital caliper
- Side cutters
- Wire strippers
- Precision files
- Rotary tools

### Electronics & Diagnostics

- Digital multimeter
- Logic analyzer
- Oscilloscope
- USB power meter
- USB-to-UART adapters
- PCBite probe holders and PCB holders
- Pogo-pin adapters
- Miniature test hooks
- FPC/FFC breakout boards
- Breadboards and jumper wires
- Laboratory bench power supply

### Soldering & Rework

- Temperature-controlled soldering station
- Hot air rework station
- Solder wire and flux
- Desoldering braid
- PCB holders
- Magnification and inspection tools
- Fume extraction
- ESD protection

### Prototyping Platforms

- Raspberry Pi Compute Module 5
- Raspberry Pi 5
- Raspberry Pi Zero 2 W
- RP2040-based microcontrollers
- RP2350-based microcontrollers
- USB HID development boards

### Manufacturing

- FDM 3D printer
- Engineering-grade filaments
- Threaded heat-set inserts
- Custom fasteners and mounting hardware
- External PCB manufacturing services

### Software

| Tool | Purpose |
| --- | --- |
| FreeCAD | Mechanical design |
| KiCad | PCB design and schematics |
| PrusaSlicer / OrcaSlicer | 3D printing preparation |
| PulseView / sigrok | Signal analysis |
| QMK | Keyboard firmware |
| PlatformIO | Embedded development |
| Python | Automation and hardware testing |
| Git | Version control |
| Mermaid | Technical diagrams |
| Linux | Development and target environment |

### Equipment Inventory

A detailed equipment inventory will be maintained as the project
progresses, including manufacturers, model numbers, specifications,
and practical experiences.

Tools listed in this section represent both existing equipment
and potential future acquisitions.

The goal is not to build the perfect electronics laboratory
before starting, but to grow the workshop organically as new
challenges arise.

## Repository Structure

The following structure is planned and will evolve alongside
the project.

```text
pimp-my-netbook/
├── README.md
├── docs/
│   ├── architecture/
│   ├── research/
│   ├── experiments/
│   └── safety/
├── donors/
│   ├── asus-r209h/
│   ├── asus-eee-pc/
│   ├── samsung-nc10/
│   └── toshiba-netbook/
├── hardware/
│   ├── carrier-boards/
│   ├── keyboards/
│   ├── touchpads/
│   ├── displays/
│   ├── power/
│   └── schematics/
├── firmware/
│   ├── keyboard-controller/
│   └── backlight-controller/
├── software/
├── mechanical/
│   ├── cad/
│   ├── step/
│   └── stl/
├── prototypes/
├── assets/
│   ├── photos/
│   └── diagrams/
└── LICENSE
```

## Documentation

Each donor device should eventually have its own documentation,
including:

- Device identification
- Original specifications
- External and internal dimensions
- Teardown photographs
- Component inventory
- Connector identification
- Verified pinouts
- Keyboard matrix
- Display compatibility
- Mechanical drawings
- Modification requirements
- Experimental results
- Known limitations
- Bill of materials

Verified findings will be clearly distinguished from assumptions,
hypotheses, and untested concepts.

## Roadmap

### Phase 1 — Discovery

- [x] Define project objectives
- [x] Identify potential donor devices
- [x] Acquire initial donor hardware
- [ ] Receive initial donor hardware
- [ ] Document original device configurations
- [ ] Perform systematic teardowns
- [ ] Measure mechanical components
- [ ] Create a donor compatibility matrix

### Phase 2 — Reverse Engineering

- [ ] Identify keyboard interfaces
- [ ] Document keyboard matrices
- [ ] Develop a reusable USB keyboard controller
- [ ] Evaluate original touchpads
- [ ] Evaluate replacement touchpads
- [ ] Identify compatible display panels
- [ ] Investigate RGB backlighting

### Phase 3 — Architecture

- [ ] Select computing platform
- [ ] Evaluate carrier board options
- [ ] Design power architecture
- [ ] Develop thermal management concepts
- [ ] Design internal component mounting
- [ ] Develop custom mechanical components

### Phase 4 — Prototyping

- [ ] Build keyboard prototype
- [ ] Build display prototype
- [ ] Build power management prototype
- [ ] Integrate computing platform
- [ ] Assemble first functional cyberdeck
- [ ] Test stability and usability
- [ ] Measure power consumption and runtime

### Phase 5 — Publication

- [ ] Publish verified pinouts
- [ ] Publish firmware
- [ ] Publish mechanical designs
- [ ] Publish schematics
- [ ] Publish bills of materials
- [ ] Publish assembly instructions
- [ ] Document failed approaches
- [ ] Release reproducible reference designs

## Design Principles

1. **Reuse before replacement.**
2. **Functionality before nostalgia.**
3. **Modularity before unnecessary complexity.**
4. **Measurement before assumptions.**
5. **Documentation before knowledge is lost.**
6. **Experimentation without unnecessary constraints.**
7. **Share failures as openly as successes.**

## Non-Goals

This project is not primarily concerned with:

- Restoring original operating systems.
- Upgrading original processors or motherboards.
- Preserving factory configurations.
- Maintaining collector value.
- Ensuring reversible modifications.
- Developing a commercial product.
- Creating a purely decorative cyberdeck.

The goal is to create genuinely usable computing devices.


## Open Source & Acknowledgements

This project does not start from scratch.

Wherever possible, it builds upon existing open-source software,
firmware, hardware designs, technical documentation, and research
published by the wider community.

Rather than reinventing the wheel, the goal is to learn from,
adapt, extend, and contribute back to existing work.

### Attribution & Licensing

Third-party resources used throughout this project will be
documented and attributed to their respective authors,
contributors, and maintainers.

Where applicable, documentation will include:

- Original project name
- Authors, contributors, and maintainers
- Links to the original repositories and resources
- Applicable licenses
- Description of how the resources are used
- Modifications and extensions made within this project

All third-party resources remain subject to their respective
licenses. Attribution and licensing requirements will be respected.

### Giving Back

Whenever practical, improvements, bug fixes, technical findings,
and reusable components should be contributed back to their
respective upstream projects.

Knowledge gained through experimentation should not remain
isolated within this repository.

### Credits

A dedicated [CREDITS.md](CREDITS.md) file will maintain a growing
list of projects, authors, contributors, and resources that have
inspired, supported, or directly contributed to this project.

Open source is not just about access to technology.
It is about sharing knowledge, acknowledging the people behind it,
and enabling others to build upon what we have learned.

## Contributing

Contributions, suggestions, technical insights, and constructive
criticism are welcome.

Particularly valuable contributions include:

- Keyboard pinouts and matrix mappings
- Service manuals and technical references
- Mechanical measurements
- Display compatibility information
- Firmware implementations
- CAD models
- Teardown documentation
- Experimental results

Please distinguish verified information from speculation and
respect third-party intellectual property.

## Safety

Hardware modification involves electrical, mechanical, thermal,
and battery-related risks.

Lithium battery systems require appropriate protection, charging,
temperature monitoring, and mechanical safeguards.

All experiments and modifications are performed at your own risk.
Experimental designs should not be considered certified or
production-ready.

## License

Licensing is currently under consideration.

Software, hardware designs, mechanical models, and documentation
may eventually be distributed under separate open-source licenses.

Third-party materials remain subject to their respective licenses
and intellectual property rights.

## Disclaimer

This is an independent, experimental project.

It is not affiliated with, endorsed by, or sponsored by any of
the manufacturers mentioned in this repository.

Product names and trademarks belong to their respective owners.

---

**Obsolescence is a condition, not a destiny.**
