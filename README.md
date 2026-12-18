# Liam's Custom Umbrel App Store

Central public Umbrel Community App Store indexing all custom Umbrel apps.

## Apps
- **`homekit-bridge`** — [HomeKit Auto-Bridge](https://github.com/qwer8qaz8/umbrel-homekit-bridge): Zero-config Home Assistant → Apple HomeKit bridge powered by Homebridge, with QR pairing, room sync, and `/mcp`.
- **`discvault-ripper`** — [DiscVault](https://github.com/qwer8qaz8/umbrel-discvault): Automated DVD & CD ripper, metadata tagger, and HandBrake compressor.

## Add to UmbrelOS (One-Time)
1. Open Umbrel **App Store** → **... (Community App Stores)**
2. Add `https://github.com/qwer8qaz8/umbrel-app-store`
3. Install any app from **Liam's Custom App Store**.

## Adding New Apps
Each app keeps its own source repository (building to `ghcr.io/qwer8qaz8/<app>:latest`). To publish a new app to Umbrel, add `<app-id>/umbrel-app.yml`, `<app-id>/docker-compose.yml`, and `<app-id>/icon.svg` here and push to `main`.
