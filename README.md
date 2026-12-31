# Network Reconnaissance using Kali Linux

**A Practical Ethical Hacking Project**

## Overview
This project demonstrates network reconnaissance using Kali Linux. It focuses on gathering publicly available DNS information, identifying target IP addresses, examining DNS records, and testing basic network connectivity.

## Objective
- Identify target IP addresses.
- Perform DNS enumeration.
- Collect domain information.
- Identify DNS records such as A, AAAA, NS, MX, SOA and TXT.
- Test network and port connectivity.
- Document reconnaissance findings.

## Target Information
- **Target Domain:** scanme.nmap.org
- **Target IPv4:** 45.33.32.156
- **Target IPv6:** 2600:3c01::f03c:91ff:fe18:bb2f

## Tools Used
- Kali Linux
- nslookup
- WHOIS
- DIG
- DNSRecon
- cURL
- Netcat (nc)
- Ping
- IP Route

## Reconnaissance Activities

1. DNS Lookup
2. WHOIS Lookup
3. DNS Record Enumeration
4. DNSRecon Scanning
5. HTTP/HTTPS Connectivity Testing
6. Port Connectivity Testing
7. ICMP Connectivity Testing
8. Network Route Analysis

## Key Findings
- Successfully identified IPv4 and IPv6 addresses.
- Discovered domain nameservers and DNS records.
- Identified MX and TXT records.
- Internet connectivity was verified.
- Target connectivity tests on ports 22, 80 and 443 timed out.
- Target ICMP requests received no response.

**Note:** Connection timeouts do not confirm that ports are closed or that the target is offline.

## Project Structure

```text
Network-Reconnaissance-Kali-Linux/
│
├── README.md
├── results/
│   └── scan-results.txt
│
└── screenshots/
```

## Results
Detailed reconnaissance findings and command outputs are documented in:

`results/scan-results.txt`

## Disclaimer
This project is intended for educational purposes and authorized security testing only. Always obtain proper permission before performing reconnaissance against any target.

## Author
**Himanshu**

GitHub: [Himanshu-x78](https://github.com/Himanshu-x78)
