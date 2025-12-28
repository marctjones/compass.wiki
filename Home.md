# Compass Wiki

Compass is a **privacy-focused web browser** with integrated Tor support, built on the Servo rendering engine.

## What is Compass?

Compass is designed as an alternative to Tor Browser:
- Built on Servo (not Firefox)
- Uses Rigging for embedding
- Integrates with Corsair for Tor connectivity
- Privacy-first design

## Quick Links

- [[Architecture]] - How Compass works
- [[Privacy-Features]] - Tracker blocking, fingerprint resistance
- [[Tor-Integration]] - How Tor mode works
- [[Transport-Modes]] - TCP vs Tor networking

## Key Features

| Feature | Description |
|---------|-------------|
| **Tracker Blocking** | Block known tracking domains |
| **Fingerprint Resistance** | Reduce browser fingerprinting |
| **Tor Mode** | Route all traffic through Tor |
| **Privacy Headers** | DNT, GPC, privacy-respecting User-Agent |
| **.onion Support** | Access Tor hidden services |

## Related Projects

- [Rigging](https://github.com/marctjones/rigging) - Servo embedding library
- [Corsair](https://github.com/marctjones/corsair) - Tor daemon
- [Harbor](https://github.com/marctjones/harbor) - Desktop app framework (sibling project)
- [Servo](https://github.com/servo/servo) - The browser engine

## Issue Tracker

See [GitHub Issues](https://github.com/marctjones/compass/issues) for bugs and features.
