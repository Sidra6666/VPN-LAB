# IKEv2 GRE Route-Based Site-to-Site VPN

## 1. Project Overview

This project demonstrates the implementation of an IKEv2 GRE Route-Based Site-to-Site VPN connecting two remote networks through an ISP network.

The VPN uses GRE (Generic Routing Encapsulation) to establish a logical tunnel between two sites and IPsec to encrypt and protect the traffic travelling through the tunnel.

IKEv2 is used for secure peer authentication and security association establishment.

The project also covers packet-level analysis of VPN communication, including IKEv2 negotiation, GRE encapsulation, IPsec ESP traffic and ICMP connectivity testing.

### Technologies and Protocols

- Cisco IOS
- IKEv2 (Internet Key Exchange Version 2)
- GRE (Generic Routing Encapsulation)
- IPsec (Internet Protocol Security)
- ESP (Encapsulating Security Payload)
- Static Routing
- Wireshark
- ICMP

## 2. Network Topology

The network consists of three routers:

1. **Site-1 Router:** Represents the first organization's network.
2. **ISP Router:** Connects both remote sites through the public network.
3. **Site-2 Router:** Represents the second organization's network.

Site-1 and Site-2 establish a GRE tunnel protected by IPsec using IKEv2.

### Network Diagram
### Network Diagram

![IKEv2 GRE Route-Based Site-to-Site VPN](topology.jpeg)

### IP Addressing Table

| Device | Interface | IP Address | Network |
|---|---|---|---|
| Site-1 | Gi0/0 | 11.1.1.1/24 | 11.1.1.0/24 |
| ISP | Gi0/0 | 11.1.1.10/24 | 11.1.1.0/24 |
| ISP | Gi0/1 | 12.1.1.10/24 | 12.1.1.0/24 |
| Site-2 | Gi0/0 | 12.1.1.2/24 | 12.1.1.0/24 |
| Site-1 | Tunnel0 | 192.168.1.1/24 | 192.168.1.0/24 |
| Site-2 | Tunnel0 | 192.168.1.2/24 | 192.168.1.0/24 |
| Site-1 | Gi0/1 | 10.1.1.1/24 | 10.1.1.0/24 |
| Site-2 | Gi0/1 | 10.2.2.2/24 | 10.2.2.0/24 |

**Note:** The LAN interfaces Gi0/1 are assumed because the LAN interface labels are not visible in the supplied topology.

## 3. Network Configuration

### Step 1: Configure Site-1 Router

Configure the WAN interface and LAN interface.

```cisco
enable
configure terminal

hostname SITE-1

interface GigabitEthernet0/0
 description WAN-TO-ISP
 ip address 11.1.1.1 255.255.255.0
 no shutdown
 exit

interface GigabitEthernet0/1
 description SITE-1-LAN
 ip address 10.1.1.1 255.255.255.0
 no shutdown
 exit
```

### Step 2: Configure ISP Router

The ISP router connects both sites and provides the underlay network for VPN communication.

```cisco
enable
configure terminal

hostname ISP

interface GigabitEthernet0/0
 description CONNECTION-TO-SITE-1
 ip address 11.1.1.10 255.255.255.0
 no shutdown
 exit

interface GigabitEthernet0/1
 description CONNECTION-TO-SITE-2
 ip address 12.1.1.10 255.255.255.0
 no shutdown
 exit
```

Both WAN networks are directly connected to the ISP router.

### Step 3: Configure Site-2 Router

```cisco
enable
configure terminal

hostname SITE-2

interface GigabitEthernet0/0
 description WAN-TO-ISP
 ip address 12.1.1.2 255.255.255.0
 no shutdown
 exit

interface GigabitEthernet0/1
 description SITE-2-LAN
 ip address 10.2.2.2 255.255.255.0
 no shutdown
 exit
```

## 4. IKEv2 and IPsec Configuration on Site-1

IKEv2 establishes the security association between the VPN peers and handles authentication and cryptographic negotiation.

### Step 4.1: Configure IKEv2 Proposal

```cisco
crypto ikev2 proposal IKEV2-PROPOSAL
 encryption aes-cbc-256
 integrity sha256
 group 14
 exit
```

### Step 4.2: Configure IKEv2 Policy

```cisco
crypto ikev2 policy IKEV2-POLICY
 proposal IKEV2-PROPOSAL
 exit
```

### Step 4.3: Configure IKEv2 Keyring

```cisco
crypto ikev2 keyring VPN-KEYRING
 peer SITE-2
  address 12.1.1.2
  pre-shared-key local VPN12345
  pre-shared-key remote VPN12345
 exit
```

### Step 4.4: Configure IKEv2 Profile

```cisco
crypto ikev2 profile IKEV2-PROFILE
 match identity remote address 12.1.1.2 255.255.255.255
 identity local address 11.1.1.1
 authentication remote pre-share
 authentication local pre-share
 keyring local VPN-KEYRING
 exit
```

### Step 4.5: Configure IPsec Transform Set

```cisco
crypto ipsec transform-set GRE-TRANSFORM esp-aes 256 esp-sha256-hmac
 mode transport
```

Transport mode protects the GRE packets while retaining the GRE tunnel structure.

### Step 4.6: Configure IPsec Profile

```cisco
crypto ipsec profile GRE-IPSEC-PROFILE
 set transform-set GRE-TRANSFORM
 set ikev2-profile IKEV2-PROFILE
 exit
```

## 5. Configure GRE Tunnel on Site-1

```cisco
interface Tunnel0
 description GRE-TUNNEL-TO-SITE-2
 ip address 192.168.1.1 255.255.255.0
 tunnel source GigabitEthernet0/0
 tunnel destination 12.1.1.2
 tunnel mode gre ip
 tunnel protection ipsec profile GRE-IPSEC-PROFILE
 no shutdown
 exit
```

### Configure Static Routing on Site-1

```cisco
ip route 10.2.2.0 255.255.255.0 192.168.1.2
```

This route directs traffic destined for the Site-2 LAN through the GRE tunnel.

## 6. IKEv2 and IPsec Configuration on Site-2

The Site-2 configuration mirrors Site-1, with the peer addresses reversed.

### Step 6.1: Configure IKEv2 Proposal

```cisco
crypto ikev2 proposal IKEV2-PROPOSAL
 encryption aes-cbc-256
 integrity sha256
 group 14
 exit
```

### Step 6.2: Configure IKEv2 Policy

```cisco
crypto ikev2 policy IKEV2-POLICY
 proposal IKEV2-PROPOSAL
 exit
```

### Step 6.3: Configure IKEv2 Keyring

```cisco
crypto ikev2 keyring VPN-KEYRING
 peer SITE-1
  address 11.1.1.1
  pre-shared-key local VPN12345
  pre-shared-key remote VPN12345
 exit
```

### Step 6.4: Configure IKEv2 Profile

```cisco
crypto ikev2 profile IKEV2-PROFILE
 match identity remote address 11.1.1.1 255.255.255.255
 identity local address 12.1.1.2
 authentication remote pre-share
 authentication local pre-share
 keyring local VPN-KEYRING
 exit
```

### Step 6.5: Configure IPsec Transform Set

```cisco
crypto ipsec transform-set GRE-TRANSFORM esp-aes 256 esp-sha256-hmac
 mode transport
```

### Step 6.6: Configure IPsec Profile

```cisco
crypto ipsec profile GRE-IPSEC-PROFILE
 set transform-set GRE-TRANSFORM
 set ikev2-profile IKEV2-PROFILE
 exit
```

## 7. Configure GRE Tunnel on Site-2

```cisco
interface Tunnel0
 description GRE-TUNNEL-TO-SITE-1
 ip address 192.168.1.2 255.255.255.0
 tunnel source GigabitEthernet0/0
 tunnel destination 11.1.1.1
 tunnel mode gre ip
 tunnel protection ipsec profile GRE-IPSEC-PROFILE
 no shutdown
 exit
```

### Configure Static Routing on Site-2

```cisco
ip route 10.1.1.0 255.255.255.0 192.168.1.1
```

This route directs traffic destined for the Site-1 LAN through the GRE tunnel.

## 8. VPN Verification

After configuring both site routers, the following commands can be used to verify the VPN.

### Check Interface Status

```cisco
show ip interface brief
```

Displays the status and IP addresses of the router interfaces.

### Check GRE Tunnel Status

```cisco
show interface tunnel 0
```

Displays the GRE tunnel status and interface information.

### Check IKEv2 Security Association

```cisco
show crypto ikev2 sa
```

Displays the IKEv2 security association between the VPN peers.

### Check IPsec Security Association

```cisco
show crypto ipsec sa
```

Displays the IPsec security associations, encryption information, and packet counters.

### Check Routing Table

```cisco
show ip route
```

Verifies the static routes configured for communication between both private networks.

### Test GRE Tunnel Connectivity

From Site-1:

```cisco
ping 192.168.1.2
```

From Site-2:

```cisco
ping 192.168.1.1
```

### Test Site-to-Site Connectivity

From Site-1:

```cisco
ping 10.2.2.2
```

From Site-2:

```cisco
ping 10.1.1.1
```

Successful ping responses indicate that traffic can travel between the two private networks.

## 9. Wireshark Packet Capture and Analysis

Wireshark is used to inspect the packets exchanged during VPN establishment and data transmission.

The packet analysis focuses on IKEv2 negotiation, IPsec ESP encryption, GRE encapsulation and ICMP connectivity testing.

### 9.1 IKEv2 Negotiation

When Site-1 initiates communication with Site-2, IKEv2 negotiation takes place between the two VPN peers.

**Source:** 11.1.1.1

**Destination:** 12.1.1.2

**Protocol:** UDP

**Port:** 500

Wireshark display filter:

```wireshark
udp.port == 500
```

Packets to observe:

- IKE_SA_INIT Request
- IKE_SA_INIT Response
- IKE_AUTH Request
- IKE_AUTH Response

**Explanation:**

- IKE_SA_INIT negotiates cryptographic algorithms and establishes initial key material.
- IKE_AUTH authenticates the VPN peers using the configured pre-shared key.
- The IKE security association and the initial IPsec Child SA are established.

This process allows both routers to establish a secure relationship before protected traffic is exchanged.

### 9.2 IPsec ESP Encrypted Traffic

After IKEv2 negotiation, IPsec protects the GRE tunnel traffic using Encapsulating Security Payload (ESP).

Wireshark display filter:

```wireshark
esp
```

Expected packet information:

| Field | Description |
|---|---|
| Source IP | 11.1.1.1 |
| Destination IP | 12.1.1.2 |
| Protocol | ESP |
| Protocol Number | 50 |
| SPI | Security Parameters Index |
| Sequence Number | ESP packet sequence number |

**Explanation:**

ESP encrypts and protects the GRE packets before they travel through the ISP network.

The original private network traffic is not visible as readable payload on the WAN interface because it is encrypted by IPsec.

### 9.3 GRE Tunnel Traffic

GRE provides the logical tunnel between Site-1 and Site-2.

Tunnel addressing:

| Site | Tunnel IP |
|---|---|
| Site-1 | 192.168.1.1 |
| Site-2 | 192.168.1.2 |

Wireshark display filter:

```wireshark
gre
```

**Explanation:**

GRE encapsulates the original network packets so that traffic from one private network can travel through the tunnel to the other private network.

In this configuration, GRE is protected by IPsec using the configured IPsec profile.

On the physical WAN interface, the GRE packets are normally visible as encrypted ESP traffic rather than directly readable GRE packets.

### 9.4 ICMP Connectivity Testing

ICMP ping testing is used to verify communication between the two private networks.

From Site-1:

```cisco
ping 10.2.2.2
```

From Site-2:

```cisco
ping 10.1.1.1
```

Wireshark display filter:

```wireshark
icmp
```

Expected traffic:

| Source | Destination | Packet |
|---|---|---|
| 10.1.1.1 | 10.2.2.2 | ICMP Echo Request |
| 10.2.2.2 | 10.1.1.1 | ICMP Echo Reply |

**Explanation:**

The ICMP packets are used to test connectivity between the two sites.

On a LAN-side capture, the original ICMP Echo Request and Echo Reply can be inspected.

On the WAN interface, the same communication is protected inside ESP packets.

### 9.5 Useful Wireshark Display Filters

| Purpose | Display Filter |
|---|---|
| IKEv2 | `isakmp` |
| UDP 500 | `udp.port == 500` |
| NAT Traversal | `udp.port == 4500` |
| ESP | `esp` |
| GRE | `gre` |
| ICMP | `icmp` |
| Site-1 WAN | `ip.addr == 11.1.1.1` |
| Site-2 WAN | `ip.addr == 12.1.1.2` |

Combined VPN traffic filter:

```wireshark
udp.port == 500 || udp.port == 4500 || esp || gre
```

### 9.6 Relationship Between Router Configuration and Packet Analysis

| Router Configuration | Packet-Level Observation |
|---|---|
| IKEv2 Proposal | Negotiated encryption and integrity algorithms |
| IKEv2 Policy | IKEv2 negotiation |
| IKEv2 Keyring | Peer authentication credentials |
| IKEv2 Profile | IKE authentication and peer identification |
| IPsec Transform Set | ESP encryption and integrity protection |
| IPsec Profile | IPsec protection applied to GRE tunnel |
| GRE Tunnel0 | Encapsulated site-to-site traffic |
| Static Routing | Traffic directed through the GRE tunnel |

### 9.7 Packet Capture Observations

The following observations are expected during the experiment:

1. IKEv2 packets are exchanged between the VPN peers.
2. IKEv2 establishes the security association and negotiates cryptographic parameters.
3. ESP packets carry encrypted GRE traffic through the ISP network.
4. Original private network traffic is protected from direct inspection on the WAN interface.
5. ICMP testing verifies connectivity between the two private networks.
6. IPsec encapsulation and decapsulation counters increase when traffic passes through the tunnel.

## 10. Troubleshooting

| Problem | Possible Solution |
|---|---|
| GRE tunnel is down | Check WAN connectivity and tunnel destination |
| IKEv2 SA is not established | Verify pre-shared keys and IKEv2 profiles |
| IPsec SA is not established | Check transform-set and IPsec profile |
| Tunnel ping fails | Check tunnel addresses and interface status |
| LAN connectivity fails | Verify static routes and LAN interfaces |
| ESP packets are not visible | Generate traffic and verify IPsec SA |
| No IKEv2 packets are visible | Check WAN connectivity and capture interface |

### Useful Debugging Commands

```cisco
debug crypto ikev2 protocol
debug crypto ikev2 error
debug crypto ipsec
```

Disable debugging after troubleshooting:

```cisco
undebug all
```

## 11. Expected Results

After successful configuration and verification:

- Both WAN interfaces should be operational.
- GRE Tunnel0 should become operational.
- IKEv2 security associations should be established.
- IPsec security associations should be active.
- ESP packets should be visible on the WAN capture.
- Traffic should successfully pass between both private networks.
- IPsec encapsulation and decapsulation counters should increase.

## 12. Conclusion

Successfully configured an IKEv2 GRE Route-Based Site-to-Site VPN connecting two remote networks through an ISP router.

The project demonstrates the implementation of GRE tunnelling, IKEv2 peer authentication, IPsec encryption, static routing and packet-level traffic analysis.

The combination of GRE and IPsec provides a secure communication channel between the two private networks while protecting data travelling through the ISP network.

### Key Learning Outcomes

- Understanding Site-to-Site VPN architecture.
- Configuring IKEv2 security associations.
- Implementing GRE tunnelling.
- Configuring IPsec encryption using ESP.
- Understanding transport mode IPsec protection.
- Configuring static routing through a VPN tunnel.
- Analysing IKEv2 and ESP traffic using Wireshark.
- Verifying secure communication using ICMP and router commands.

**Project Outcome:** Established a GRE over IPsec Site-to-Site VPN using IKEv2 to enable secure communication between Site-1 (10.1.1.0/24) and Site-2 (10.2.2.0/24).



**Security Note:** `VPN12345` is used as an example pre-shared key for lab purposes only. Use a strong, unique secret for real deployments.
