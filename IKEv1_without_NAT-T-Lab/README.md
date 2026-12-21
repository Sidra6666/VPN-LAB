# IKEv1 Policy-Based Site-to-Site IPsec VPN

## 1. Project Overview

This project demonstrates the configuration of a policy-based Site-to-Site IPsec VPN between two Cisco routers using IKEv1.

The VPN establishes a secure communication channel between two remote sites through an ISP network. IPsec provides confidentiality, integrity and authentication for the traffic travelling between the sites.

The VPN uses:
- IKEv1 for key management and negotiation.
- Pre-shared key for authentication.
- AES for encryption.
- SHA for integrity.
- ESP in tunnel mode for protecting data traffic.
- NAT Traversal is not required in this lab.

## 2. Tools and Technologies Used

- EVE-NG – Network simulation and lab environment.
- Cisco IOS Routers – VPN configuration.
- Wireshark – Packet capture and analysis.
- IKEv1 – Phase 1 and Phase 2 negotiation.
- IPsec ESP – Encryption and protection of data traffic.

## 3. Network Topology and IP Addressing
<p align="center">
  <img src="./topology.jpeg" alt="IKEv1 VPN Topology" width="700">
</p>
The topology consists of three routers:

- **Site-1:** Represents the first local network.
- **ISP:** Connects both sites and provides the transit network.
- **Site-2:** Represents the second local network.

### IP Addressing Table

| Device | Interface | IP Address |
|---|---|---|
| Site-1 | G0/0 | 11.1.1.1/24 |
| Site-1 | Loopback1 | 10.1.1.1/24 |
| ISP | G0/0 | 11.1.1.10/24 |
| ISP | G0/1 | 12.1.1.10/24 |
| Site-2 | G0/0 | 12.1.1.2/24 |
| Site-2 | Loopback1 | 10.2.2.2/24 |

The ISP router acts as the intermediate network between Site-1 and Site-2.

## 4. Basic Router Configuration

### 4.1 Site-1 Configuration

```cisco
enable
configure terminal
hostname Site-1

interface gigabitEthernet 0/0
 ip address 11.1.1.1 255.255.255.0
 no shutdown
exit

interface loopback 1
 ip address 10.1.1.1 255.255.255.0
exit

ip route 0.0.0.0 0.0.0.0 11.1.1.10
end
write memory
```

The default route forwards traffic towards the ISP router.

### 4.2 ISP Configuration

```cisco
enable
configure terminal
hostname ISP

interface gigabitEthernet 0/0
 ip address 11.1.1.10 255.255.255.0
 no shutdown
exit

interface gigabitEthernet 0/1
 ip address 12.1.1.10 255.255.255.0
 no shutdown
exit

end
write memory
```

The ISP router provides connectivity between the WAN interfaces of Site-1 and Site-2. It does not require IPsec configuration.

### 4.3 Site-2 Configuration

```cisco
enable
configure terminal
hostname Site-2

interface gigabitEthernet 0/0
 ip address 12.1.1.2 255.255.255.0
 no shutdown
exit

interface loopback 1
 ip address 10.2.2.2 255.255.255.0
exit

ip route 0.0.0.0 0.0.0.0 12.1.1.10
end
write memory
```

The default route forwards traffic towards the ISP router.

## 5. IPsec VPN Configuration

The VPN is configured on both Site-1 and Site-2 routers.

### 5.1 Site-1 VPN Configuration

**Step 1: Configure IKEv1 Phase 1 policy**

```cisco
crypto isakmp policy 10
 encryption aes
 hash sha
 authentication pre-share
 group 15
 lifetime 86400
exit
```

This defines the IKE Phase 1 parameters used to establish the IKE Security Association.

**Step 2: Configure the pre-shared key**

```cisco
crypto isakmp key CISCO address 12.1.1.2
```

The pre-shared key is used to authenticate the remote peer at Site-2.

**Step 3: Configure the IPsec transform set**

```cisco
crypto ipsec transform-set TSET esp-aes esp-sha-hmac
 mode tunnel
```

This specifies AES encryption and SHA-based integrity using ESP in tunnel mode.

**Step 4: Configure the interesting traffic ACL**

```cisco
access-list 100 permit ip host 10.1.1.1 host 10.2.2.2
```

The ACL identifies the traffic that must be protected by IPsec.

**Step 5: Configure the crypto map**

```cisco
crypto map CMAP 10 ipsec-isakmp
 set peer 12.1.1.2
 set transform-set TSET
 match address 100
exit
```

The crypto map connects the remote peer, transform set and interesting traffic ACL.

**Step 6: Apply the crypto map to the WAN interface**

```cisco
interface gigabitEthernet 0/0
 crypto map CMAP
exit
```

The crypto map is applied to the WAN interface through which VPN traffic travels.

### 5.2 Site-2 VPN Configuration

**Step 1: Configure IKEv1 Phase 1 policy**

```cisco
crypto isakmp policy 10
 encryption aes
 hash sha
 authentication pre-share
 group 15
 lifetime 86400
exit
```

The Phase 1 policy must match the compatible parameters configured on Site-1.

**Step 2: Configure the pre-shared key**

```cisco
crypto isakmp key CISCO address 11.1.1.1
```

The same pre-shared key is configured to authenticate Site-1.

**Step 3: Configure the IPsec transform set**

```cisco
crypto ipsec transform-set TSET esp-aes esp-sha-hmac
 mode tunnel
```

This defines the encryption and integrity parameters for protecting traffic.

**Step 4: Configure the interesting traffic ACL**

```cisco
access-list 100 permit ip host 10.2.2.2 host 10.1.1.1
```

The ACL identifies the reverse traffic that must be protected by IPsec.

**Step 5: Configure the crypto map**

```cisco
crypto map CMAP 10 ipsec-isakmp
 set peer 11.1.1.1
 set transform-set TSET
 match address 100
exit
```

The crypto map defines the remote peer, transform set and traffic ACL.

**Step 6: Apply the crypto map to the WAN interface**

```cisco
interface gigabitEthernet 0/0
 crypto map CMAP
exit
```

The crypto map is applied to the WAN interface to enable IPsec processing.

## 6. Connectivity Testing

To test connectivity and trigger the IPsec VPN negotiation, initiate a ping from Site-1 to Site-2:

```cisco
ping 10.2.2.2 source 10.1.1.1
```

This sends traffic from Site-1's loopback address to Site-2's loopback address. Since the traffic matches the configured IPsec ACL, it triggers VPN negotiation if the Security Associations are not already established.

## 7. Wireshark Packet Capture
<p align="center">
  <img src="./Wireshark-Capture.jpeg" alt="wireshark capture" width="600">
</p>
Before initiating the ping, Wireshark was opened on Site-2's WAN interface to capture the VPN negotiation and encrypted traffic.

The Wireshark capture displayed:

- **6 IKEv1 Main Mode messages** – Phase 1 negotiation.
- **3 IKEv1 Quick Mode messages** – Phase 2 negotiation.
- **8 ESP packets** – Encrypted data traffic between the two sites.

The capture demonstrates the IKEv1 negotiation process followed by encrypted communication through the IPsec tunnel.

## 8. IKEv1 Main Mode – Message 1 and Message 2

### Message 1 – Initiator to Responder

The initiator (Site-1) sends the first IKE packet to the responder (Site-2) to begin Phase 1 negotiation.

**Important fields:**

- **Initiator SPI:** A 64-bit Security Parameter Index generated by the initiator. It identifies the IKE Security Association being negotiated.
- **Responder SPI:** Initially set to `0` because the responder has not yet generated its SPI. It will be populated in the following response.

**Payload analysis:**

- **SA (Security Association):** Contains the security parameters proposed by the initiator.
  - **Proposal:** Groups the proposed security protocols and transforms.
  - **Transform:** Specifies the proposed encryption, hash, authentication and Diffie-Hellman group parameters.
  - **Header:** Contains fields such as next payload, reserved bits, payload length, proposal number, protocol ID, SPI size and number of transforms.

**Vendor ID Payload:**

The Vendor ID payload identifies vendor-specific capabilities. In this exchange, it also advertises NAT Traversal support.

**NAT Traversal:**

The initiator advertises NAT-T support so both peers can determine whether NAT traversal is supported.

![Main Mode Message 1](images/main-mode-message-1.png)

### Message 2 – Responder to Initiator

The responder (Site-2) replies with its selected security parameters.

**Important fields:**

- **Initiator SPI:** Carries the same SPI generated by Site-1 in Message 1.
- **Responder SPI:** Contains the new 64-bit SPI generated by Site-2 to identify the IKE Security Association.

**Payload analysis:**

- **SA (Security Association):** Contains the responder's accepted security proposal.
  - **Proposal:** Identifies the selected proposal.
  - **Transform:** Specifies the selected encryption, hash, authentication and Diffie-Hellman group parameters.
  - **Header:** Contains the payload structure, protocol information, SPI size and transform count.

**Vendor ID Payload:**

The responder also sends a Vendor ID payload advertising its vendor-specific capabilities, including NAT Traversal support.

**NAT Traversal:**

The responder advertises NAT-T support as well. This indicates that both peers support NAT Traversal. Actual NAT detection and the decision to use UDP encapsulation are handled during subsequent negotiation.

![Main Mode Message 2](images/main-mode-message-2.png)

## 9. IKEv1 Main Mode – Message 3 and Message 4

### Message 3 – Initiator to Responder

The initiator sends the key exchange information required to establish a shared secret.

**Payload analysis:**

- **Key Exchange (KE):** Contains the initiator's Diffie-Hellman public value. This is used by both peers to independently calculate the same shared secret.
- **Nonce (Ni):** A randomly generated value sent by the initiator. It helps provide freshness and protects against replay attacks.
- **NAT-D (NAT Discovery):** Contains a hash calculated using the IP addresses, UDP ports and both peers' SPIs. It helps detect whether NAT translation has occurred.

### Message 4 – Responder to Initiator

The responder sends its corresponding key exchange information and nonce.

**Payload analysis:**

- **Key Exchange (KE):** Contains the responder's Diffie-Hellman public value.
- **Nonce (Nr):** A randomly generated value from the responder, providing freshness for the negotiation.
- **NAT-D (NAT Discovery):** Contains the responder's NAT detection hash values.

### Understanding NAT Detection (NAT-D)

Both peers calculate NAT-D hashes using the expected source and destination IP addresses and UDP ports, along with the IKE SPIs.

- The source and destination values are reversed when comparing the two directions.
- If the calculated hash matches the received NAT-D hash, the address and port information is consistent.
- If the hash does not match, it indicates that the IP address or port may have been translated by a NAT device.

This allows the peers to detect NAT between them. If NAT is detected, they can negotiate NAT Traversal and encapsulate ESP traffic in UDP port 4500.

A mismatch indicates possible NAT translation; it does not identify the exact device that performed it.

![Main Mode Message 3](images/main-mode-message-3.png)

![Main Mode Message 4](images/main-mode-message-4.png)

## 10. IKEv1 Main Mode – Message 5 and Message 6

### Message 5 – Initiator to Responder

The initiator sends its identity and authentication information to the responder.

- **Encrypted Payload:** The identity and authentication data are protected using encryption derived from the Diffie-Hellman key exchange.
- **ID Payload:** Contains the initiator's identity information, such as its IP address.
- **Authentication:** Provides proof that the initiator is authorised to establish the VPN connection using the configured pre-shared key.

### Message 6 – Responder to Initiator

The responder sends its identity and authentication information to the initiator.

- **Encrypted Payload:** The identity and authentication information are encrypted.
- **ID Payload:** Contains the responder's identity information.
- **Authentication:** Allows the initiator to verify the responder's identity.

### Why is Main Mode more secure?

IKEv1 Main Mode provides identity protection because the peers exchange their identity and authentication information only after encryption has been established.

This prevents an observer capturing the initial IKE exchange from directly reading the peer identities in Messages 5 and 6.

### Quick Mode

All three Quick Mode messages are protected by the already-established IKE Phase 1 Security Association. Their contents are encrypted and authenticated.

Quick Mode negotiates the IPsec Security Associations used to protect actual data traffic.

![Main Mode Message 5](images/main-mode-message-5.png)

![Main Mode Message 6](images/main-mode-message-6.png)

## 11. ESP Packets – Why 8 Messages?

After IKE Phase 1 and Phase 2 negotiations are completed, ESP packets carry the actual encrypted data between Site-1 and Site-2.

In our Wireshark capture, we observed **8 ESP packets** because the ping generated traffic that was protected by the IPsec tunnel.

- ESP protects the data using the negotiated encryption and integrity algorithms.
- ESP traffic is sent in both directions using separate inbound and outbound Security Associations.
- The packets include the encrypted ICMP request and reply traffic, along with any additional protected packets generated during the test.

The number of ESP packets is not fixed. It depends on the traffic generated during the ping and the packets captured by Wireshark.

![ESP Packet Capture](images/esp-packets.png)
