# BGP Configuration Lab

[![BGP](https://img.shields.io/badge/Protocol-BGP_RFC_4271-blue)](https://www.rfc-editor.org/rfc/rfc4271)
[![Cisco](https://img.shields.io/badge/Cisco-IOS/IOS--XE-1BA0D7?logo=cisco)](https://www.cisco.com/)
[![Juniper](https://img.shields.io/badge/Juniper-JunOS-84B135)](https://www.juniper.net/)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

Production BGP configuration lab with complete configs for Cisco IOS/IOS-XE, Juniper JunOS, AWS, and Azure. Covers dual-homed internet, MPLS VPN, route reflection, community-based policy, and failover scenarios.

---

## Lab Topology

```
                    INTERNET
                        │
           ┌────────────┼────────────┐
           │                         │
    AS 65002 (ISP-A)         AS 65003 (ISP-B)
    203.0.113.1               198.51.100.1
           │                         │
    ┌──────┴──────┐           ┌──────┴──────┐
    │  Edge-1     │           │  Edge-2     │
    │  10.0.0.1   │───iBGP────│  10.0.0.2   │
    │  AS 65001   │           │  AS 65001   │
    └──────┬──────┘           └──────┬──────┘
           │                         │
           └──────────┬──────────────┘
                      │ iBGP (Route Reflector)
                 ┌────┴────┐
                 │   RR-1  │
                 │10.0.0.3 │  Route Reflector
                 └────┬────┘  (no transit traffic)
                      │
         ┌────────────┼────────────┐
         │            │            │
    ┌────┴────┐  ┌────┴────┐  ┌───┴─────┐
    │Spine-1  │  │Spine-2  │  │Spine-3  │
    │10.1.1.1 │  │10.1.1.2 │  │10.1.1.3 │
    └─────────┘  └─────────┘  └─────────┘
```

---

## Lab 1 — Dual-Homed Internet with BGP Failover

### Objective
Configure active/standby dual-homed internet with automatic BGP failover when primary ISP fails.

### Edge-1 Configuration (Primary ISP)

```
! Cisco IOS-XE — Edge-1 (Primary ISP connection)
!
hostname Edge-1
!
interface GigabitEthernet0/0
 description TO-ISP-A-203.0.113.1
 ip address 203.0.113.2 255.255.255.252
 no shutdown
!
interface Loopback0
 ip address 10.0.0.1 255.255.255.255
!
! BGP Configuration
router bgp 65001
 bgp router-id 10.0.0.1
 bgp log-neighbor-changes
 bgp bestpath compare-routerid
 !
 ! eBGP to ISP-A
 neighbor 203.0.113.1 remote-as 65002
 neighbor 203.0.113.1 description eBGP-TO-ISP-A-PRIMARY
 neighbor 203.0.113.1 password 7 ENCRYPTED_KEY
 neighbor 203.0.113.1 send-community both
 neighbor 203.0.113.1 advertisement-interval 0
 !
 ! iBGP to Edge-2
 neighbor 10.0.0.2 remote-as 65001
 neighbor 10.0.0.2 description iBGP-TO-EDGE-2
 neighbor 10.0.0.2 update-source Loopback0
 neighbor 10.0.0.2 next-hop-self
 neighbor 10.0.0.2 send-community both
 !
 address-family ipv4
  ! Advertise our prefix to ISP
  network 198.51.200.0 mask 255.255.255.0
  !
  ! Apply policies
  neighbor 203.0.113.1 activate
  neighbor 203.0.113.1 route-map RM-ISP-A-IN in
  neighbor 203.0.113.1 route-map RM-ISP-A-OUT out
  neighbor 203.0.113.1 maximum-prefix 750000 80
  !
  neighbor 10.0.0.2 activate
  neighbor 10.0.0.2 route-map RM-IBGP-IN in
  neighbor 10.0.0.2 route-map RM-IBGP-OUT out
 exit-address-family
!
! Prefix lists
ip prefix-list PL-MY-BLOCK seq 5 permit 198.51.200.0/24
ip prefix-list PL-DEFAULT seq 5 permit 0.0.0.0/0
ip prefix-list PL-BOGONS seq 5 permit 10.0.0.0/8 le 32
ip prefix-list PL-BOGONS seq 10 permit 172.16.0.0/12 le 32
ip prefix-list PL-BOGONS seq 15 permit 192.168.0.0/16 le 32
ip prefix-list PL-BOGONS seq 20 permit 100.64.0.0/10 le 32
!
! Route maps
route-map RM-ISP-A-IN permit 5
 description Accept default from ISP-A with HIGH LOCAL_PREF (primary)
 match ip address prefix-list PL-DEFAULT
 set local-preference 200
 set community 65001:200
!
route-map RM-ISP-A-IN deny 10
 description Block bogons from ISP
 match ip address prefix-list PL-BOGONS
!
route-map RM-ISP-A-IN permit 100
 description Accept all other routes with default LOCAL_PREF
!
route-map RM-ISP-A-OUT permit 10
 description Advertise only our own prefix
 match ip address prefix-list PL-MY-BLOCK
!
route-map RM-ISP-A-OUT deny 100
 description Block everything else
!
route-map RM-IBGP-IN permit 100
!
route-map RM-IBGP-OUT permit 100
!
! BFD for fast failure detection (sub-second)
router bgp 65001
 neighbor 203.0.113.1 fall-over bfd
!
bfd-template single-hop ISP-BFD
 interval min-tx 300 min-rx 300 multiplier 3
```

### Edge-2 Configuration (Backup ISP)

```
! Cisco IOS-XE — Edge-2 (Backup ISP connection)
!
hostname Edge-2
!
interface GigabitEthernet0/0
 description TO-ISP-B-198.51.100.1
 ip address 198.51.100.2 255.255.255.252
 no shutdown
!
interface Loopback0
 ip address 10.0.0.2 255.255.255.255
!
router bgp 65001
 bgp router-id 10.0.0.2
 !
 neighbor 198.51.100.1 remote-as 65003
 neighbor 198.51.100.1 description eBGP-TO-ISP-B-BACKUP
 !
 neighbor 10.0.0.1 remote-as 65001
 neighbor 10.0.0.1 description iBGP-TO-EDGE-1
 neighbor 10.0.0.1 update-source Loopback0
 neighbor 10.0.0.1 next-hop-self
 !
 address-family ipv4
  network 198.51.200.0 mask 255.255.255.0
  !
  neighbor 198.51.100.1 activate
  neighbor 198.51.100.1 route-map RM-ISP-B-IN in
  neighbor 198.51.100.1 route-map RM-ISP-B-OUT out
  !
  neighbor 10.0.0.1 activate
 exit-address-family
!
! ISP-B gets LOW LOCAL_PREF (backup path only)
route-map RM-ISP-B-IN permit 5
 match ip address prefix-list PL-DEFAULT
 set local-preference 100
 set community 65001:100
!
route-map RM-ISP-B-IN permit 100
!
route-map RM-ISP-B-OUT permit 10
 match ip address prefix-list PL-MY-BLOCK
 ! AS-path prepend to make ISP-B less preferred for inbound
 set as-path prepend 65001 65001 65001
!
route-map RM-ISP-B-OUT deny 100
```

---

## Lab 2 — Route Reflector Configuration

```
! Cisco IOS-XE — Route Reflector (RR-1)
!
router bgp 65001
 bgp router-id 10.0.0.3
 bgp cluster-id 1
 !
 ! RR clients (spines)
 neighbor RR-CLIENTS peer-group
 neighbor RR-CLIENTS remote-as 65001
 neighbor RR-CLIENTS update-source Loopback0
 neighbor RR-CLIENTS route-reflector-client
 neighbor RR-CLIENTS send-community both
 !
 neighbor 10.1.1.1 peer-group RR-CLIENTS
 neighbor 10.1.1.1 description SPINE-1
 neighbor 10.1.1.2 peer-group RR-CLIENTS
 neighbor 10.1.1.2 description SPINE-2
 neighbor 10.1.1.3 peer-group RR-CLIENTS
 neighbor 10.1.1.3 description SPINE-3
 !
 ! iBGP to edge routers (NOT RR clients — full mesh between RRs and edges)
 neighbor 10.0.0.1 remote-as 65001
 neighbor 10.0.0.1 update-source Loopback0
 neighbor 10.0.0.2 remote-as 65001
 neighbor 10.0.0.2 update-source Loopback0
 !
 address-family ipv4
  neighbor RR-CLIENTS activate
  neighbor 10.0.0.1 activate
  neighbor 10.0.0.2 activate
 exit-address-family
```

---

## Lab 3 — Juniper JunOS BGP

```
# Juniper JunOS — Edge Router
set routing-options router-id 10.0.0.10
set routing-options autonomous-system 65001

# BGP groups
set protocols bgp group ISP-A type external
set protocols bgp group ISP-A peer-as 65002
set protocols bgp group ISP-A neighbor 203.0.113.1 description "Primary ISP"
set protocols bgp group ISP-A import POLICY-ISP-A-IN
set protocols bgp group ISP-A export POLICY-ISP-A-OUT
set protocols bgp group ISP-A authentication-key "STRONG_KEY"
set protocols bgp group ISP-A bfd-liveness-detection minimum-interval 300
set protocols bgp group ISP-A bfd-liveness-detection multiplier 3

# Policy: Import from ISP-A (set LOCAL_PREF 200 for default)
set policy-options policy-statement POLICY-ISP-A-IN term ACCEPT-DEFAULT
set policy-options policy-statement POLICY-ISP-A-IN term ACCEPT-DEFAULT from route-filter 0.0.0.0/0 exact
set policy-options policy-statement POLICY-ISP-A-IN term ACCEPT-DEFAULT then local-preference 200
set policy-options policy-statement POLICY-ISP-A-IN term ACCEPT-DEFAULT then community add COMMUNITY-PRIMARY
set policy-options policy-statement POLICY-ISP-A-IN term ACCEPT-DEFAULT then accept
set policy-options policy-statement POLICY-ISP-A-IN term REJECT-BOGONS
set policy-options policy-statement POLICY-ISP-A-IN term REJECT-BOGONS from route-filter 10.0.0.0/8 orlonger
set policy-options policy-statement POLICY-ISP-A-IN term REJECT-BOGONS then reject
set policy-options policy-statement POLICY-ISP-A-IN term ACCEPT-ALL then accept

# Communities
set policy-options community COMMUNITY-PRIMARY members 65001:200
set policy-options community COMMUNITY-BACKUP members 65001:100

# Export: only our prefix
set policy-options policy-statement POLICY-ISP-A-OUT term OUR-PREFIX
set policy-options policy-statement POLICY-ISP-A-OUT term OUR-PREFIX from route-filter 198.51.200.0/24 exact
set policy-options policy-statement POLICY-ISP-A-OUT term OUR-PREFIX then accept
set policy-options policy-statement POLICY-ISP-A-OUT then reject
```

---

## Verification Commands

```bash
# Cisco
show bgp summary
show bgp ipv4 unicast 0.0.0.0
show bgp ipv4 unicast neighbors 203.0.113.1 advertised-routes
show bgp ipv4 unicast neighbors 203.0.113.1 received-routes
show bgp ipv4 unicast regexp ^65002_

# Juniper
show bgp summary
show bgp neighbor 203.0.113.1
show route protocol bgp 0.0.0.0/0 detail
show route advertising-protocol bgp 203.0.113.1
show route receive-protocol bgp 203.0.113.1

# AWS (Direct Connect BGP)
aws directconnect describe-virtual-interfaces --query 'virtualInterfaces[*].{Name:virtualInterfaceName,BGP:bgpPeers[0].bgpStatus}'
```

## License

MIT License
