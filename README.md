## Scatter Wallet desktop

> **Desktop wallet** for Vaulta (formerly EOS) and connected chains. Secure key management, transaction signing, and multi-network support — all in one native app.

---

## Features
- **Vaulta & EOS support** + Ethereum, Tron, and more
- Local private key vault, offline safety
- One-click dApp connections
- Cross-platform desktop builds

---

## Download
Grab the latest desktop release for your OS here:  
[➡ Latest Releases](https://github.com/john-dev0/scatter-wallet-vaulta/releases)

---

## Development Setup
Best results with:
- **Node**: v10.15.3  
- **Electron**: v5.0.1  

### Steps
```bash
# Clone this repo
git clone https://github.com/john-dev0/scatter-wallet-vaulta.git
cd scatter-wallet-vaulta

# Install dependencies
yarn install

# Run in development
electron .
# or
./node_modules/.bin/electron .
```

You will also need **ScatterEmbed** running locally — this desktop app acts as the secure front-end for key storage and encryption.  

Edit `.env` to point to your local ScatterEmbed instance, or leave defaults to connect to the live service.

---

## Building
Build from the target platform:
```bash
npm run release-mac
npm run release-windows
npm run release-linux
```

---
**For developers who value control, privacy, and precision.**
