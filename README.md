# Project 01 — Network Traffic Analysis & Protocol Investigation

**Author:** Caturalmahesa  
**Category:** Network Security | SOC Analyst  
**Environment:** Kali Linux  
**Tool:** Wireshark 4.6.6  
**Status:** Completed

## Project Overview

This project focuses on practical network traffic analysis using Wireshark. The objective is to identify network protocols, inspect DNS queries and responses, understand TCP connection establishment, and analyze TLS and QUIC communication.

The analysis was performed using packet captures from my own lab environment.

## Objectives

- Identify DNS queries and responses.
- Analyze TCP 3-Way Handshake.
- Inspect TLS 1.3 handshake records.
- Identify QUIC traffic.
- Analyze TCP port 443 communication.
- Interpret Protocol Hierarchy statistics.

## Tools & Environment

| Component | Details |
|---|---|
| Operating System | Kali Linux |
| Packet Analyzer | Wireshark 4.6.6 |
| Network Interface | eth0 |

## Practical Analysis

### 1. DNS Traffic Analysis

Display filter:

```text
dns
```

Observed DNS queries and responses between the local device and DNS resolver.

### 2. TCP 3-Way Handshake

Display filter:

```text
tcp
```

Identified the following TCP flags:

1. SYN
2. SYN-ACK
3. ACK

These packets demonstrated the TCP connection establishment process.

### 3. TLS 1.3 Analysis

Display filter:

```text
tls.handshake
```

Observed TLS records including Client Hello, Server Hello, Change Cipher Spec, and Application Data.

### 4. QUIC Identification

QUIC Initial and Handshake packets were observed in the capture.

QUIC uses UDP transport and incorporates TLS 1.3 security mechanisms.

### 5. Protocol Hierarchy

Display filter:

```text
tcp.port == 443
```

Observed statistics:

| Metric | Result |
|---|---:|
| Total Packets | 9,952 |
| Total Bytes | 8,885,426 |
| TLS Packets | 3,798 |
| TLS Packet Percentage | 38.2% |
| TLS Byte Percentage | 93.8% |

These statistics apply only to the filtered TCP port 443 traffic.

## Findings

- DNS queries and responses were successfully identified.
- TCP 3-Way Handshake was observed.
- TLS 1.3 communication was identified.
- QUIC traffic was detected.
- TLS accounted for a substantial portion of bytes in the filtered TCP port 443 traffic.

No clear malicious activity was established from the packets reviewed.

## Skills Practiced

- Network packet analysis
- DNS investigation
- TCP protocol analysis
- TLS traffic inspection
- QUIC identification
- Protocol statistics interpretation
- Technical documentation

## Conclusion

This project provided practical experience in network traffic analysis using Wireshark and strengthened my understanding of common network protocols from a defensive security perspective.

**Project 01 — Completed.**

## Project Evidence

Practical screenshots are available in the [`Screenshots/`](Screenshots/) directory.

## Final Report

Read the complete technical report:

[Final Report — Network Traffic Analysis](Final-Report-Project-01-Network-Traffic-Analysis.pdf)
