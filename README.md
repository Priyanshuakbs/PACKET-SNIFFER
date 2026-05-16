# 📡 Packet Sniffer - Network Traffic Analyzer

A Python-based network packet sniffer that captures and analyzes live network traffic to identify protocols, traffic patterns, and potential anomalies.

## Features

- **Live Packet Capture** – Captures TCP, UDP, ICMP packets using raw sockets
- **Protocol Identification** – Parses Ethernet, IPv4, TCP, UDP, ICMP headers
- **Service Detection** – Identifies common services (HTTP, HTTPS, DNS, SSH, etc.)
- **Anomaly Detection** – Flags suspicious ports (malware, botnets, trojans)
- **SYN Flood Detection** – Detects potential SYN flood attacks
- **Traffic Statistics** – Protocol breakdown, top source IPs, most active ports
- **Cross-Platform** – Works on both Windows and Linux
- **Log Export** – Save capture summary to text file

## Requirements

- Python 3.6+
- No external dependencies (uses only standard library)
- **Administrator/Root privileges required**

## Usage

### Windows (Run CMD as Administrator):
```bash
cd d:\cyber\packet_sniffer
python packet_sniffer.py
```

### Linux:
```bash
sudo python3 packet_sniffer.py
```

## Key Concepts Demonstrated

- **Raw Socket Programming** – Low-level network packet capture
- **Protocol Analysis** – Understanding TCP/IP stack layers
- **Network Monitoring** – Real-time traffic inspection
- **Anomaly Detection** – Identifying suspicious network behavior
- **Struct Unpacking** – Binary data parsing with Python's struct module

## ⚠️ Disclaimer

This tool is intended for **educational purposes** and **authorized network monitoring only**. Only use on networks you own or have explicit permission to monitor. Unauthorized packet sniffing is illegal.
