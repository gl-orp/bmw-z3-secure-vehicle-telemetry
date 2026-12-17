# BMW Z3 Secure Vehicle Telemetry

A personal hardware and software project exploring the use of a Sony PSP-1000 as a wireless vehicle diagnostic display. The aim is to repurpose older handheld hardware to retrieve, process and display live vehicle data through the OBD-II diagnostic interface.

The project combines embedded development, low-level hardware interfacing, wireless communication and automotive diagnostics.

## Project Overview

The system is designed to use an ELM327 OBD-II adapter alongside an HC-05 Bluetooth module to retrieve diagnostic information from a vehicle and transmit it to a Sony PSP-1000.

A custom PSP homebrew application is being developed in C using the PSPSDK. The intended communication method uses the PSP's proprietary six-pin serial (SIO) interface, configured for UART communication with the HC-05 module.

The application will send standard OBD-II requests, interpret the returned hexadecimal data and present the results through a custom diagnostic interface.

## Features & Objectives

- Wireless retrieval of vehicle diagnostic information.
- Live display of supported OBD-II parameters.
- Custom PSP-1000 diagnostic interface.
- Communication with an ELM327 adapter through an HC-05 Bluetooth module.
- Support for standard OBD-II commands and parameter identifiers (PIDs).
- Restricted Bluetooth connectivity to a specified device.
- Exploration of low-level serial communication and hardware interfacing.

## System Architecture

The proposed system consists of three main components:

| Component | Purpose |
|---|---|
| ELM327 OBD-II Adapter | Retrieves diagnostic data from the vehicle. |
| HC-05 Bluetooth Module | Provides the wireless communication link. |
| Sony PSP-1000 | Processes and displays diagnostic information. |

The PSP communicates with the HC-05 through its serial interface. The Bluetooth module is intended to establish a connection with the OBD-II adapter, allowing diagnostic requests and responses to pass between the PSP and vehicle.

## Hardware

- Sony PSP-1000.
- ELM327 OBD-II adapter.
- HC-05 Bluetooth module.
- Serial interface wiring and supporting electronics.
- Suitable power and voltage-level interfacing.

## Software & Technologies

| Technology | Application |
|---|---|
| C | PSP homebrew application development. |
| PSPSDK | PSP development environment and libraries. |
| PSP Custom Firmware | Running custom homebrew software. |
| UART / SIO | Serial communication between the PSP and HC-05. |
| Bluetooth | Wireless communication with diagnostic hardware. |
| ELM327 | OBD-II command handling. |
| OBD-II PIDs | Retrieving standard vehicle parameters. |

## Diagnostic Data

The application is intended to support standard OBD-II parameter requests, including:

| PID | Parameter |
|---|---|
| `010C` | Engine RPM |
| `010D` | Vehicle speed |
| `0105` | Engine coolant temperature |
| `0142` | Control module voltage |

Support will depend on vehicle compatibility and the diagnostic parameters exposed by the vehicle.

## Security Considerations

As the system uses wireless communication and interfaces with a vehicle's diagnostic port, access control and reliable communication are important considerations.

The planned HC-05 configuration uses Bluetooth master mode and a specified device address to restrict which device it connects to. The project also considers electrical compatibility, communication boundaries and the implications of connecting external hardware to a vehicle diagnostic interface.

## Development Status

<badge color="warning">In development</badge>

The project is currently in development. Work is focused on researching the PSP serial interface, establishing communication between the hardware components and developing the diagnostic application.

The implementation and testing of individual components will be documented as development progresses. Planned functionality should not be considered complete until it has been implemented and verified.

## Planned Development

- [ ] Finalise PSP-1000 serial interface research.
- [ ] Establish reliable UART communication with the HC-05.
- [ ] Configure and test Bluetooth connectivity.
- [ ] Establish communication with the ELM327 adapter.
- [ ] Implement OBD-II command transmission and response parsing.
- [ ] Develop the PSP diagnostic interface.
- [ ] Test supported diagnostic parameters.
- [ ] Document hardware integration and testing.

## Project Structure

```text
bmw-z3-secure-vehicle-telemetry/
├── README.md
├── src/
│   └── PSP application source
├── hardware/
│   └── Hardware notes and interface documentation
├── documentation/
│   └── Technical research and implementation notes
└── development/
    └── Progress updates and testing notes
```

*The repository structure will evolve as development progresses.*

## Disclaimer

This project is intended for educational and personal development purposes. It is designed to read vehicle diagnostic information through the OBD-II interface. It is not intended to modify vehicle control systems or interfere with safety-critical functions.

## Author

Developed independently as a personal project exploring embedded programming, hardware integration, wireless communication and automotive diagnostics.
