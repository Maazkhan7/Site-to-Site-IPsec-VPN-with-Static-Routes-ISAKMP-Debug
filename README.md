<div align="center">

# Site-to-Site IPsec VPN with Static Routes, Verified with ISAKMP Debug

![Lab](https://img.shields.io/badge/Lab-Cisco%20Packet%20Tracer-0A66C2)
![Level](https://img.shields.io/badge/Level-CCNA-1f6feb)
![Topic](https://img.shields.io/badge/Topic-IPSEC-2ea44f)

</div>

---

## Overview

Branch A and Branch B exchange traffic through an IPsec tunnel. Routing is static, and the lab captures the negotiation itself with ISAKMP debug.

| Item | Detail |
|---|---|
| **Lab date** | 28 February 2026 |
| **WAN** | 1.1.1.0/24, peers 1.1.1.1 and 1.1.1.2 |
| **IKE phase 1** | AES-128, SHA, pre-shared key, DH group 2 |
| **IPsec phase 2** | esp-aes with esp-sha-hmac, tunnel mode |
| **Protected traffic** | 192.168.1.0 to 192.168.3.0 and 192.168.2.0 to 192.168.4.0 |
| **Routing** | Static routes |

## Topology

<p align="center">
  <img src="topology.png" alt="Topology" width="900">
</p>

## Key Configuration

```cisco
crypto isakmp policy 10
 encryption aes 128
 hash sha
 authentication pre-share
 group 2
crypto isakmp key <PRE-SHARED-KEY> address 1.1.1.1
!
crypto ipsec transform-set MYSET esp-aes esp-sha-hmac
!
crypto map VPN 10 ipsec-isakmp
 set peer 1.1.1.1
 set transform-set MYSET
 match address 100
```

## Verification

### Debug ISAKMP phase2

The debug ends with `IKE_QM_PHASE2_COMPLETE`: the tunnel is negotiated.

![Debug ISAKMP phase2](01-debug-isakmp-phase2.png)

### R1 IPsec SA

R-1: 10 packets encrypted, 18 decrypted, SA status ACTIVE.

![R1 IPsec SA](02-r1-ipsec-sa.png)

### R2 IPsec SA

R-2: 12 encrypted and 14 decrypted.

![R2 IPsec SA](03-r2-ipsec-sa.png)

### Crypto map

The crypto map with its peer, ACL 100, transform set and interface.

![Crypto map](04-crypto-map.png)

### IPsec SA over Telnet

The SA read from a remote Telnet session.

![IPsec SA over Telnet](05-ipsec-sa-over-telnet.png)

### Ping through VPN

Ping through the tunnel.

![Ping through VPN](06-ping-through-vpn.png)

### SSH user1

SSH to R-2.

![SSH user1](07-ssh-user1.png)

### SSH user2

Two SSH users at once.

![SSH user2](08-ssh-user2.png)

## Key Takeaways

- The encaps and decaps counters are the real proof. A working ping alone does not show encryption.
- The transform set and the ACLs must mirror each other on both sides.
- The outbound SPI on one router equals the inbound SPI on the other.

## Files

| File | Description |
|---|---|
| `Site-to-Site-IPsec-VPN-with-Static-Routes-ISAKMP-Debug.pkt` | Packet Tracer lab file |
| `topology.png` | Network diagram |
| `01-debug-isakmp-phase2.png` to `08-ssh-user2.png` | Verification screenshots |

*Lab completed on 28 February 2026. Uploaded to GitHub in December 2026.*

---

<div align="center">

**Maaz Khan** · CCNA-Certified Network & NOC Engineer

[Portfolio](https://maazkhan7.github.io) · [More labs](https://github.com/Maazkhan7?tab=repositories)

</div>
