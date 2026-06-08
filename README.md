# Pihole Server

This repo owns the Pi-hole DNS and network filtering server configuration for
the wider home-server platform.

## Role In The Estate

```mermaid
flowchart LR
    devices["Home devices"]
    pihole["Pi-hole"]
    internet["Upstream DNS / internet"]
    services["Local services\n*.home and LAN apps"]

    devices --> pihole
    pihole --> internet
    devices --> services
```

## Documentation

- Overview: [docs/overview.md](docs/overview.md)
