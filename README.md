# Bluepad32 Gamepad Connection Manager

This repository contains embedded C++ firmware for managing wireless gamepad connections using the Bluepad32 library. It provides a robust, event-driven foundation for connecting and tracking multiple Bluetooth controllers simultaneously.

## Features

* **Multi-Controller Support**: Dynamically handles connections and disconnections for up to 4 gamepads at the same time[cite: 1].
* **Event-Driven Architecture**: Utilizes asynchronous callback functions (`onConnectedController` and `onDisconnectedController`) to manage controller states without blocking the main execution thread[cite: 1].
* **Hardware Interrogation**: Automatically extracts and logs controller properties upon connection, including the controller model, Vendor ID (VID), and Product ID (PID)[cite: 1].
* **Automated Device Management**: Clears stored Bluetooth keys on startup and enforces standard gamepad connections by disabling virtual device modes[cite: 1].

## Prerequisites

* Arduino IDE or PlatformIO
* Compatible microcontroller (e.g., ESP32)
* **Bluepad32 Library**: Must be installed via the Library Manager.

## Low-Level Bluetooth Architecture

Under the hood, the firmware interfaces with the microcontroller's Bluetooth baseband and host controller interface (HCI) to negotiate raw packet transmission. Gamepads typically use either the standard Bluetooth Classic Human Interface Device (HID) profile or the Bluetooth Low Energy (BLE) HID over GATT Profile (HOGP).

Here is the low-level sequence of how controller data reaches the application layer:

### 1. Baseband and Frequency Hopping
At the physical layer, the microcontroller’s 2.4 GHz radio scans for advertising packets from gamepads in pairing mode. Once paired, the devices synchronize their clocks and use Frequency-Hopping Spread Spectrum (FHSS), rapidly switching across 79 designated channels to maintain a stable link and avoid interference from Wi-Fi or other localized RF signals.

### 2. Service Discovery Protocol (SDP)
During the initial connection phase, the host queries the gamepad using SDP. The controller responds with its Service Records, which contain critical device identifiers (Vendor ID and Product ID) and the HID Report Descriptor. This descriptor is a blueprint that tells the host exactly how to interpret the raw bytes the controller will send later (e.g., which bit corresponds to the "A" button, or which byte represents the X-axis).

### 3. L2CAP Channel Establishment
Data multiplexing is handled by the Logical Link Control and Adaptation Protocol (L2CAP). For standard gamepad communication, L2CAP establishes two distinct logical channels:
*   **Control Channel (PSM 0x11):** Used by the host to send configuration commands, request connection parameter updates, or trigger outputs like rumble motors and LED states.
*   **Interrupt Channel (PSM 0x13):** A low-latency, unidirectional channel used exclusively by the gamepad to stream its state changes (button presses, joystick movements) to the host.

### 4. HID Report Streaming
Once the L2CAP channels are open, the gamepad continuously transmits HID Reports over the interrupt channel. These reports are tightly packed byte arrays. Instead of sending text like "Button A pressed," it sends a raw bitfield (e.g., `00000001 10000000`). 

### 5. HCI Parsing
The microcontroller receives these RF packets, and the internal Host Controller Interface (HCI) strips the Bluetooth headers. The Bluepad32 library then intercepts the raw L2CAP payload, matches the byte array against the known HID Report Descriptor for that specific VID/PID, and maps the raw bits into the standardized C++ properties available in the `myController` object.

## Code Overview

The firmware operates on a standard setup/loop architecture:

1. **Initialization (`setup`)**:
   * Outputs the current Bluepad32 firmware version and the local Bluetooth MAC address[cite: 1].
   * Registers the callback functions for connection events[cite: 1].
   * Forgets previously paired Bluetooth keys to ensure clean connection states during testing[cite: 1].

2. **Event Callbacks**:
   * When a controller connects, the system searches for an empty slot in the `myControllers` array and stores the controller pointer, logging its properties to the serial monitor[cite: 1].
   * When a controller disconnects, the system identifies the matching pointer, clears the array slot, and logs the disconnection[cite: 1].

3. **Main Execution (`loop`)**:
   * The `BP32.update()` function is called sequentially to refresh the Bluetooth stack[cite: 1].
   * If new data is detected, `processControllers()` iterates through active connections, verifies they are standard gamepads, and passes them to `processGamepad()` for input handling[cite: 1].
   * Includes a 150ms delay to regulate the polling rate[cite: 1].

## Usage

1. Flash the firmware to your microcontroller.
2. Open the Serial Monitor (ensure the baud rate matches your configuration).
3. Put your Bluetooth gamepad into pairing mode.
4. The Serial Monitor will output the connection index and hardware details once paired[cite: 1].
