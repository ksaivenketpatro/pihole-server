# Pihole Server Overview

## Purpose
Provide Pi-hole DNS and network-level filtering for the home network.

## Role In The Platform

```mermaid
flowchart LR
    devices["Home devices"]
    pihole["pihole-server\nPi-hole"]
    internet["Upstream DNS / internet"]
    apps["Local services\n*.home and LAN apps"]

    devices --> pihole
    pihole --> internet
    devices --> apps
```

## Main Config
- `pihole.toml`

## Responsibility
- name resolution and filtering boundary for the wider platform
- first-stop network utility, not an app-hosting node
