# IKEv1 Policy-Based Site-to-Site VPN – Aggressive Mode

## Objective
Configured an IKEv1 Policy-Based Site-to-Site IPsec VPN between two Cisco routers using Aggressive Mode without NAT-T.

## Network Topology

![VPN Topology](topology.jpg)

## VPN Configuration

| Parameter | Configuration |
|---|---|
| IKE Version | IKEv1 |
| Mode | Aggressive Mode |
| Encryption | AES |
| Authentication | Pre-shared Key |
| Pre-shared Key | CISCO |
| Hash | SHA |
| DH Group | 15 |
| Lifetime | 86400 seconds |
| IPsec Protocol | ESP |
| Transform Set | ESP-AES, ESP-SHA-HMAC |
| NAT-T | Not used |

## Site Details

| Parameter | Site-1 | Site-2 |
|---|---|---|
| Public IP | 11.1.1.1 | 12.1.1.2 |
| LAN IP | 10.1.1.1 | 10.2.2.2 |
| Remote Peer | 12.1.1.2 | 11.1.1.1 |

## IKEv1 Aggressive Mode – Three Packets

Captured and analyzed the IKEv1 Phase 1 negotiation using Wireshark.

### Packet 1 – Initiator to Responder
- Sends Security Association (SA) proposal.
- Sends Diffie-Hellman public value (KE).
- Sends initiator nonce (Ni).
- Sends initiator identity (IDii).

### Packet 2 – Responder to Initiator
- Selects the security parameters.
- Sends its Diffie-Hellman public value (KE).
- Sends responder nonce (Nr).
- Sends responder identity (IDir).
- Sends responder authentication hash (HASH_R).

### Packet 3 – Initiator to Responder
- Sends initiator authentication hash (HASH_I).
- Responder verifies the authentication.
- IKE Phase 1 is established.

### Wireshark Capture

![IKEv1 Aggressive Mode Wireshark Capture](wireshark_capture.jpeg)

## Verification Commands

```cisco
show crypto isakmp sa
show crypto ipsec sa
show crypto map
show access-lists
```

## Connectivity Test

```cisco
ping 10.2.2.2
```

## Key Learnings

- Configured an IKEv1 policy-based Site-to-Site VPN.
- Understood Aggressive Mode negotiation.
- Learned how Diffie-Hellman establishes a shared secret.
- Understood nonces, identities and authentication hashes.
- Captured and analyzed all three Aggressive Mode packets in Wireshark.
- Understood the difference between IKE Phase 1 and IPsec Phase 2.
- Learned how crypto maps and access lists identify interesting traffic.

## Conclusion

Successfully configured an IKEv1 Policy-Based Site-to-Site VPN using Aggressive Mode and captured its three Phase 1 negotiation packets in Wireshark.
