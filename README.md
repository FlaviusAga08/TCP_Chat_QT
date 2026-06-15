# TCP Chat Client

A simple TCP chat client built with Qt6 (C++17). It connects to a TCP chat server, lets you pick a display name, and sends/receives messages in real time.

## Features

- Connect to any TCP server by entering the host address and port
- Set your display name on connect (via an input dialog)
- Send messages prefixed with your name
- Incoming messages are displayed in a scrollable list view that auto-scrolls to the latest message
- Disconnect cleanly at any time

## Requirements

- Qt 6 (Core, GUI, Widgets, Network modules)
- C++17-compatible compiler (GCC, Clang, MSVC)
- Qt Creator or `qmake` + `make`

## Building

**With Qt Creator:**
1. Open `TCP_Chat.pro` in Qt Creator.
2. Select a Desktop kit and click **Build**.

**From the command line:**
```bash
qmake TCP_Chat.pro
make
```

The compiled binary will be placed in the build output directory.

## Usage

1. Launch the application.
2. Enter the **Server** address (default: `127.0.0.1`) and **Port** (default: `3000`).
3. Click **Connect** — a dialog will prompt you for your display name.
4. Type a message in the bottom text field and press **Send**.
5. Click **Disconnect** to close the connection.

> The client expects a running TCP server on the specified host and port. It does not include a server component.

## Project Structure

| File | Description |
|---|---|
| [main.cpp](main.cpp) | Application entry point |
| [mainwindow.h](mainwindow.h) | `MainWindow` class declaration |
| [mainwindow.cpp](mainwindow.cpp) | Connection logic, send/receive handling |
| [mainwindow.ui](mainwindow.ui) | Qt Designer UI layout |
| [TCP_Chat.pro](TCP_Chat.pro) | qmake project file |
