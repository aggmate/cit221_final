This is all the code necessary for a functioning network visibility appliance. It is Python-based, runs on Linux Mint, and is intended to be deployed in a data center setting from a mini PC.

This appliance runs as a pipeline: capture -> decode -> store -> analyze -> display. It is designed to sit on a SPAN/mirror port of a managed switch and give operators full visibility into data center traffic without inline deployment.

Requirements

Linux (tested on Linux mint)
Python 3.10+
NIC that supports promiscuous mode
Root or CAP_NET_RAW capability for raw socket access
Managed switch with SPAN/mirror port configured

How It Works!

Interface Selection & Deployment Checks
An interactive setup component guides the operator through pre-capture validation before anything runs:

All available interfaces are enumerated and filtered down to physical candidates, excluding loopback and virtual adapters
The selected interface is put into promiscuous mode and a short sniff burst confirms packets are actually arriving
SPAN port operation is confirmed by checking whether arriving frames carry foreign destination MACs- traffic not addressed to this host
Link state, packet arrival rate, and capture readiness are all validated before the pipeline starts

Packet Capture & Evidence Retention
Raw packets are written to rolling PCAP files using Scapy or PyShark:

Files are named automatically using a consistent convention: site, interface, and timestamp
BPF filters can scope capture by protocol, port, or subnet at the socket level before packets ever hit disk
Completed files are SHA-256 hashed and logged to a manifest for chain-of-custody
Rotation interval and max file size are configurable

PCAP & Protocol Log Parsing
Each packet is dissected by walking the protocol stack and extracting structured fields
Protocol identification uses port-based heuristics (80=HTTP, 443=HTTPS, 22=SSH, 53=DNS, etc.) with fallback to Scapy's layer detection. Each parsed packet is written as a row to SQLite and optionally exported to JSON or CSV on rotation.
Automatic Analytics
Aggregation queries run against the SQLite database using pandas and sqlite3 on a configurable interval:

Top talkers - hosts ranked by byte count and packet count over a sliding window
Top ports/protocols - service distribution across the capture period
Session trends - TCP connection rate over time, derived from SYN packet frequency
Anomaly flags - port scan detection (single src → many dst ports), protocol misuse (e.g., SSH traffic on port 80), ICMP flood, and abnormal DNS failure rates

Display & Operator Interface
A Flask app serves a local web dashboard accessible over the LAN:

Live-updating panels for capture status, interface stats, and active sessions
Charts for top talkers, top ports, and session trend timelines
Anomaly alert feed with timestamp and description
Terminal fallback via Rich for headless deployments with no browser access


Configuration
All runtime options are controlled through a single config file:
