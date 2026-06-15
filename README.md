# TCP Client (Qt6)

A lightweight, GUI-based TCP client application built using the **Qt 6** framework. This application allows a user to connect to a specific TCP server via an IP address and port, set a custom username, and send/receive text messages in real time.

---

## Features

* **Asynchronous Networking:** Utilizes `QTcpSocket` for non-blocking network communication.
* **State-Driven UI:** UI buttons (`Connect`, `Disconnect`, `Send`) dynamically enable or disable based on the current socket connection status to prevent invalid operations.
* **Identity Management:** Prompts the user for a nickname using a `QInputDialog` upon initiating a connection.
* **Real-time Message Board:** Displays incoming and outgoing messages inside a `QListView` driven by a `QStringListModel`, featuring automatic scrolling to the newest messages.
* **Robust Error Handling:** Catches socket errors and invalid port inputs, displaying user-friendly alerts via `QMessageBox`.

---

## Prerequisites

To build and run this project, you need:

* **Qt 6.x** (Modules required: `Core`, `Gui`, `Widgets`, `Network`)
* **C++ Compiler** (C++17 or newer recommended)
* **CMake** (version 3.16+) or **qmake**

---

## File Structure

* `main.cpp`: Entry point of the application; initializes the `QApplication` event loop and displays the main window.
* `mainwindow.h` / `mainwindow.cpp`: Contains the core logic for the GUI, socket signal-slot connections, and data transmission.
* `mainwindow.ui`: The XML file defining the visual layout (text fields for server/port/message, list view, and control buttons).

---

## How It Works

1. **Connection Strategy:** When the "Connect" button is clicked, the application validates the port number, prompts for your name, and attempts to connect to the host with a 3-second timeout limit.
2. **Data Protocol:** Messages are transmitted over TCP as a continuous UTF-8 encoded byte array formatted as:  
   `[Name] [Message Space/Content]`
3. **Data Reception:** The client continuously listens for incoming data via the `readyRead` signal, appending new chunks directly to the list view model.
