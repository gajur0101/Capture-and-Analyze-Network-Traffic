# Task 5 – Network Protocol Analysis Report
 
**Tool:** Wireshark
**Capture file:** `capture.pcap`

---

## 1) Environment
- OS: Debian / Windows
- Interface captured: _wlan0 / eth0_
- Traffic generated: _Visited http://testphp.vulnweb.com/, https://web.dev/learn/testing; pinged google.com; ran nslookup bing.com

---

## 2) Protocol Summary
(Find counts via `Statistics → Protocol Hierarchy`)

| Protocol | Layer       | Purpose            | Packet Count | Example Frame # |
|----------|-------------|--------------------|--------------|-----------------|
| DNS      | Application | Name resolution    | 90           | Frame 9         |
| HTTP     | Application | Web (plaintext)    | 12           | Frame 20        |
| TCP      | Transport   | Reliable delivery  | 1707         | Frame 4         |
| TLS      | Security    | Encrypted traffic  | 719          | Frame 28        |
| ICMP     | Network     | Ping               | 8            | Frame 3890      |

---

## 3) Packet Evidence
### DNS
- Query: `www.acunetix.com`  
- Response: 104.18.11.224

### HTTP
- Method: GET  
- Host: testphp.vulnweb.com
- Visible plaintext headers

### TCP
- 3-way handshake (SYN, SYN/ACK, ACK)

### TLS
- ClientHello / ServerHello

### ICMP
- Echo request & reply

---

## 4) Observations
- DNS queries reveal visited domains.
- HTTP requests are readable; HTTPS traffic is encrypted.
- TCP shows connection establishment before data transfer.

---

## 5) Conclusion
_Short summary of what the capture shows about your network activity._
