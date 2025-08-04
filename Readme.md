# Windows KeyLogger (Python)

A simple Windows keylogger written in Python using the `ctypes` library to interface directly with the Windows API. This project demonstrates how to capture keystrokes globally, display the active window title, and print the logged keys in real time.

## Features
- Captures all keystrokes system-wide
- Displays the title of the active (foreground) window
- Prints keystrokes to the console as they are typed
- Detects Enter key presses and prints new lines

## How It Works
- Uses Windows API functions (via `ctypes`) to set a low-level keyboard hook
- Retrieves the active window title whenever the foreground window changes
- Converts virtual key codes to readable characters
- Handles special keys like Enter

## Requirements
- Python 3.x (Windows only)
- No external dependencies (uses only the standard library)

## Usage
1. **Clone or download this repository.**
2. **View keystrokes in the console.**

> **Note:** This script must be run with administrator privileges to hook into system-wide keyboard events.

## Disclaimer
This project is for educational and research purposes only. Do not use it to monitor others without their explicit consent. Unauthorized use may be illegal and unethical.

## License
This project is provided without any warranty. Use at your own risk.
