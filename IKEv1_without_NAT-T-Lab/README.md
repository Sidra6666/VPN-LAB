# IKEv1 Policy-Based Site-to-Site IPsec VPN (Without NAT-T)

## 1. Project Overview

This project demonstrates the configuration and packet-level analysis of an IKEv1 Policy-Based Site-to-Site IPsec VPN between two different networks using Cisco routers in EVE-NG.

The VPN allows two geographically separate networks (Site-1 and Site-2) to communicate securely over an ISP network.

The lab focuses on understanding the IKEv1 negotiation process, including all six messages of Main Mode and all three messages of Quick Mode, followed by ESP packet encapsulation and encryption.

Wireshark is used to capture and analyse the IKE negotiation and ESP traffic.

### Technologies and Tools

- EVE-NG – Network emulation and lab environment
- Cisco IOS – Router configuration
- IKEv1 / ISAKMP – VPN key management and negotiation
- IPsec ESP – Data encryption and integrity protection
- Wireshark – Packet capture and protocol analysis

---

## 2. Network Topology

The lab consists of three routers:

1. Site-1 – First VPN gateway.
2. Site-2 – Second VPN gateway.
3. ISP – Intermediate network connecting both VPN gateways.

### IP Addressing Table

| Device | Interface | IP Address | Subnet Mask |
|---|---|---|---|
| Site-1 | G0/0 | 11.1.1.1 | 255.255.255.0 |
| Site-1 | Loopback 1 | 10.1.1.1 | 255.255.255.0 |
| ISP | G0/0 | 11.1.1.10 | 255.255.255.0 |
| ISP | G0/1 | 12.1.1.10 | 255.255.255.0 |
| Site-2 | G0/0 | 12.1.1.2 | 255.255.255.0 |
| Site-2 | Loopback 1 | 10.2.2.2 | 255.255.255.0 |

### Topology Diagram

img src 

The ISP router provides connectivity between the two VPN gateways. The IPsec tunnel is established between Site-1 and Site-2.

---

## 3. Router Configurations

### 3.1 Site-1 Configuration

Site-1 acts as the first VPN gateway.

```cisco
enable
configure terminal

line console 0
logging synchronous

no ip domain lookup

hostname Site-1

interface gigabitEthernet 0/0
ip address 11.1.1.1 255.255.255.0
no shutdown

interface loopback 1
ip address 10.1.1.1 255.255.255.0

ip route 0.0.0.0 0.0.0.0 11.1.1.10

end
write memory
```

**Configuration explanation:**

- G0/0 is the outside interface connecting Site-1 to the ISP.
- Loopback 1 represents the internal Site-1 network.
- The default route forwards unknown destination traffic towards the ISP.

### 3.2 Site-2 Configuration

Site-2 acts as the second VPN gateway.

```cisco
enable
configure terminal

line console 0
logging synchronous

no ip domain lookup

hostname Site-2

interface gigabitEthernet 0/0
ip address 12.1.1.2 255.255.255.0
no shutdown

interface loopback 1
ip address 10.2.2.2 255.255.255.0

ip route 0.0.0.0 0.0.0.0 12.1.1.10

end
write memory
```

**Configuration explanation:**

- G0/0 is the outside interface connecting Site-2 to the ISP.
- Loopback 1 represents the internal Site-2 network.
- The default route forwards unknown destination traffic towards the ISP.

### 3.3 ISP Configuration

The ISP router provides connectivity between both VPN gateways.

```cisco
enable
configure terminal

line console 0
logging synchronous

no ip domain lookup

hostname ISP

interface gigabitEthernet 0/0
ip address 11.1.1.10 255.255.255.0
no shutdown

interface gigabitEthernet 0/1
ip address 12.1.1.10 255.255.255.0
no shutdown

end
write memory
```

**Configuration explanation:**

- G0/0 connects the ISP to Site-1.
- G0/1 connects the ISP to Site-2.
- Both networks are directly connected to the ISP router, so no additional static route is required for communication between them.

---

## 4. Understanding IKEv1 Phase 1 – Main Mode

IKEv1 Phase 1 establishes a secure and authenticated communication channel called the IKE Security Association (IKE SA).

Main Mode consists of six messages exchanged between the initiator and responder.

The six messages are exchanged in three pairs.

### Message 1 and Message 2 – SA Negotiation

**Message 1: Initiator → Responder**

The initiator sends its ISAKMP security association proposals.

These proposals contain parameters such as:

- Encryption algorithm
- Hash/integrity algorithm
- Authentication method
- Diffie-Hellman group
- SA lifetime

**Message 2: Responder → Initiator**

The responder examines the received proposals and selects an acceptable security policy.

It sends the selected proposal back to the initiator.

**Core functionality:**

Both peers negotiate the security parameters that will be used to establish the IKE SA.

*Insert Wireshark screenshots of Main Mode Messages 1 and 2 here.*

### Message 3 and Message 4 – Diffie-Hellman Key Exchange

**Message 3: Initiator → Responder**

The initiator sends:

- Diffie-Hellman public value (KE)
- Initiator nonce (Ni)

**Message 4: Responder → Initiator**

The responder sends:

- Diffie-Hellman public value (KE)
- Responder nonce (Nr)

**Core functionality:**

Both peers independently calculate a shared secret using the Diffie-Hellman key exchange.

The shared secret itself is never transmitted over the network.

The nonce values contribute freshness and help prevent replay of old exchanges.

The exchanged material is also used in deriving the IKE keying material.

*Insert Wireshark screenshots of Main Mode Messages 3 and 4 here.*

### Message 5 and Message 6 – Peer Authentication

**Message 5: Initiator → Responder**

The initiator sends its identity and authentication information.

**Message 6: Responder → Initiator**

The responder sends its identity and authentication information.

These messages are encrypted using the keys derived during the previous exchange.

**Core functionality:**

Both VPN peers authenticate each other.

After successful authentication, the IKE Phase 1 negotiation is complete and the IKE SA is established.

*Insert Wireshark screenshots of Main Mode Messages 5 and 6 here.*

---

## 5. IKEv1 Phase 2 – Quick Mode

After completing Phase 1, the peers proceed to Phase 2.

IKEv1 Quick Mode establishes the IPsec Security Associations (IPsec SAs) that will protect actual network traffic.

Quick Mode consists of three messages.

Unlike the first four Main Mode messages, Quick Mode exchanges take place inside the protected IKE SA.

### Quick Mode Message 1

**Initiator → Responder**

The initiator proposes IPsec security parameters.

The message can contain:

- IPsec SA proposals
- ESP encryption and integrity parameters
- SPI values
- Nonce (Ni)
- Traffic selectors/identifiers

If Perfect Forward Secrecy (PFS) is configured, an additional Diffie-Hellman exchange can also take place.

### Quick Mode Message 2

**Responder → Initiator**

The responder selects an acceptable IPsec proposal and responds with its corresponding parameters, including its SPI and nonce.

### Quick Mode Message 3

**Initiator → Responder**

The initiator sends the final confirmation to complete the Quick Mode negotiation.

### Core functionality

Quick Mode establishes the IPsec SAs required to protect traffic between Site-1 and Site-2.

IPsec normally uses separate unidirectional SAs for inbound and outbound traffic.

*Insert Wireshark screenshots of Quick Mode Messages 1, 2 and 3 here.*

---

## 6. ESP – Encapsulating Security Payload

After successful IKE Phase 1 and Phase 2 negotiations, ESP protects the actual data traffic travelling through the VPN.

ESP provides:

- Confidentiality through encryption.
- Data integrity and authentication when an integrity algorithm is configured.
- Replay protection through sequence numbers and anti-replay mechanisms.

### ESP Packet Structure

An ESP packet contains:

1. ESP Header
   - Security Parameters Index (SPI)
   - Sequence Number

2. Encrypted Payload
   - Protected IP packet data in tunnel mode.

3. ESP Trailer
   - Padding
   - Pad Length
   - Next Header

4. Authentication Data
   - Integrity check value, when integrity protection is configured.

### What happens to the traffic?

When Site-1 sends traffic to Site-2:

1. The original packet is selected by the IPsec policy.
2. ESP encapsulates and protects the packet.
3. The encrypted packet travels through the ISP network.
4. Site-2 receives the ESP packet.
5. Site-2 verifies and decrypts the packet.
6. The original traffic is forwarded to its destination.

### Wireshark Analysis

*Insert Wireshark screenshot showing ESP packets here.*

**Important observation:**

Because this lab does not use NAT Traversal (NAT-T), ESP traffic is carried directly using IP protocol number 50.

It is not encapsulated inside UDP port 4500.

IKE negotiation normally uses UDP port 500.

---

## 7. NAT-T vs No NAT-T

NAT-T stands for Network Address Translation Traversal.

It allows IPsec traffic to pass through NAT devices by encapsulating ESP packets inside UDP.

In this lab:

- NAT-T is not required.
- ESP is transported directly using IP protocol 50.
- IKE uses UDP port 500.
- No UDP 4500 encapsulation is required.

---

## 8. Wireshark Packet Analysis

Wireshark is used to observe and analyse the IKEv1 negotiation and ESP traffic.

The following packet exchanges are examined:

| Exchange | Messages | Purpose |
|---|---|---|
| Main Mode | 1 and 2 | Security Association negotiation |
| Main Mode | 3 and 4 | Diffie-Hellman exchange and nonce exchange |
| Main Mode | 5 and 6 | Encrypted peer authentication |
| Quick Mode | 1, 2 and 3 | IPsec SA negotiation |
| ESP | Data packets | Encrypted data communication |

### Useful Wireshark Display Filters

```text
isakmp
```
Displays ISAKMP/IKE packets.

```text
esp
```
Displays ESP packets.

```text
udp.port == 500
```
Displays IKE traffic using UDP port 500.

```text
ip.proto == 50
```
Displays ESP traffic.

*Insert packet captures and analysis screenshots here.*

---

## 9. Verification Commands

The following Cisco commands can be used to verify the VPN configuration and status.

```cisco
show crypto isakmp policy
```
Displays configured IKEv1 Phase 1 policies.

```cisco
show crypto isakmp sa
```
Displays the IKE Security Association status.

```cisco
show crypto ipsec sa
```
Displays IPsec SA information, including ESP packet counters.

```cisco
show crypto map
```
Displays the configured crypto map.

```cisco
show ip interface brief
```
Displays interface IP addresses and operational status.

```cisco
show ip route
```
Displays the routing table.

---

## 10. Project Learning Outcomes

Through this lab, the following concepts are explored:

- Understanding policy-based Site-to-Site IPsec VPNs.
- Configuring Cisco routers for VPN connectivity.
- Understanding IKEv1 Phase 1 Main Mode.
- Analysing all six Main Mode messages.
- Understanding Diffie-Hellman key exchange and nonce values.
- Understanding peer authentication.
- Analysing the three Quick Mode messages.
- Understanding IPsec Security Associations and SPIs.
- Understanding ESP packet structure and encryption.
- Analysing IKE and ESP packets using Wireshark.
- Understanding why NAT-T is not required in this topology.

---


## Conclusion

This project demonstrates the establishment of a policy-based Site-to-Site IPsec VPN using IKEv1.

It explores the complete negotiation process, from the initial ISAKMP security association proposal to Diffie-Hellman key exchange, peer authentication, Quick Mode negotiation and finally ESP-protected data communication.

Wireshark packet analysis provides visibility into the VPN negotiation and helps explain how secure communication is established between two separate networks over an ISP infrastructure.
