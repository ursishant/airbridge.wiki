# Office LAN Mesh & Room PIN Security

In office environments where many computers, mobile phones, and guests share the same corporate Wi-Fi or local area network, traditional file sharing faces two primary challenges:
1. Speed: Uploading multi-gigabyte project folders to cloud services is throttled by external internet bandwidth.
2. Security: Open local sharing allows any person or device on the same subnet to browse files.

AirBridge solves both challenges with its high-speed local mesh and Office Room PIN protection.

## Wire-Speed Local Transfers

- All file transfers and WebSocket communication occur strictly between devices on the same local network.
- Speeds reach the physical limit of your Wi-Fi router or switch (50 to 100+ MB/s over Wi-Fi 6 or Gigabit Ethernet).
- No internet connection is required once initial dependencies are installed.

## Multi-Device Office Mesh (Up to 50 Devices)

The AirBridge WebSocket hub tracks presence across up to 50 concurrent office peers. The system identifies each connected client by device type and operating system:
- Windows PCs (Windows 10/11)
- MacBooks and iMacs (macOS)
- Android Smartphones and Tablets
- iPhones and iPads (iOS)
- Linux Workstations

## Office Room PIN Protection

To prevent unauthorized subnet browsing by colleagues or guests:
1. Click the Office Shield icon in the top navigation bar of the AirBridge host dashboard.
2. Toggle "Office Space Protection" to Enabled.
3. AirBridge generates a 4-digit numeric Room PIN (or enter a custom PIN).
4. The QR code on your screen automatically updates to embed the authentication token.
5. Authorized mobile devices that scan the QR code are automatically verified.
6. Other laptops or desktops entering the LAN IP address are prompted to enter the 4-digit PIN on a lock screen before accessing the file vault or clipboard.

## Brute-Force Rate Limiting

The `/api/office/verify-pin` endpoint enforces strict rate limiting (maximum 30 attempts per 15-minute window), preventing automated password-guessing or network scanning tools from brute-forcing the Room PIN.
