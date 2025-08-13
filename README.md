# Task 5 – Capture & Analyze Network Traffic (Wireshark)

## Objective
Capture live packets, identify protocols, export the capture to `.pcap`.

---

## Steps to Perform

1. **Install Wireshark (Ubuntu/Debian)**
   ```bash
   sudo apt update
   sudo apt install wireshark
   sudo usermod -aG wireshark $USER

Log out and back in to apply permissions.

2. Start capturing

Open Wireshark.

Double-click your active interface (wlan0 for Wi-Fi, eth0 for Ethernet).

3. Generate traffic

Visit: http://testphp.vulnweb.com and https://web.dev  (any doamin)

Or run in terminal:
ping -c 4 google.com
nslookup bing.com

4. Stop after ~1 minute

Click the red stop button.

5. Filter by protocol

Use filters like dns, http, tcp, udp, icmp, tls (full list in filters-cheatsheet.md).

6. Identify protocols

Check via Statistics → Protocol Hierarchy.

7. Export capture

File → Save As… → Format: Wireshark/tcpdump - pcap (*.pcap) → Name: capture.pcap

