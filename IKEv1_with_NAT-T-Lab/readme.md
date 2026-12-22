# IKEv1 Site-to-Site IPsec VPN with NAT Traversal (NAT-T)

## 1. Project Overview

This project demonstrates the configuration of a policy-based Site-to-Site IPsec VPN using IKEv1 with NAT Traversal (NAT-T).

The lab connects two remote sites through an ISP network. Site-A is located behind a NAT router, which translates its private IP address into an externally reachable address.

NAT-T allows IPsec traffic to pass through NAT by encapsulating ESP packets inside UDP port 4500.

## 2. Tools and Technologies

- EVE-NG
- Cisco IOSv Routers
- IKEv1 (Internet Key Exchange Version 1)
- IPsec
- NAT and Static NAT
- NAT Traversal (NAT-T)
- Wireshark

## 3. Network Topology and IP Addressing

### IP Addressing Table

| Device | Interface | IP Address |
|---|---|---|
| Site-A | G0/0 | 172.16.1.1/24 |
| Site-A | Loopback1 | 10.1.1.1/24 |
| Site-A_WAN_Edge | G0/0 | 11.1.1.11/24 |
| Site-A_WAN_Edge | G0/1 | 172.16.1.11/24 |
| ISP | G0/0 | 11.1.1.10/24 |
| ISP | G0/1 | 12.1.1.10/24 |
| Site-2 | G0/0 | 12.1.1.2/24 |
| Site-2 | Loopback1 | 10.2.2.2/24 |

### NAT Address Translation

| Description | IP Address |
|---|---|
| Inside Local | 172.16.1.1 |
| Inside Global | 100.1.1.1 |

The NAT router translates Site-A's address `172.16.1.1` into `100.1.1.1`.

## 4. Basic Router Configuration

### 4.1 Site-A

```cisco
hostname Site-A
no ip domain lookup

interface Loopback1
 ip address 10.1.1.1 255.255.255.0

interface GigabitEthernet0/0
 ip address 172.16.1.1 255.255.255.0
 no shutdown

ip route 0.0.0.0 0.0.0.0 172.16.1.11
```

### 4.2 Site-A_WAN_Edge

```cisco
hostname Site-A_WAN_Edge
no ip domain lookup

interface GigabitEthernet0/0
 ip address 11.1.1.11 255.255.255.0
 no shutdown

interface GigabitEthernet0/1
 ip address 172.16.1.11 255.255.255.0
 no shutdown

ip route 0.0.0.0 0.0.0.0 11.1.1.10
```

### 4.3 ISP

```cisco
hostname ISP
no ip domain lookup

interface GigabitEthernet0/0
 ip address 11.1.1.10 255.255.255.0
 no shutdown

interface GigabitEthernet0/1
 ip address 12.1.1.10 255.255.255.0
 no shutdown

ip route 100.1.1.1 255.255.255.255 11.1.1.11
```

### 4.4 Site-2

```cisco
hostname Site-2
no ip domain lookup

interface GigabitEthernet0/0
 ip address 12.1.1.2 255.255.255.0
 no shutdown

interface Loopback1
 ip address 10.2.2.2 255.255.255.0

ip route 0.0.0.0 0.0.0.0 12.1.1.10
```

## 5. NAT Configuration

Static NAT was configured on Site-A_WAN_Edge to translate Site-A's private IP address into an externally reachable address.

```cisco
interface GigabitEthernet0/1
 ip nat inside

interface GigabitEthernet0/0
 ip nat outside

ip nat inside source static 172.16.1.1 100.1.1.1
```

### 5.1 NAT-T Port Forwarding

Static UDP mappings were configured to forward IKE and NAT-T traffic to Site-A.

```cisco
ip nat inside source static udp 172.16.1.1 500 100.1.1.1 500

ip nat inside source static udp 172.16.1.1 4500 100.1.1.1 4500
```

- UDP 500: IKE negotiation.
- UDP 4500: NAT Traversal traffic and encapsulated ESP.

### 5.2 Verify NAT

```cisco
show ip nat translations
show ip nat statistics
```

The following static mappings were observed:

- `172.16.1.1` → `100.1.1.1`
- UDP 500 forwarding
- UDP 4500 forwarding

## 6. IKEv1 and IPsec Configuration

### 6.1 Site-A Configuration

#### IKEv1 Phase 1

```cisco
crypto isakmp policy 10
 encryption aes
 hash sha
 authentication pre-share
 group 15
 lifetime 86400

crypto isakmp key CISCO address 12.1.1.2

crypto isakmp nat keepalive 20
```

#### IPsec Phase 2

```cisco
crypto ipsec transform-set TSET esp-aes esp-sha-hmac
 mode tunnel
```

#### Interesting Traffic ACL

```cisco
access-list 100 permit ip host 10.1.1.1 host 10.2.2.2
```

#### Crypto Map

```cisco
crypto map CMAP 10 ipsec-isakmp
 set peer 12.1.1.2
 set transform-set TSET
 match address 100
```

#### Apply Crypto Map

```cisco
interface GigabitEthernet0/0
 crypto map CMAP
```

### 6.2 Site-2 Configuration

#### IKEv1 Phase 1

```cisco
crypto isakmp policy 10
 encryption aes
 hash sha
 authentication pre-share
 group 15
 lifetime 86400

crypto isakmp key CISCO address 100.1.1.1

crypto isakmp nat keepalive 20
```

#### IPsec Phase 2

```cisco
crypto ipsec transform-set TSET esp-aes esp-sha-hmac
 mode tunnel
```

#### Interesting Traffic ACL

```cisco
access-list 100 permit ip host 10.2.2.2 host 10.1.1.1
```

#### Crypto Map

```cisco
crypto map CMAP 10 ipsec-isakmp
 set peer 100.1.1.1
 set transform-set TSET
 match address 100
```

#### Apply Crypto Map

```cisco
interface GigabitEthernet0/0
 crypto map CMAP
```

## 7. Connectivity Testing

The VPN connection was tested by generating interesting traffic from Site-A to Site-2.

```cisco
ping 10.2.2.2 source 10.1.1.1
```

An initial ping success rate of 80% was observed.

The initial packet loss can occur while the IKE and IPsec Security Associations are being negotiated.

## 8. Wireshark Packet Capture

Wireshark was used to capture and analyse the VPN traffic generated during the Site-to-Site IPsec VPN connectivity test.

### Wireshark Capture

<img src="IKEv1_with_NAT-T-Lab/Wireshark_Capture.jpeg" alt="Wireshark VPN traffic capture" width="900">

## 9. IKEv1 Main Mode – Messages 1 and 2

IKEv1 Main Mode consists of six messages. The first two messages initiate the negotiation between the initiator and responder.

**Observations:**

- Both messages use UDP source and destination port **500**.
- Message 1 is sent by the initiator to begin IKE negotiation.
- The initiator SPI is generated and remains unchanged during the exchange.
- The responder SPI is initially zero in Message 1.
- In Message 2, the responder generates its SPI, which becomes non-zero.
- The responder sends its Security Association proposal in response to the initiator.

### Main Mode Messages 1 and 2

<img src="IKEv1_with_NAT-T-Lab/mm_msg1n2.jpeg" alt="IKEv1 Main Mode messages 1 and 2" width="900">

## 10. IKEv1 Main Mode – Messages 3 and 4

Messages 3 and 4 exchange Diffie-Hellman key information, nonces and NAT Detection payloads.

**Observations:**

- The peers exchange Diffie-Hellman public values through the Key Exchange (KE) payload.
- Nonce values (Ni and Nr) are exchanged to provide freshness and contribute to key generation.
- NAT Detection (NAT-D) payloads are included to identify whether address or port translation has occurred.
- NAT-D hashes are calculated using IP addresses, UDP ports and IKE SPIs.
- A mismatch in the NAT-D hashes indicates that NAT has been detected.
- This helps the peers identify that communication is passing through a NAT device.

### Main Mode Messages 3 and 4

<img src="IKEv1_with_NAT-T-Lab/mm_msg3n4.jpg" alt="IKEv1 Main Mode messages 3 and 4 showing NAT detection" width="900">

## 11. IKEv1 Main Mode – Messages 5 and 6

Messages 5 and 6 complete the Main Mode negotiation by exchanging encrypted identity and authentication information.

**Observations:**

- The source and destination UDP ports change from **500 to 4500** after NAT detection.
- This indicates that NAT Traversal has been detected and enabled.
- Both messages contain encrypted identity and authentication information.
- ISAKMP stands for **Internet Security Association and Key Management Protocol**. It provides the framework used by IKEv1 to establish and manage the IKE Security Association.
- IKE messages are carried over UDP 4500 after NAT detection.
- NAT-T also allows ESP data packets to be encapsulated inside UDP 4500 so that IPsec traffic can traverse the NAT device.

### Configuration Note

The existing IKEv1 and IPsec VPN configuration remains the same as in the previous Site-to-Site VPN lab. NAT-T is negotiated automatically when NAT is detected. There is no need to change the IKE policy, IPsec transform set or crypto map specifically to enable NAT-T.

The NAT router does require the appropriate NAT translation and UDP port forwarding configuration.

## 12. IKEv1 Quick Mode

After Main Mode completes and the IKE Security Association is established, Quick Mode is used to negotiate the IPsec Security Associations.

**Observations:**

- Quick Mode consists of three encrypted messages.
- It negotiates the IPsec Security Associations used to protect data traffic.
- It establishes the IPsec encryption and authentication parameters.
- The negotiated IPsec SAs protect the interesting traffic between the two sites.
- When NAT-T is active, ESP data is encapsulated in UDP port 4500.

## 13. Conclusion

This lab demonstrates a policy-based Site-to-Site IPsec VPN using IKEv1 with NAT Traversal.

It covers static NAT, UDP port forwarding, IKEv1 Phase 1 negotiation, IPsec Phase 2 configuration, crypto maps, interesting traffic ACLs and Wireshark packet analysis.

The packet captures demonstrate the IKEv1 Main Mode exchange, NAT detection and the transition to UDP port 4500.

Overall, this project provides practical experience in understanding how IPsec VPNs operate when one VPN endpoint is located behind a NAT device.
