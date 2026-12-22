# GRE over IPsec with EIGRP – Site-to-Site VPN

## Objective

Configured a GRE over IPsec Site-to-Site VPN between two Cisco routers using IKEv1 Aggressive Mode and EIGRP dynamic routing.

The objective was to establish communication between two remote LAN networks, exchange routing information, secure GRE traffic using IPsec, and analyze packet encapsulation and encryption using Wireshark.

## 1. Network Topology

Two remote sites are connected through an ISP network.

![Network Topology](topology.jpeg)

| Parameter | Site-1 | Site-2 |
|---|---|---|
| LAN IP | 10.1.1.1 | 10.2.2.2 |
| Public IP | 11.1.1.1 | 12.1.1.2 |
| GRE Tunnel IP | 192.168.1.1 | 192.168.1.2 |
| Tunnel Interface | Tunnel 0 | Tunnel 0 |

## 2. GRE Tunnel Configuration

### What is GRE?

GRE (Generic Routing Encapsulation) is a tunnelling protocol that encapsulates one network-layer packet inside another IP packet.

It creates a virtual point-to-point connection between two routers over an existing IP network.

GRE supports multicast and broadcast traffic, making it useful for running dynamic routing protocols such as EIGRP through the tunnel.

However, GRE does not provide encryption or confidentiality.

### Site-1 Configuration

```cisco
interface tunnel 0
 tunnel source g0/0
 tunnel destination 12.1.1.2
 ip address 192.168.1.1 255.255.255.0
 no shutdown
```

### Site-2 Configuration

```cisco
interface tunnel 0
 tunnel source g0/0
 tunnel destination 11.1.1.1
 ip address 192.168.1.2 255.255.255.0
 no shutdown
```

## 3. EIGRP Configuration and Packet Analysis

### Why did we configure EIGRP?

After creating the GRE tunnel, we needed a routing protocol to exchange routes between Site-1 and Site-2.

EIGRP (Enhanced Interior Gateway Routing Protocol) is a dynamic routing protocol that allows routers to automatically learn remote network routes.

GRE provides the virtual connection, but it does not automatically exchange routing information. Therefore, we configured EIGRP to enable communication between the two LAN networks.

### Site-1 Configuration

```cisco
router eigrp 100
 network 10.1.1.0
 network 192.168.1.0
```

### Site-2 Configuration

```cisco
router eigrp 100
 network 10.2.2.0
 network 192.168.1.0
```

Both routers use AS number 100 and establish an EIGRP neighbor relationship through the GRE tunnel.

### EIGRP Packet Analysis Using Wireshark

After configuring EIGRP, we captured packets using Wireshark to understand how routers discover neighbors and exchange routing information.

**1. EIGRP Hello Packets**
- Used to discover and maintain EIGRP neighbor relationships.
- Sent to multicast address `224.0.0.10`.
- Allow routers to identify other EIGRP-enabled routers.

**2. EIGRP Acknowledgement (ACK)**
- Acknowledges received reliable EIGRP packets.
- Helps maintain reliable communication between EIGRP neighbors.

**3. EIGRP Update Packets**
- Used to exchange routing information between neighbors.
- Site-1 advertises its LAN network `10.1.1.0`.
- Site-2 advertises its LAN network `10.2.2.0`.
- Both routers learn the remote LAN routes.

### EIGRP Wireshark Capture

![EIGRP Packet Capture](EIGRP_PacketCapture.jpeg)

### Important Observation

EIGRP provides routing information but does not encrypt its packets by itself.

Although GRE encapsulates EIGRP packets, GRE does not encrypt them. Therefore, traffic travelling through GRE alone is not confidential.

This is why we later apply IPsec protection to the GRE tunnel.

### Verification Commands

```cisco
show ip eigrp neighbors
show ip route eigrp
show ip protocols
```

## 4. IPsec Configuration and Packet Analysis

### Why do we use IPsec?

After configuring GRE and EIGRP, both sites can communicate and exchange routing information.

However, GRE does not provide encryption, and EIGRP does not provide confidentiality.

To secure the communication travelling across the Internet, we use IPsec (Internet Protocol Security).

IPsec provides:

- **Confidentiality:** Encrypts data to prevent unauthorized access.
- **Integrity:** Helps detect packet modification.
- **Authentication:** Verifies the communicating peers.
- **Anti-replay protection:** Helps prevent replay attacks.

### How GRE over IPsec Works

1. GRE encapsulates the original IP packet.
2. IPsec encrypts and protects the entire GRE packet.
3. The encrypted GRE packet is transmitted over the Internet.
4. The receiving router decrypts the packet.
5. GRE encapsulation is removed, and the original packet is forwarded to its destination.

**In simple terms:**

GRE encapsulates the original packet → IPsec encrypts the entire GRE packet → Encrypted GRE traffic travels over the Internet.

### IPsec Parameters

| Parameter | Configuration |
|---|---|
| IKE Version | IKEv1 |
| Negotiation Mode | Aggressive Mode |
| Encryption | AES |
| Authentication | Pre-shared Key |
| Pre-shared Key | CISCO |
| Hash | SHA |
| DH Group | 15 |
| Lifetime | 86400 seconds |
| IPsec Protocol | ESP |
| Transform Set | TSET |

### Site-1 Configuration

```cisco
crypto isakmp policy 10
 encr aes
 authentication pre-share
 group 15
 hash sha
 lifetime 86400
!

crypto isakmp key CISCO address 12.1.1.2
!

crypto ipsec transform-set TSET esp-aes esp-sha-hmac
!

crypto ipsec profile IPSEC_PROFILE
 set transform-set TSET
!

interface tunnel 0
 tunnel protection ipsec profile IPSEC_PROFILE
```

### Site-2 Configuration

```cisco
crypto isakmp policy 10
 encr aes
 authentication pre-share
 group 15
 hash sha
 lifetime 86400
!

crypto isakmp key CISCO address 11.1.1.1
!

crypto ipsec transform-set TSET esp-aes esp-sha-hmac
!

crypto ipsec profile IPSEC_PROFILE
 set transform-set TSET
!

interface tunnel 0
 tunnel protection ipsec profile IPSEC_PROFILE
```

### Why is an IPsec ACL not required?

In traditional policy-based IPsec VPNs, a crypto ACL identifies interesting traffic that must be encrypted.

In our configuration, we use a route-based IPsec profile applied directly to Tunnel 0.

- Routing determines which traffic is sent through the tunnel.
- IPsec protects traffic travelling through the protected tunnel.
- A separate crypto ACL is not required.

### IPsec Packet Analysis Using Wireshark

After applying IPsec protection, we generated traffic between the two LAN networks and captured packets using Wireshark.

**Original ICMP packet:**

```text
Source:      10.1.1.1
Destination: 10.2.2.2
Protocol:    ICMP
```

**Public IP endpoints:**

```text
Source:      11.1.1.1
Destination: 12.1.1.2
```

**What happens to the packet?**

- The original ICMP packet is encapsulated by GRE.
- IPsec protects the GRE packet using ESP.
- The protected packet travels between the public IP addresses.
- The receiving router decrypts the packet and removes GRE encapsulation.
- The original ICMP packet is forwarded to the destination.

### Important Observation

Unlike unencrypted GRE traffic, the original ICMP and EIGRP information is protected inside the IPsec ESP payload.

The receiving router decrypts the packet before processing the original GRE-encapsulated traffic.

### Verification Commands

```cisco
show crypto isakmp sa
show crypto ipsec sa
show crypto ipsec profile
show crypto ipsec transform-set
```

## 5. Changing IPsec from Tunnel Mode to Transport Mode

After establishing IPsec protection, we changed the transform-set to Transport Mode on both routers.

### Why did we change to Transport Mode?

In IPsec Tunnel Mode, an additional outer IPv4 header is added to the protected packet.

In Transport Mode, the existing IP header is retained instead of adding the extra tunnel-mode IP header.

For IPv4, this saves approximately 20 bytes of IP header overhead compared with Tunnel Mode.

### Configuration on Both Sites

```cisco
crypto ipsec transform-set TSET esp-aes esp-sha-hmac
 mode transport
```

Both routers must use the same transform-set mode.

### Clear the Existing IPsec Session

After changing the mode, we cleared the existing IPsec Security Associations so that new ones could be negotiated.

On Site-1:

```cisco
clear crypto session
```

### Generate Traffic Again

We generated a new ping from Site-1 to Site-2 using the source address explicitly.

```cisco
ping 10.2.2.2 source 10.1.1.1
```

### Transport Mode Packet Analysis

After changing to Transport Mode, we captured the traffic again using Wireshark.

**Observations:**

- The additional 20-byte outer IPv4 header used in Tunnel Mode is eliminated.
- The existing IP header is retained.
- IPsec still protects the traffic.
- GRE encapsulation is still present.

Therefore, Transport Mode reduces IPsec overhead, but it does not remove the GRE header.

### Transport Mode Wireshark Capture

![Transport Mode Packet Capture](Transportmode.jpeg)

## 6. Moving to SVTI (Static Virtual Tunnel Interface)

### Why do we move to SVTI?

Although Transport Mode reduces the additional IPsec header overhead, GRE still adds its own encapsulation header.

To eliminate the GRE encapsulation overhead, we explore SVTI (Static Virtual Tunnel Interface).

### What is SVTI?

SVTI is a route-based IPsec VPN that uses a virtual tunnel interface.

Unlike GRE over IPsec, SVTI does not require a separate GRE header. Routing protocols such as EIGRP can operate directly over the IPsec virtual tunnel interface.

### GRE over IPsec vs SVTI

| Feature | GRE over IPsec | SVTI |
|---|---|---|
| GRE encapsulation | Required | Not required |
| IPsec encryption | Yes | Yes |
| Virtual tunnel interface | Yes | Yes |
| Dynamic routing | Supported | Supported |
| GRE header overhead | Present | Eliminated |

**Key takeaway:** Moving to SVTI eliminates the need for GRE encapsulation while retaining IPsec protection and dynamic routing capabilities.

## 7. Verification Commands

### GRE and EIGRP

```cisco
show interface tunnel 0
show ip eigrp neighbors
show ip route eigrp
show ip route
```

### IPsec

```cisco
show crypto isakmp sa
show crypto ipsec sa
show crypto ipsec profile
show crypto ipsec transform-set
```

### Connectivity Testing

```cisco
ping 192.168.1.2
ping 10.2.2.2 source 10.1.1.1
```

## 8. Key Learnings

- Configured a GRE tunnel between two remote sites.
- Understood how GRE encapsulates original IP packets.
- Configured EIGRP to exchange LAN routes through the GRE tunnel.
- Captured and analyzed EIGRP Hello, ACK and routing Update packets using Wireshark.
- Understood that EIGRP provides routing but not encryption.
- Configured IKEv1 Aggressive Mode using a pre-shared key.
- Applied IPsec protection to the GRE tunnel using an IPsec profile.
- Understood how IPsec encrypts and protects GRE traffic.
- Analyzed IPsec ESP packet encapsulation using Wireshark.
- Understood why a separate crypto ACL is not required with this tunnel protection profile.
- Compared IPsec Tunnel Mode and Transport Mode.
- Observed the reduction in packet overhead when switching to Transport Mode.
- Understood how SVTI eliminates the need for GRE encapsulation.

## Conclusion

Successfully configured a GRE over IPsec Site-to-Site VPN using IKEv1 Aggressive Mode and EIGRP.

Established dynamic routing between two remote LAN networks, secured GRE traffic using IPsec and analyzed EIGRP, ICMP and IPsec packets using Wireshark.

Also compared IPsec Tunnel Mode and Transport Mode to understand packet overhead reduction and explored SVTI as an alternative route-based IPsec design that eliminates GRE encapsulation.
