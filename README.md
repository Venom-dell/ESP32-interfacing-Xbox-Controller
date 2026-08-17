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
