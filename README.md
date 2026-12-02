# pokemon-network-infrastructure
A Pokémon-inspired network infrastructure simulation of the Kanto and Johto regions, built with Cisco Packet Tracer to combine creative world-building with practical network engineering.

# Pokémon Network Infrastructure — Kanto & Johto

A fan-inspired networking portfolio project built in Cisco Packet Tracer. The project reimagines the Pokémon regions of Kanto and Johto as network infrastructure maps, combining creative world-building with practical networking education.

## Regional simulations

| Region | Packet Tracer file |
| --- | --- |
| Kanto | [Open simulation](packet-tracer/kanto-map-switch-finished.pkt) |
| Johto | [Open simulation](packet-tracer/johto.pkt) |

## Getting started

### 1. Download and install Cisco Packet Tracer (free)

- Create a free account or sign in at [Cisco Networking Academy](https://www.netacad.com/).
- Enroll in [Getting Started with Cisco Packet Tracer](https://www.netacad.com/courses/getting-started-cisco-packet-tracer/1000) if you need access.
- Visit the [official download page](https://www.netacad.com/resources/lab-downloads) and choose the installer for Windows, macOS or Ubuntu Linux.
- Run the installer and follow the setup instructions. On Ubuntu, install the downloaded `.deb` package using `sudo apt install ./CiscoPacketTracer-example.deb` (replace the placeholder with the actual filename).
- Launch Packet Tracer and sign in using your Cisco Networking Academy account when prompted.

For platform-specific details, see [Cisco's official installation guide](https://www.netacad.com/skillsforall/files/Cisco_Packet_Tracer_Download_and_Installation_Instructions.pdf). Packet Tracer is a desktop application, not a mobile app.

### 2. Download the project

On this repository's GitHub page, select **Code → Download ZIP**, then extract the archive. Alternatively, open either file in the regional simulations table above and select **Download raw file**.

### 3. Explore Kanto and Johto

1. Open Cisco Packet Tracer and select **File → Open**.
2. Select the Kanto or Johto `.pkt` file from the `packet-tracer` folder.
3. Explore the logical workspace, inspect devices and links, and experiment with connectivity in a copy of the file.
4. Use Simulation mode to observe packet flow where supported by the configured topology.

Use a current Packet Tracer release; the exact version used to create these files has not been verified. GitHub does not render `.pkt` simulations directly.

## Learning objectives

- Network topology design and visualization
- Network infrastructure planning
- Device configuration and connectivity testing
- Technical documentation and troubleshooting

## Documentation

- [Network design](documentation/network-design.md)
- [Addressing plan](documentation/addressing-plan.md)

## Project status

Both regional simulation files are included. Detailed device inventories, addressing, test results and screenshots are pending documentation. Learning objectives are not claims of verified implementation.

## Disclaimer

Unofficial, non-commercial educational fan project. Pokémon and related names and imagery belong to their respective rights holders. This project is not affiliated with or endorsed by Pokémon or Cisco. No rights to third-party assets are granted.

## Quick Connectivity Test – Kanto Region

Explore the Kanto network by accessing the Bansenjuku website hosted within the simulated infrastructure.

### 1. Test DNS resolution

- Open `kanto-map-switch-finished.pkt` in Cisco Packet Tracer.
- Select a connected PC.
- Navigate to **Desktop → Command Prompt**.
- Execute the following commands:

```bash
nslookup www.bansenjuku.com
ping www.bansenjuku.com
```

### 2. Access the web server

- Navigate to **Desktop → Web Browser**.
- Enter the following URL:

```
http://www.bansenjuku.com
```

### 3. Expected results

- The DNS server resolves the domain name to an IP address.
- The destination responds to ICMP requests, if permitted.
- The Bansenjuku webpage loads in the simulated browser.

This exercise demonstrates DNS resolution, network connectivity and HTTP communication within the Kanto region.

**Note:** This website is hosted within the Cisco Packet Tracer simulation and does not require an active internet connection.
