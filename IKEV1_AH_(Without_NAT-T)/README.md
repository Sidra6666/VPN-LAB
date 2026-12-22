# IKEv1 Policy-Based Site-to-Site IPsec VPN Using AH (Without NAT-T)

## 1. Project Overview

This project demonstrates the configuration of an IKEv1 Policy-Based Site-to-Site IPsec VPN using Authentication Header (AH), without NAT Traversal (NAT-T).

The VPN connects two remote sites through an ISP router. Both VPN endpoints use pre-shared key authentication and AH-SHA-HMAC for packet authentication and integrity.

The project also demonstrates VPN tunnel verification using Cisco IOS commands and packet analysis using Wireshark.

### Project Objectives

- Configure IKEv1 Phase 1 (ISAKMP).
- Configure pre-shared key authentication.
- Configure AES encryption for IKE Phase 1.
- Configure Diffie-Hellman Group 15.
- Configure IPsec Phase 2 using AH-SHA-HMAC.
- Configure a policy-based VPN using Crypto ACL.
- Configure and apply Crypto Maps.
- Establish a VPN tunnel between two sites.
- Verify Phase 1 and Phase 2.
- Capture and observe AH packets using Wireshark.
- Clear and re-establish VPN security associations.

## 2. Network Topology

The topology consists of three routers:

1. Site-1 – First VPN endpoint.
2. ISP – Connects both VPN sites.
3. Site-2 – Second VPN endpoint.

### Network Topology Diagram

![IKEv1 Site-to-Site VPN Topology](TOPOLOGY.jpeg)

*Figure 1: Network topology showing Site-1, ISP and Site-2.*

### IP Addressing Table

| Device | Interface | IP Address | Subnet Mask |
|---|---|---|---|
| Site-1 | G0/0 | 11.1.1.1 | 255.255.255.0 |
| Site-1 | Loopback 1 | 10.1.1.1 | 255.255.255.0 |
| ISP | G0/0 | 11.1.1.10 | 255.255.255.0 |
| ISP | G0/1 | 12.1.1.10 | 255.255.255.0 |
| Site-2 | G0/0 | 12.1.1.2 | 255.255.255.0 |
| Site-2 | Loopback 1 | 10.2.2.2 | 255.255.255.0 |

### VPN Parameters

| Parameter | Value |
|---|---|
| VPN Type | Policy-Based Site-to-Site |
| IKE Version | IKEv1 |
| IKE Mode | Main Mode |
| Authentication | Pre-Shared Key |
| Pre-Shared Key | CISCO |
| IKE Encryption | AES |
| Hash | SHA |
| DH Group | 15 |
| IKE Lifetime | 86400 seconds |
| IPsec Protocol | AH |
| Transform Set | TSET |
| Crypto Map | CMAP |
| Crypto ACL | 100 |
| NAT-T | Not configured |
| Aggressive Mode | Not used |

## 3. Basic Router Configurations

### A. Site-1 Configuration

```cisco
enable
configure terminal
!
line con 0
logging synchronous
!
no ip domain lookup
!
hostname Site-1
!
interface g0/0
ip address 11.1.1.1 255.255.255.0
no shutdown
!
interface l1
ip address 10.1.1.1 255.255.255.0
!
ip route 0.0.0.0 0.0.0.0 11.1.1.10
!
end
!
write
```

### B. Site-2 Configuration

```cisco
enable
configure terminal
!
line con 0
logging synchronous
!
no ip domain lookup
!
hostname Site-2
!
interface g0/0
ip address 12.1.1.2 255.255.255.0
no shutdown
!
interface l1
ip address 10.2.2.2 255.255.255.0
!
ip route 0.0.0.0 0.0.0.0 12.1.1.10
!
end
!
write
```

### C. ISP Configuration

```cisco
enable
configure terminal
!
line con 0
logging synchronous
!
no ip domain lookup
!
hostname ISP
!
interface g0/0
ip address 11.1.1.10 255.255.255.0
no shutdown
!
interface g0/1
ip address 12.1.1.10 255.255.255.0
no shutdown
!
end
!
write
```

## 4. IKEv1 VPN Configuration

### A. Site-1 VPN Configuration

#### Phase 1 – ISAKMP Policy

```cisco
configure terminal
!
crypto isakmp policy 10
encr aes
authentication pre-share
group 15
hash sha
lifetime 86400
!
crypto isakmp key CISCO address 12.1.1.2
!
```

#### Phase 2 – IPsec Transform Set

```cisco
crypto ipsec transform-set TSET ah-sha-hmac
!
```

This command configures AH-SHA-HMAC as the IPsec transform set.

#### Interesting Traffic – Crypto ACL

```cisco
access-list 100 permit ip host 10.1.1.1 host 10.2.2.2
!
```

#### Crypto Map Configuration

```cisco
crypto map CMAP 10 ipsec-isakmp
set peer 12.1.1.2
set transform-set TSET
match address 100
!
```

#### Apply Crypto Map

```cisco
interface g0/0
crypto map CMAP
!
end
!
write
```

### B. Site-2 VPN Configuration

#### Phase 1 – ISAKMP Policy

```cisco
configure terminal
!
crypto isakmp policy 10
encr aes
authentication pre-share
group 15
hash sha
lifetime 86400
!
crypto isakmp key CISCO address 11.1.1.1
!
```

#### Phase 2 – IPsec Transform Set

```cisco
crypto ipsec transform-set TSET ah-sha-hmac
!
```

The same transform-set command is entered on both Site-1 and Site-2 so that the IPsec parameters match.

#### Interesting Traffic – Crypto ACL

```cisco
access-list 100 permit ip host 10.2.2.2 host 10.1.1.1
!
```

#### Crypto Map Configuration

```cisco
crypto map CMAP 10 ipsec-isakmp
set peer 11.1.1.1
set transform-set TSET
match address 100
!
```

#### Apply Crypto Map

```cisco
interface g0/0
crypto map CMAP
!
end
!
write
```

## 5. Understanding IKEv1 Phase 1 and Phase 2

### Phase 1 – IKE / ISAKMP

Phase 1 establishes an authenticated and encrypted IKE Security Association between the two VPN peers.

The following parameters are negotiated:

- AES encryption.
- SHA hashing.
- Pre-shared key authentication.
- Diffie-Hellman Group 15.
- Lifetime of 86400 seconds.

**IKEv1 Main Mode is used in this project. Aggressive Mode is not configured or used.**

Main Mode uses six messages to establish the IKE Phase 1 Security Association.

### Phase 2 – IPsec

Phase 2 establishes the IPsec Security Association to protect interesting traffic between the two sites.

The configured transform set is:

```cisco
crypto ipsec transform-set TSET ah-sha-hmac
```

AH provides:

- Authentication.
- Data integrity.
- Protection against packet modification.
- No payload encryption.

### Interesting Traffic

Site-1:

```cisco
access-list 100 permit ip host 10.1.1.1 host 10.2.2.2
```

Site-2:

```cisco
access-list 100 permit ip host 10.2.2.2 host 10.1.1.1
```

The ACL identifies traffic that must be protected by the VPN.

## 6. Clearing the VPN Tunnel

After configuring the VPN on both sites, clear the existing security associations to force fresh negotiation.

Run the following commands on Site-1 and Site-2:

```cisco
clear crypto isakmp sa
clear crypto ipsec sa
```

These commands clear the existing IKE and IPsec Security Associations.

Generate interesting traffic again to trigger VPN negotiation.

```cisco
ping 10.2.2.2 source 10.1.1.1
```

The tunnel should renegotiate when matching traffic is generated.

## 7. VPN Tunnel Verification

The VPN tunnel is verified using two important Cisco IOS commands.

### A. Phase 1 Verification – IKE Security Association

Command:

```cisco
show crypto isakmp sa
```

This command displays the IKEv1 Phase 1 Security Association status.

Verify:

- Correct peer IP address.
- Correct ISAKMP state.
- Successful Phase 1 negotiation.

**Expected final state:**

```text
QM_IDLE
```

QM_IDLE indicates that IKEv1 Phase 1 negotiation has completed successfully and the IKE SA is established.

### B. Phase 2 Verification – IPsec Security Association

Command:

```cisco
show crypto ipsec sa
```

This command displays the IPsec Phase 2 Security Association details.

Verify:

- Correct local and remote crypto endpoints.
- AH transform information.
- Security Parameter Index (SPI).
- Inbound and outbound security associations.
- Encapsulated packet counters.
- Decapsulated packet counters.

When interesting traffic is generated, the packet counters should increase.

**Important:** AH does not encrypt or decrypt payloads. Check the encapsulation and decapsulation counters rather than expecting encryption and decryption activity.

### Other Verification Commands

```cisco
show crypto map
show access-lists 100
show ip interface brief
show ip route
```

## 8. Wireshark Packet Capture and Analysis

After configuring the VPN, generate interesting traffic between the two loopback addresses.

### Generate Traffic

On Site-1:

```cisco
ping 10.2.2.2 source 10.1.1.1
```

Open Wireshark on the appropriate WAN link and capture the traffic.

### Wireshark Capture

![AH Protected ICMP Capture](ICMP_capturEe.jpeg)

*Figure 2: Wireshark capture showing ICMP traffic protected using AH instead of ESP.*

### Wireshark Observation

In this project, Wireshark displays Authentication Header (AH) instead of ESP.

This is because the configured IPsec transform set uses:

```cisco
crypto ipsec transform-set TSET ah-sha-hmac
```

AH is identified by IP protocol number 51.

ESP is identified by IP protocol number 50.

The original ICMP traffic is carried inside the AH-protected IP packet.

### Expected Packet Observation

- AH appears in the IP protocol details.
- ICMP is the original inner traffic.
- The ICMP payload is not encrypted.
- AH provides authentication and integrity protection.
- ESP is not used in this configuration.

**Note:** AH is the outer IP protocol (51), not a replacement for ICMP. Wireshark may display both AH and the inner ICMP protocol when it successfully decodes the packet.

## 9. Difference Between AH and ESP

| Feature | AH | ESP |
|---|---|---|
| Authentication | Yes | Optional |
| Integrity | Yes | Optional |
| Encryption | No | Yes |
| Confidentiality | No | Yes |
| IP Protocol Number | 51 | 50 |
| NAT Compatibility | No | Yes, with NAT-T |

### Why AH Instead of ESP?

AH (Authentication Header) provides authentication and integrity without encrypting the packet payload.

It also authenticates immutable portions of the IP header, making it incompatible with NAT.

ESP is generally preferred when confidentiality is required.

**Remember:**

- AH = Authentication + Integrity.
- ESP = Encryption + Authentication + Integrity (when configured).

## 10. Final Project Result

The IKEv1 Policy-Based Site-to-Site IPsec VPN using AH was configured between Site-1 and Site-2 through the ISP router.

The project demonstrates:

1. IKEv1 Phase 1 negotiation.
2. IPsec Phase 2 negotiation.
3. Pre-shared key authentication.
4. AH-SHA-HMAC transform configuration.
5. Interesting traffic selection using Crypto ACL.
6. VPN tunnel verification using `show crypto isakmp sa`.
7. IPsec SA verification using `show crypto ipsec sa`.
8. Wireshark observation of AH-protected ICMP traffic.
9. Clearing and re-establishing VPN security associations.
10. IKEv1 Main Mode without Aggressive Mode or NAT-T.

### Conclusion

This project demonstrates how to configure and verify an IKEv1 policy-based Site-to-Site IPsec VPN using AH without NAT Traversal.

Wireshark packet analysis demonstrates AH-protected ICMP traffic instead of ESP, while Cisco IOS verification commands help confirm the establishment of the IKE and IPsec Security Associations.

AH provides packet authentication and integrity but does not provide confidentiality because the data is not encrypted.
