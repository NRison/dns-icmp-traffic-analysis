# Quick Protocol Reference

## DNS — Domain Name System

DNS translates human-readable domain names, such as `www.example.com`, into IP addresses that computers use to communicate.

- **Common port:** 53
- **Transport:** Commonly UDP; TCP is also used in some circumstances.
- **Role in this incident:** The client needed DNS resolution before it could connect to the website.

## UDP — User Datagram Protocol

UDP is a transport-layer protocol. It is connectionless and has low overhead.

- **Role in this incident:** The DNS query shown in the exercise used UDP port 53.
- **Important note:** UDP itself does not guarantee delivery or establish a connection.

## ICMP — Internet Control Message Protocol

ICMP carries network control and error messages.

- **Role in this incident:** ICMP Destination Unreachable messages reported that the destination UDP port was unreachable.
- **Important note:** This is an error report, not a successful DNS response and not an ICMP echo reply.

## How the protocols relate

1. The client asks DNS to resolve a domain name.
2. The DNS query is sent using UDP to destination port 53.
3. The observed exchange returns an ICMP Destination Unreachable (port unreachable) error.
4. The client does not receive the DNS answer needed to resolve the domain.

## Troubleshooting vocabulary

- **Port is listening:** An application or service is accepting traffic on a particular port.
- **Port unreachable:** An error indicates that the destination port could not be reached. The packet capture alone may not establish the exact reason.
- **DNS resolution:** The process of looking up a domain name and obtaining its associated IP address.
- **Root cause:** The underlying reason an incident occurred, which may require more evidence than the initial packet capture.
