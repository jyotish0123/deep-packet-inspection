🚀 DPI Engine – Deep Packet Inspection System
1️⃣ What This Project Is
This project implements a high-performance Deep Packet Inspection (DPI) engine in C++ that processes PCAP files, identifies application traffic (YouTube, Facebook, Google, etc.), and applies configurable blocking rules.
It supports:
Flow-based packet tracking using Five-Tuple
TLS SNI extraction from HTTPS traffic
Application-level classification
Rule-based blocking (IP, App, Domain)
Multi-threaded packet processing architecture
PCAP input → filtered PCAP output
2️⃣ Why This Project Was Built
Modern networks cannot rely only on IP/Port filtering.
Applications use:
Shared CDNs
HTTPS encryption
Dynamic IPs
This project demonstrates how DPI can:
Identify applications using TLS SNI
Track stateful flows
Enforce enterprise-level filtering policies
Scale using parallel processing
It is designed to simulate a simplified ISP / enterprise firewall engine.
3️⃣ Core Concepts Demonstrated
✔ Network Protocol Parsing
Ethernet
IPv4
TCP / UDP
TLS Client Hello
✔ Flow Tracking
Each connection is identified using:
Source IP
Destination IP
Source Port
Destination Port
Protocol
All packets with same 5-tuple belong to one flow.
✔ TLS SNI Extraction
Even HTTPS exposes the domain name in the Client Hello.
The engine extracts this to classify applications.
✔ Rule-Based Blocking
Supports:
Block by IP
Block by App
Block by Domain (substring match)
✔ Multi-Threaded Architecture
Uses:
Reader thread
Load Balancer threads
Fast Path worker threads
Output writer thread
Thread-safe queues
This enables parallel processing of large PCAP files.
4️⃣ System Architecture
Input PCAP
     │
     ▼
Reader Thread
     │
     ▼
Load Balancers
     │
     ▼
Fast Path Workers
     │
     ▼
Output Queue
     │
     ▼
Filtered PCAP
Each flow is hashed to ensure packets of the same connection are processed by the same worker.
5️⃣ Features
Deep Packet Inspection (TLS + HTTP)
Application classification
Flow-based state tracking
Configurable blocking rules
Detailed traffic report
Multi-threaded scalable design
No external dependencies
6️⃣ Building
Simple Version
g++ -std=c++17 -O2 -I include -o dpi_simple \
    src/main_working.cpp \
    src/pcap_reader.cpp \
    src/packet_parser.cpp \
    src/sni_extractor.cpp \
    src/types.cpp
Multi-threaded Version
g++ -std=c++17 -pthread -O2 -I include -o dpi_engine \
    src/dpi_mt.cpp \
    src/pcap_reader.cpp \
    src/packet_parser.cpp \
    src/sni_extractor.cpp \
    src/types.cpp
7️⃣ Running
Basic:
./dpi_engine input.pcap output.pcap
With blocking rules:
./dpi_engine input.pcap output.pcap \
    --block-app YouTube \
    --block-ip 192.168.1.50 \
    --block-domain facebook
Multi-thread configuration:
./dpi_engine input.pcap output.pcap --lbs 2 --fps 4
