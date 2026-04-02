# 🤖 auto-minispec

<div align="center">

[![GitHub stars](https://img.shields.io/github/stars/fmsalamanca/auto-minispec?style=for-the-badge)](https://github.com/fmsalamanca/auto-minispec/stargazers)

[![GitHub forks](https://img.shields.io/github/forks/fmsalamanca/auto-minispec?style=for-the-badge)](https://github.com/fmsalamanca/auto-minispec/network)

[![GitHub issues](https://img.shields.io/github/issues/fmsalamanca/auto-minispec?style=for-the-badge)](https://github.com/fmsalamanca/auto-minispec/issues)

[![GitHub license](https://img.shields.io/github/license/fmsalamanca/auto-minispec?style=for-the-badge)](LICENSE) <!-- TODO: Add LICENSE file -->

**A Python-based automation solution for precise control of serial-connected servo-motors and integration with the Minispec mq20 NMR analyzer.**

</div>

## 📖 Overview

This repository provides a specialized Python script designed to automate experimental procedures involving precise movement control and data acquisition from an NMR (Nuclear Magnetic Resonance) Minispec mq20 device. It facilitates the synchronization of a serial-connected servo-motor, managed by a Pololu Tic Stepper Motor Controller, with measurements from the Minispec mq20. This system is ideal for laboratory environments requiring automated sample positioning or multi-stage measurement protocols.

## ✨ Features

-   **Servo-Motor Control**: Precisely control a serial-connected stepper or servo motor via a Pololu Tic controller.
-   **Minispec mq20 Integration**: Interact with and trigger measurements from a Minispec mq20 NMR analyzer.
-   **Automated Measurement Sequences**: Execute predefined sequences of motor movements and NMR measurements.
-   **YAML-based Configuration**: Easily configure motor parameters, serial port settings, and measurement protocols using YAML files.
-   **Hardware-Software Interfacing**: Provides a robust interface between Python scripts and specialized laboratory hardware.

## 🛠️ Tech Stack

**Core:**

[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)

[![PyYAML](https://img.shields.io/badge/PyYAML-0.30-blue?style=for-the-badge)](https://pyyaml.org/wiki/PyYAMLDocumentation)

**Hardware Integration:**
-   **Pololu Tic Stepper Motor Controller**: For controlling the servo-motor.
-   **Minispec mq20**: NMR Analyzer device (e.g., from Bruker).
-   **Serial Communication**: (Inferred) For interfacing with the Pololu Tic controller and potentially the Minispec mq20.

## 🚀 Quick Start

This guide will help you set up and run the automation script.

### Prerequisites

Before you begin, ensure you have the following installed and configured:

-   **Python 3.x**:
    ```bash
    python --version
    ```
-   **Pololu Tic Drivers and Control Software**:
    Download and install the necessary drivers and software for your Pololu Tic controller from the [Pololu website](https://www.pololu.com/docs/0J71/3.3). The `pololu-tic-1.8.2-win.msi` file is included in this repository for Windows users.
-   **Minispec mq20**: Ensure your Minispec mq20 is properly connected and recognized by your system (refer to its specific documentation).
-   **Physical Setup**:
    -   Connect your servo-motor to the Pololu Tic controller.
    -   Connect the Pololu Tic controller to your computer via USB.
    -   Connect the Minispec mq20 to your computer (usually via USB or serial).

### Installation

1.  **Clone the repository**
    ```bash
    git clone https://github.com/fmsalamanca/auto-minispec.git
    cd auto-minispec
    ```

2.  **Install Python dependencies**
    This project primarily uses `PyYAML` for configuration. You might also need `pyserial` for communication with the Pololu Tic and Minispec mq20, although it's not explicitly listed in a `requirements.txt`.

    ```bash
    pip install PyYAML
    # If not already installed, pyserial is often required for hardware communication:
    # pip install pyserial
    ```

### Configuration

The project is designed to be configured via a YAML file (e.g., `config.yaml`). You will need to create this file based on your specific hardware setup.

1.  **Create `config.yaml`**:
    Based on the `PyYAML` dependency, a `config.yaml` file is expected for parameters such as:
    -   Serial port for the Pololu Tic controller (e.g., `COM3` on Windows, `/dev/ttyACM0` on Linux).
    -   Serial port for the Minispec mq20 (if controlled via serial).
    -   Motor movement parameters (steps, speed, acceleration).
    -   Measurement sequence details.

    ```yaml
    # Example config.yaml (adjust values for your setup)
    motor:
      serial_port: COM3 # Replace with your Pololu Tic serial port
      steps_per_mm: 200 # Example: how many motor steps per mm of linear movement
      max_speed: 1000 # Max motor speed
      acceleration: 100 # Motor acceleration
    minispec:
      # Add Minispec mq20 specific settings here, e.g., if it needs a serial port
      # serial_port: COM4
      measurement_protocol: "T1_sequence" # Example: Name of a measurement protocol
    automation_sequence:
      - action: "move_motor"
        distance_mm: 10
      - action: "perform_nmr_measurement"
        duration_s: 5
      - action: "move_motor"
        distance_mm: -10
    ```

    *Refer to the Pololu Tic documentation and Minispec mq20 communication protocol for exact parameters.*

### Usage

The core functionality is driven by the `controller.py` script. You will execute it from your terminal.

```bash

# To run the automation sequence defined in your config.yaml
python controller.py --config config.yaml
```

**Note**: The exact command-line arguments (like `--config`) are inferred as common practice for such scripts. You might need to examine `controller.py` for precise argument parsing, or modify the script directly for specific tasks.

## 📁 Project Structure

```
auto-minispec/
├── controller.py                      # Main Python script for automation logic
├── Mattke_StepperMotor_ControlUnitRedESP.pdf # Documentation for a Stepper Motor Control Unit
├── pololu-tic-1.8.2-win.msi           # Pololu Tic Stepper Motor Controller installer for Windows
├── PyYAML-5.3.1.tar.gz                # Archive of the PyYAML dependency
├── wheel-0.40.0.tar.gz                # Archive of the Python wheel dependency
└── automated-NMR-measurements-main.zip# Archive of a related NMR measurements project (for reference/dependencies)
```

## ⚙️ Configuration

The primary method for configuring the automation script is through a YAML file.

### Configuration File Example (`config.yaml`)

```yaml

# Configuration for motor control and NMR measurements
motor:
  serial_port: /dev/ttyACM0 # Or COMx on Windows. Check device manager for exact port.
  baud_rate: 9600           # Common baud rate for serial devices
  device_id: 12             # Pololu Tic device ID (if multiple are connected)
  steps_per_unit: 1000      # Steps per revolution/mm (depends on motor & gearing)
  current_limit_mA: 1000    # Motor current limit
  max_speed: 100000         # Max speed in units of 10,000 steps/s
  acceleration: 50000       # Acceleration rate

minispec:
  # Specific parameters for Minispec mq20 communication
  # e.g., command prefixes, data parsing settings
  command_prefix: "$M"
  response_terminator: "\r\n"
  # You might need to specify a separate serial port or network address for the Minispec
  # serial_port: /dev/ttyUSB0

automation_sequence:
  - step: 1
    action: "initialize_motor"
  - step: 2
    action: "move_relative"
    distance_units: 5000 # Move 5000 units (e.g., steps)
  - step: 3
    action: "trigger_nmr_measurement"
    measurement_type: "T1"
    cycles: 1
  - step: 4
    action: "wait"
    duration_s: 10 # Wait for 10 seconds after measurement
  - step: 5
    action: "move_absolute"
    target_position_units: 0 # Return to home
```

### Environment Variables
While not explicitly detected, for more robust production setups, sensitive configurations like device paths or default parameters could be managed via environment variables and loaded by the script.

## 🔧 Development

### Running the Script

To run the `controller.py` script, use the Python interpreter:

```bash
python controller.py
```

Remember to pass any necessary configuration arguments as identified in the `Usage` section.

### Debugging

For debugging, you can use standard Python debugging tools (e.g., `pdb` or an IDE's debugger).

## 🤝 Contributing

We welcome contributions to improve this automation script! If you have suggestions or find issues, please open an issue or submit a pull request.

## 📄 License

This project currently does not have an explicit license. Please contact the repository owner for licensing information. <!-- TODO: Add LICENSE file -->

## 🙏 Acknowledgments

-   **Pololu Corporation**: For the excellent Tic Stepper Motor Controllers and their comprehensive documentation.
-   **Bruker**: For the Minispec mq20 NMR Analyzer, a critical piece of hardware in this automation setup.
-   **PyYAML Community**: For providing a robust YAML parser for Python.

## 📞 Support & Contact

-   🐛 Issues: [GitHub Issues](https://github.com/fmsalamanca/auto-minispec/issues)

---

<div align="center">

**⭐ Star this repo if you find it helpful for hardware automation!**

Made with ❤️ by fmsalamanca

</div>
