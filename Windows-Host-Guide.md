# Windows Host Guide

AirBridge offers native support for Windows 10 and Windows 11 (64-bit).

## Requirements

- Windows 10 (version 1809+) or Windows 11
- Node.js 18.0 or newer (download from https://nodejs.org)
- Local Wi-Fi or Ethernet connection

## Launching AirBridge on Windows

### Option 1: 24/7 Background Service (Recommended)

Run `install-service-windows.bat`:
- Automatically builds the frontend if needed.
- Registers a silent background launcher in `%APPDATA%\Microsoft\Windows\Start Menu\Programs\Startup\AirBridge.vbs`.
- AirBridge starts automatically upon Windows login without displaying a command prompt window.
- Consumes under 25MB RAM.

To stop and remove the background service, run `uninstall-service-windows.bat`.

### Option 2: Command Prompt Launcher

Double-click `start.bat` or run:
```cmd
start.bat
```
This script verifies Node.js, installs dependencies, builds the production bundle, and starts the server on port 5050.

### Option 3: PowerShell Launcher

```powershell
.\start.ps1
```

## Windows Features & Native Integrations

1. File Explorer Reveal:
   Clicking "Explorer" on any beamed file runs Windows `explorer.exe /select,"<path>"` to open File Explorer and highlight the target file.

2. Physical Network Adapter Detection:
   AirBridge scans Windows network interfaces and filters out virtual adapters (`vEthernet`, `WSL`, `VMware`, `VirtualBox`, `Tailscale`), ensuring only your physical Wi-Fi or Ethernet IPv4 address is advertised to peers.

3. Battery Telemetry:
   When running on a Windows laptop, AirBridge queries the Windows CIM subsystem (`Win32_Battery`) to report battery level and charging state to connected mobile clients.

4. Audio Alerts:
   Pings from mobile devices trigger Windows console acoustic tones (`[System.Console]::Beep(880, 250)`).
