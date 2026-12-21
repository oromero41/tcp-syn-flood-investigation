# TCP SYN Flood — Incident Investigation

**Network security · Incident response · Availability**

A travel agency's website stopped responding. The monitoring alert and abnormal TCP SYN traffic indicated a suspected denial-of-service (DoS) attack.

## The problem

```mermaid
flowchart LR
    A["Excessive SYN requests"] --> B["Incomplete handshakes"]
    B --> C["Pending connection queue fills"]
    C --> D["Website timeout"]
    classDef danger fill:#ffe4e6,stroke:#e11d48,color:#881337
    class A,B,C,D danger
```

| Evidence | Finding |
| --- | --- |
| Browser connection timeout | Service disruption |
| High volume of SYN packets | Suspected TCP SYN flood |
| Unfamiliar apparent source IP | Attribution unverified |

**Impact:** Employees cannot search travel packages; customers may lose access to promotions.

## The solution

| Immediate containment | Long-term prevention |
| --- | --- |
| Temporarily isolate affected server | Implement SYN cookies or SYN proxy |
| Block observed source IP | Tune connection rate limits |
| Verify service recovery | Monitor abnormal traffic and use upstream protection |

A single IP block is temporary; source IP addresses can be spoofed.

## Interactive demo

Open [index.html](index.html) locally in your browser, or enable **GitHub Pages** to present the simulation online.

- **Normal traffic:** SYN → SYN-ACK → ACK.
- **SYN flood:** See the illustrative connection queue fill and the website time out.
- **Enable protection:** See how SYN cookies avoid allocating pending state for unanswered SYNs.

<details>
<summary>Case scope and technical references</summary>

Educational case study from the Google Cybersecurity Professional Certificate, *Connect and Protect: Networks and Network Security*. The scenario did not include raw packet captures or measured volumes. The simulation is conceptual and sends no network traffic. DDoS and attacker identity are not confirmed.

- [RFC 9293 — TCP three-way handshake](https://www.rfc-editor.org/rfc/rfc9293.html#section-3.5)
- [RFC 4987 — SYN flood and mitigations](https://datatracker.ietf.org/doc/html/rfc4987)

</details>

**Oscar Romero** · BSc (Hons) Computing
