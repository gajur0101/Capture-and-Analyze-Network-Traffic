# Wireshark Display Filters – Cheatsheet

## Common Protocols
- HTTP: `http`
- TLS/HTTPS: `tls`
- DNS: `dns`
- TCP: `tcp`
- UDP: `udp`
- ICMP: `icmp`
- ARP: `arp`
- DHCP: `dhcp`

## TCP Handshake
- SYN: `tcp.flags.syn == 1 && tcp.flags.ack == 0`
- SYN/ACK: `tcp.flags.syn == 1 && tcp.flags.ack == 1`

## HTTP
- All requests: `http.request`
- GET: `http.request.method == "GET"`
- POST: `http.request.method == "POST"`

## DNS
- Queries: `dns.flags.response == 0`
- Responses: `dns.flags.response == 1`
- Specific domain: `dns.qry.name == "example.com"`

## TLS
- All handshakes: `tls.handshake`
- ClientHello: `tls.handshake.type == 1`
- ServerHello: `tls.handshake.type == 2`
