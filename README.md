Microwatt UART Logger: Extending Microwatt with Serial Communication
📌 Project Overview

This project extends the Microwatt open-source POWER CPU core by integrating a UART peripheral for serial communication. The goal is to demonstrate how Microwatt can be used in embedded applications such as sensor data logging and debugging.

By adding a Wishbone-based UART module, Microwatt will be able to:

Transmit messages to external systems (TX).

Optionally receive messages or sensor data (RX).

Enable real-world applications like sensor monitoring and lightweight communication.

This project aligns with the hackathon theme “Microwatt for the open computing era” by showcasing how a simple I/O extension enables Microwatt to move beyond CPU-only demos into practical embedded use cases.

🎯 Problem Statement

“Design and integrate a UART peripheral with the Microwatt CPU core to enable serial data communication for sensor data logging and debugging.”

🔑 Key Features

UART TX module integrated with Microwatt via Wishbone bus.

Memory-mapped UART register (example: 0xC0000000) for easy CPU access.

C program running on Microwatt that sends messages over UART.

Testbench that verifies UART waveform (start bit → 8 data bits → stop bit).

Documentation and reproducible design flow with open-source tools.

🛠️ Tools & Technologies

Microwatt CPU Core (repo
)

VHDL/Verilog for UART design

GHDL, Yosys, Verilator, GTKWave (simulation/synthesis)

OpenLane chipIgnite flow for SKY130 implementation

GCC for POWER to compile C programs for Microwatt

📂 Project Structure (to be updated)
microwatt-uart-logger/
│── rtl/                 # UART Verilog/VHDL code
│── tb/                  # Testbenches
│── sw/                  # C programs compiled for Microwatt
│── docs/                # Documentation, block diagrams, waveforms
│── openlane/            # OpenLane config for reproducibility
│── README.md            # Project description (this file)
│── LICENSE              # Open-source license (MIT/Apache2)

✅ Deliverables

UART peripheral RTL code + integration with Microwatt.

Testbenches demonstrating TX (and RX if time permits).

Constraints and STA setup for reproducibility.

Open-source repo with documentation and license.

Demo video + screenshots showing UART logging in simulation.

📊 Expected Results

Successful transmission of serial data (e.g., "Hello Microwatt UART!").

Verified UART waveform in simulation (start, data, stop bits).

Reproducible flow for synthesis and OpenLane.

Open-source implementation available for the community.
