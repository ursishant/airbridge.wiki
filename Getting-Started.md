# Getting Started with AirBridge

AirBridge connects computers (Windows, macOS, Linux) and mobile devices (Android, iOS) over high-speed local Wi-Fi without cloud uploads or third-party accounts.

## Quick Start in 3 Steps

### 1. Start the Host Daemon

Clone the repository and install dependencies:

```bash
git clone https://github.com/ursishant/airbridge.git
cd airbridge
npm run setup
```

Run on your operating system:
- Windows: Run `start.bat` or `.\start.ps1`
- macOS: Run `./start.sh` or `npm start`
- Linux: Run `npm start`

### 2. Connect Your Mobile Device or Colleague's PC

1. On your computer screen, view the terminal or browser interface at `http://localhost:5050`.
2. Scan the pairing QR code using your phone camera (Android Camera, Google Lens, or iOS Camera).
3. Tap the link to open the AirBridge web application immediately.
4. For other office laptops or desktop PCs, enter the displayed LAN IP address (e.g., `http://192.168.1.42:5050`) in any modern browser.

### 3. Transfer Files & Beaming

- Drag and drop any folder or file directly onto the browser window.
- The directory tree is recreated automatically in your system Downloads folder under `AirBridge`.
- To reveal files in Windows File Explorer or macOS Finder, click the Explorer or Finder button in the file vault.
