# DNS / ICMP Traffic Analysis

This is my beginner basic network troubleshooting case study using `tcpdump` to investigate why clients could not access `www.yummyrecipesforme.com`.

## Project overview 

Multiple clients reported that they could not reach the website. During investigation, the network capture showed DNS requests being sent to a DNS server, followed by ICMP Destination Unreachable messages indicating that UDP port 53 could not be reached.

This project documents the troubleshooting process, the packet-level findings, and a likely explanation. It distinguishes observed evidence from conclusions that would require additional investigation.

## Scenario

- **Affected website:** `www.yummyrecipesforme.com`
- **Client IP shown in the exercise:** `192.51.100.15`
- **DNS server IP shown in the exercise:** `203.0.113.2`
- **DNS service port:** UDP port 53
- **First recorded incident timestamp:** `13:24:32.192571` (1:24:32.192571 PM, 24-hour timestamp converted to 12-hour time)

> The IP addresses and domain are reproduced from the training exercise. This is a documentation case study, not a claim about a real production incident.

## Key finding

The capture showed a DNS query for `yummyrecipesforme.com` followed by ICMP Destination Unreachable messages reporting `udp port 53 unreachable`. The clients therefore could not successfully complete DNS resolution through the DNS server shown in the capture.

The capture supports the conclusion that UDP port 53 was unreachable. It does **not**, by itself, prove why. A DNS service failure, server configuration issue, or network filtering could be investigated as possible causes. This is what I discovered via Google and stating my own assumptions and what info I received back. 

## Repository contents - For more info

- `analysis/packet-analysis.md` — packet observations and technical interpretation.
- `analysis/incident-report.md` — concise incident report.
- `docs/protocol-reference.md` — beginner reference for DNS, UDP, and ICMP.
- `evidence/README.md` — instructions for adding the original tcpdump screenshot.

## Evidence

`tcpdump-capture.png`
<img width="902" height="448" alt="tcpdump-capture" src="https://github.com/user-attachments/assets/95346703-5aad-4ae6-a984-9e3d812be633" />



## Skills demonstrated - New skills I used/picked up during the log interpretation

- Basic packet analysis
- DNS and ICMP protocol recognition
- Understanding transport ports
- Interpreting network error messages
- Separating observed evidence from hypotheses
- Writing an incident summary

## Tools

- Kali Linux (exercise environment)
- `tcpdump` (packet capture and analysis)

## Learning takeaway

When troubleshooting connectivity, identify the stage that failed. In this case, the evidence points to DNS resolution failing before the browser could proceed with the normal connection to the website. Hopefully my log reading skills and further identification of issues will improve!
