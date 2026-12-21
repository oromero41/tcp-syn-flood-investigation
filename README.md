# TCP SYN Flood Investigation

**Network Security · Incident Response · Availability**

A simulated cybersecurity investigation into a travel agency's website outage caused by a suspected TCP SYN flood.

## Interactive demo

[![Launch Interactive Demo](https://img.shields.io/badge/Launch-Interactive%20Demo-2ea44f?style=for-the-badge)](https://oromero41.github.io/tcp-syn-flood-investigation/)

[Open the live simulation](https://oromero41.github.io/tcp-syn-flood-investigation/) and explore three scenarios:

| Scenario | What happens |
| --- | --- |
| **Normal traffic** | SYN → SYN-ACK → ACK establishes a connection. |
| **SYN flood** | Incomplete connections fill the pending queue and legitimate users time out. |
| **Protection enabled** | SYN cookies defer connection-state allocation until a valid ACK arrives. |

## The problem

The monitoring system reported a web server issue. The website timed out, and network traffic contained an unusually high volume of TCP SYN requests from an unfamiliar apparent IP address.

```mermaid
flowchart TD
    A["Excessive SYN requests"] --> B["Incomplete connections"]
    B --> C["Connection queue saturated"]
    C --> D["Legitimate users time out"]
    classDef incident fill:#ffe4e6,stroke:#e11d48,color:#881337
    class A,B,C,D incident
```

**Finding:** Suspected TCP SYN flood (DoS). Employees cannot search vacation packages; customers may lose access to promotions.

## The solution

| Immediate response | Long-term protection |
| --- | --- |
| Temporarily take the server offline | Enable SYN cookies or SYN proxy |
| Block the observed source IP | Tune connection rate limits |
| Test service recovery (recommended) | Monitor traffic and use upstream DoS protection |

Blocking an IP alone is insufficient because source addresses can be spoofed.

## Skills demonstrated

TCP/IP fundamentals · Traffic analysis · Incident classification · Containment · Mitigation planning

<details>
<summary>Case scope and technical references</summary>

This is an educational case study based on the Google Cybersecurity Professional Certificate, *Connect and Protect: Networks and Network Security*. No raw packet captures or measured traffic volumes were supplied. The simulation is illustrative, sends no network traffic, and does not confirm a distributed attack or attacker identity.

- [RFC 9293 — TCP three-way handshake](https://www.rfc-editor.org/rfc/rfc9293.html#section-3.5)
- [RFC 4987 — SYN flooding attacks and mitigations](https://datatracker.ietf.org/doc/html/rfc4987)

</details>

---

**Oscar Romero** · BSc (Hons) Computing
