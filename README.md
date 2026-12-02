<div align="center">

# 📡 Wireless LAN Lab

**A Wi-Fi router, an access point and three laptops, with two different Wi-Fi names.**

![Packet Tracer](https://img.shields.io/badge/Packet%20Tracer-8.2.2-orange)
![Topic](https://img.shields.io/badge/Topic-Wireless%20LAN-0f8b8d)
![Level](https://img.shields.io/badge/Level-CCNA-brightgreen)

![Wireless LAN topology](images/topology.svg)

</div>

## 📑 Contents

- [Overview](#-overview)
- [Wireless Settings](#-wireless-settings)
- [Addressing](#-addressing)
- [Finding: Laptop0](#-finding-laptop0)
- [Run the Lab](#-run-the-lab)
- [Repository Structure](#-repository-structure)

## 🔎 Overview

This Cisco Packet Tracer lab has a wireless router (Linksys WRT300N) and an access point on one switch, and three laptops that connect over Wi-Fi.

| Wireless router | Access point | Switch | Laptops | Wi-Fi names | Wired links |
|:---:|:---:|:---:|:---:|:---:|:---:|
| 1 (WRT300N) | 1 | 1 (2960) | 3 | 2 | 2 |

## 📶 Wireless Settings

| Device | Wi-Fi name (SSID) | Security | Broadcast |
|---|---|---|:---:|
| Wireless Router0 | `Default` | Password set | Yes |
| Access Point0 | `WIFI 1` | Password set | Yes |

| Laptop | Connects to | Wi-Fi card |
|---|---|---|
| Laptop0 | `WIFI 1` (Access Point0) | Linksys WPC300N |
| Laptop1 | `Default` (Router0) | Linksys WPC300N |
| Laptop2 | `Default` (Router0) | Linksys WPC300N |

> ⚠️ **The Wi-Fi passwords are stored inside the `.pkt` file.** They are not written in this README. Anyone who opens the file can find them, so change them before you publish a lab built for real use.

## 🌐 Addressing

| Item | Value |
|---|---|
| Router LAN address | 192.168.0.1/255.255.255.0 |
| DHCP server | Enabled on the router, pool `linksysPool` |
| DHCP range | 192.168.0.100 to 192.168.0.149 (50 users) |
| Router Internet address | 0.0.0.0 (not configured) |
| Laptop1 and Laptop2 | Gateway 192.168.0.1 |
| Laptop0 | 169.254.197.180/16 (self-assigned) |

Switch0 uses default settings. Its configuration is in [`configs/`](configs/), and the wired links are in [`docs/cabling.md`](docs/cabling.md).

## 🔍 Finding: Laptop0

![Why Laptop0 gets no address](images/dhcp-path.svg)

Laptop0 shows a `169.254.x.x` address, which a computer gives itself when no DHCP server answers. The access point is cabled through Switch0 to the router's **Internet** port, which is the outside side of the router. The router's DHCP server is configured for its LAN side, so this is the likely reason. I read this from the file and did not run the lab, so confirm it in Packet Tracer.

## ▶️ Run the Lab

1. Install **Cisco Packet Tracer 8.2.2** or newer.
2. Clone the repository:
   ```bash
   git clone https://github.com/mohamed-bensakar/Wireless-LAN-AP.git
   ```
3. Open `Wireless-LAN-AP.pkt`.
4. Follow the [verification guide](docs/verification.md).
5. See [troubleshooting](docs/troubleshooting.md) and [planned improvements](docs/improvements.md).

## 📂 Repository Structure

```text
Wireless-LAN-AP/
├── README.md
├── Wireless-LAN-AP.pkt
├── configs/              # Switch0 running-config
├── docs/
│   ├── cabling.md
│   ├── verification.md
│   ├── troubleshooting.md
│   └── improvements.md
└── images/
    ├── topology.svg
    └── dhcp-path.svg
```

## 👤 Author

**Mohamed Bensakar** · IT Infrastructure | Networking | Cybersecurity
GitHub: [@mohamed-bensakar](https://github.com/mohamed-bensakar)
