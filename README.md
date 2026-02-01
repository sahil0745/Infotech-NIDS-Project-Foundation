# Project 1: NIDS Foundation & Setup (Month 1)

## Overview
This project addresses the foundational setup of a Network Intrusion Detection System (NIDS) using Snort. It covers the installation, environment configuration (Ubuntu on WSL), and basic traffic monitoring capabilities.

## Deliverables
- **Installation Report**: Documentation of Snort installation and version verification.
- **Configuration**: Basic `snort.conf` setup for local network monitoring.
- **Traffic Analysis**: Logs demonstrating successful capture of ICMP (Ping) traffic.

## Setup Instructions
1. Install Ubuntu (WSL).
2. Install Snort (`sudo apt-get install snort`).
3. specific network interface in `snort.conf`.
4. Run in console mode: `snort -i eth0 -c /etc/snort/snort.conf -A console`.

## Simulated Attacks
- **Ping Flood**: A basic connectivity test to verify Snort is seeing traffic.
  - Command: `ping -t <ip_address>`
  - Result: Snort generates alert logs for ICMP traffic.
