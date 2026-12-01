# Ticket 001: Network Connectivity Troubleshooting

## Issue Reported
A network connectivity test was performed to determine whether the Mac could communicate with its local router and external network destinations.

## Environment
- Device: MacBook
- Operating System: macOS
- Tool: Terminal
- Network Interface: en0

## Troubleshooting Steps

### 1. External IP Connectivity

Command:
`ping -c 4 8.8.8.8`

Results:
- Packets transmitted: 4
- Packets received: 4
- Packet loss: 0%
- Average response time: 18.526 ms

Finding: Successfully communicated with Google's public IP address.

### 2. Local Router Connectivity

Command:
`ping -c 4 192.168.1.1`

Results:
- Packets transmitted: 4
- Packets received: 4
- Packet loss: 0%
- Average response time: 58.913 ms

Finding: Successfully communicated with the local router. Response times varied during the test.

### 3. IP Configuration

Commands:
- `ipconfig getifaddr en0`
- `netstat -nr | grep default`

Results:
- Local IPv4 Address: 192.168.1.39
- Default Gateway: 192.168.1.1
- Network Interface: en0

Finding: Identified the Mac's local IP address and default gateway.

### 4. DNS Resolution

Command:
`nslookup google.com`

DNS Server:
`2603:6082:c940:1f::1`

Results:
- Successfully resolved google.com.
- Received multiple IPv4 addresses.
- DNS query returned a non-authoritative answer.

Finding: DNS resolution was successful.

### 5. Domain Connectivity

Command:
`ping -c 4 google.com`

Results:
- Domain: google.com
- Resolved IP: 142.250.105.113
- Packets transmitted: 4
- Packets received: 4
- Packet loss: 0%
- Average response time: 55.971 ms

Finding: Successfully resolved the domain and communicated with the returned IP address.

## Overall Resolution

All five networking tests completed successfully. The Mac demonstrated successful communication with its local router and external network destinations. IP configuration and DNS resolution were also verified.

No connectivity failure was identified during these tests.

## Skills Demonstrated
- Network troubleshooting
- IPv4 addressing
- Default gateway identification
- DNS resolution
- ICMP connectivity testing
- macOS Terminal
- Command-line interface (CLI)
- Network diagnostics
- Interpreting network statistics

## Evidence

Screenshots are stored in the `02-Screenshots` folder:

1. `Ticket-001-Ping-Test.png`
2. `Ticket-001-Network-Connectivity-Tests.png`
3. `Ticket-001-IP-Configuration.png`
4. `Ticket-001-DNS-Lookup.png`
5. `Ticket-001-Domain-Connectivity.png`