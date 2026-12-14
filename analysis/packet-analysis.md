# Packet Analysis: DNS Requests and ICMP Errors

## Objective

Analyze the exercise's tcpdump output to determine why clients could not access `www.yummyrecipesforme.com`.

## Network details from the exercise

| Item | Value |
|---|---|
| Domain requested | `yummyrecipesforme.com` |
| Client IP | `192.51.100.15` |
| DNS server IP | `203.0.113.2` |
| DNS port | UDP 53 |
| First recorded timestamp | `13:24:32.192571` |

## Observations

1. The client sent a DNS query requesting an A record for `yummyrecipesforme.com`.
2. The query was directed to the DNS server at `203.0.113.2` using UDP port 53.
3. The capture then showed ICMP error messages from the DNS server indicating `udp port 53 unreachable`.
4. The exercise showed repeated attempts/errors.

## Interpretation

DNS translates a domain name into an IP address so that a client can locate the destination host. UDP port 53 is commonly used for DNS queries.

The ICMP Destination Unreachable (port unreachable) messages indicate that the DNS request could not reach an available service at the destination UDP port. As a result, the client could not successfully resolve the domain name using that DNS server.

## What the capture establishes

- A DNS query was made for the requested domain.
- The query used UDP port 53.
- ICMP Destination Unreachable messages reported that UDP port 53 was unreachable.
- DNS resolution did not complete successfully in the observed exchange.

## What the capture does not establish

The capture alone does not prove the underlying root cause. It does not conclusively establish whether the DNS service was stopped, misconfigured, bound to a different interface, or blocked by a firewall or another network control.

Those possibilities require additional checks on the DNS server and network path.

## Answers to the exercise questions

### 1. What happened?

The client's DNS request for `yummyrecipesforme.com` was unsuccessful because the DNS server's UDP port 53 was unreachable.

### 2. What error was observed?

The capture showed an ICMP Destination Unreachable (port unreachable) message reporting `udp port 53 unreachable`. This is not an ICMP echo reply.

### 3. What is port 53 used for?

Port 53 is the standard DNS service port. DNS resolves human-readable domain names into IP addresses. DNS commonly uses UDP and can also use TCP in some circumstances.

### 4. What could have caused the issue?

The immediate issue was that DNS requests could not reach the service on UDP port 53. Possible underlying causes include a DNS service failure, server misconfiguration, or network filtering. The capture does not identify which cause occurred. An expired web certificate would not explain this particular DNS port-unreachable error because DNS resolution failed before a normal HTTPS connection could be established.

### 5. When did the incident occur?

The first recorded attempt in the exercise occurred at `13:24:32.192571`, or 1:24:32.192571 PM.

### 6. How did the IT team become aware?

The IT department became aware of the incident after receiving multiple complaints from clients who were unable to access the website.

### 7. What actions did IT take?

The IT department used a network analysis tool, tcpdump, to capture and examine network traffic. They also attempted to access the website themselves to reproduce the problem and document the communication between the client and the DNS server.

### 8. What were the key findings?

The investigation found that DNS requests were being sent to the DNS server at `203.0.113.2` over UDP port 53. The server returned ICMP Destination Unreachable messages indicating that UDP port 53 was unreachable. As a result, clients could not successfully complete DNS resolution.

### 9. What was a likely cause?

A likely cause was that the DNS server was unavailable, improperly configured, or not accepting DNS requests on UDP port 53. Further investigation would be needed to confirm the root cause.
