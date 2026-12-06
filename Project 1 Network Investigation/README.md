Project 1: Network Connectivity & HTTP Investigation

Project Overview:
This project investigates basic network configuration, routing, connectivity and HTTP communication from a Kali Linux virtual machine running in VMware Workstation.
The exercises use standard Linux networking commands to inspect the network interface, identify the route used to reach another network, test connectivity to the local gateway and inspect the HTTP response returned by a web server.
These activities are foundational to SOC and IT support work. Before investigating suspicious network activity, an analyst needs to understand how a host is connected, how traffic is routed and how to interpret basic network responses.

Lab Environment:
Operating system: Kali Linux
Virtualisation platform: VMware Workstation
Environment: Personal virtual laboratory
Command-line interface: Linux Terminal / Bash
External web destination: `tryhackme.com`

Project Modules:

Module 1 — Network Interface and IP Configuration
Command
```bash
ip a
```
Recorded observations
Network interface: `eth0`.
Interface type: Virtual Ethernet interface.
A private IPv4 address was assigned; the exact address is omitted from this public report.
Prefix: `/24`.
The MAC address was observed in the lab but is omitted from the public report.
The command displays network interfaces and address information, including interface state, MAC addresses, IPv4 and IPv6 addresses, and prefix lengths.

Module 2 — Routing Table Investigation
Command
```bash
ip route
```
Recorded observations
A default route was present.
A private gateway address was identified; the exact address is omitted.
A connected local subnet route was present.
The route used the virtual Ethernet interface.
The routing table explains where the host sends traffic when no more specific route matches the destination.

Module 3 — Network Connectivity Testing
Command
```bash
ping -c 4 <gateway-IP>
```
The original command used the gateway address identified in the routing investigation. The private gateway address is represented here as a placeholder.
Recorded results
Packets transmitted: 4.
Packets received: 4.
Packet loss: 0%.
Average round-trip time: approximately 0.582 ms.
The result indicates successful ICMP reachability to the gateway during the four-packet test. It does not prove that every application or network service is working.

Module 4 — HTTP Response Investigation
Command
```bash
curl -I https://tryhackme.com
```
Recorded observations
HTTP status: `HTTP/2 200`.
Content-Type: `text/html`.
Server: `Vercel`.
`Strict-Transport-Security` was present.
`X-Powered-By` indicated Next.js.
`X-Vercel-Cache` reported `HIT`.
A `Set-Cookie` header was present; cookie values are not reproduced.
The `curl -I` command requests response headers using an HTTP HEAD request. The successful status indicates that the server handled the request; it does not establish that the website is free from vulnerabilities.

Repository Structure
```text
Project 1/
├── README.md
├── Documentation/
│   └── Project 1 Technical Report.docx
└── Screenshots/
    ├── Module 1 - Network Interface and IP Configuration/
    ├── Module 2 - Routing Table Investigation/
    ├── Module 3 - Network Connectivity Testing/
    └── Module 4 - HTTP Response Investigation/
```
Overall Findings
P01-F01 — Network interface: The Kali VM had an `eth0` interface with private IPv4 configuration and a `/24` prefix.
P01-F02 — Routing: A default route through a private gateway was present.
P01-F03 — Connectivity: Four ICMP requests to the gateway received replies, with 0% packet loss and approximately 0.582 ms average round-trip time.
P01-F04 — HTTP response: The HTTP HEAD request to `tryhackme.com` returned HTTP/2 200 and response headers.

Conclusion
This project provided practical experience investigating network configuration and connectivity from a Kali Linux virtual machine running in VMware Workstation. The exercises covered interface and IP configuration, routing, ICMP reachability and HTTP response inspection.
The results showed that the virtual machine had a configured Ethernet interface and default route, received all four ICMP replies from its gateway with no packet loss, and successfully received an HTTP/2 200 response from tryhackme.com to a HEAD request.
Together, these activities establish a foundation for network troubleshooting and help develop the ability to interpret basic network evidence—an important starting point for further SOC analyst training.

Repository Structure
```text
Project 1/
├── README.md
├── Documentation/
│   └── Project 1 Technical Report.docx
└── Screenshots/
    ├── Module 1 - Network Interface and IP Configuration/
    ├── Module 2 - Routing Table Investigation/
    ├── Module 3 - Network Connectivity Testing/
    └── Module 4 - HTTP Response Investigation/
```