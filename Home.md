AirBridge Documentation Wiki

Welcome to the AirBridge technical documentation and knowledge base.

AirBridge is an open-source peer-to-peer continuity and file-transfer bridge connecting macOS and Android over local Wi-Fi without cloud intermediaries or third-party accounts.

Documentation Sections
1. Getting Started
Overview of how AirBridge connects macOS and Android devices over local Wi-Fi.
First-time setup, camera pairing via QR code, and network discovery.
2. Architecture & Networking
Direct WebSocket communication and protocol details.
Chunked file streaming pipeline and folder tree preservation.
Local subnet binding and zero-timeout socket management.
3. Security Model
Path traversal prevention using strict directory boundary containment.
Input validation and command line injection elimination using argument arrays.
Rate limiting specifications and local-only network scope.
4. macOS Host Daemon
Managing background service operations via macOS launchd.
Automated system wake-up, port allocation, and interactive launch modes.
5. Troubleshooting & FAQs
Resolving Wi-Fi subnet isolation or firewall blocks.
Camera snap permissions and browser storage behavior.