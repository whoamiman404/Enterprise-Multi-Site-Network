# Enterprise Multi-Site Network

A multi-site enterprise network lab designed and simulated in **PNETLab**.

## Project overview
This lab models a Head Office (HQ), a Branch Office, an ISP core, and a DMZ/service segment. It demonstrates enterprise switching, routing, site connectivity, network services, and voice integration.

## Technologies represented
- VLAN segmentation and 802.1Q trunking
- Layer 2 / Layer 3 switching and inter-VLAN routing
- HSRP gateway redundancy
- EtherChannel (LACP) and Rapid-PVST
- OSPF and BGP routing
- Site-to-site IPsec VPN
- NAT/PAT and ACL-based traffic filtering
- DHCP and DNS
- AAA (RADIUS/TACACS+)
- Syslog and NTP
- Cisco CME / VoIP
- DMZ and mobile-network segment

## Repository structure
```text
PNETLab/       Sanitized PNETLab lab export (.unl)
Documentation/ Sanitized addressing and startup-configuration workbook
Topology/      Add a clear topology screenshot here
Screenshots/   Add verification screenshots here
Configurations/Place separately exported, sanitized device configs here
```

## Importing the lab
1. Download the `.unl` file from `PNETLab/`.
2. Import it into a compatible PNETLab environment.
3. Confirm that the required device images are installed in your environment.
4. Start devices and validate the topology using the verification commands below.

> Device images are not included. You must provide legally obtained and compatible images in your own PNETLab installation.

## Suggested verification
Run the relevant commands on the corresponding devices:
- `show vlan brief`
- `show interfaces trunk`
- `show standby brief`
- `show etherchannel summary`
- `show ip ospf neighbor`
- `show ip route`
- `show ip bgp summary`
- `show crypto isakmp sa`
- `show crypto ipsec sa`
- `show ip dhcp binding`
- `show ip nat translations`

## Security notice
This public copy has credential-like configuration lines redacted. Review every file and screenshot before publishing. Never commit real passwords, VPN pre-shared keys, private keys, tokens, personal data, or production configuration. Use lab-only credentials and rotate any credential that may have been exposed elsewhere.

## Status and limitations
This repository documents a lab design; individual features should be described as implemented/configured, not fully operational, unless validated with successful test output or screenshots. PNETLab device images and external Docker service images are not bundled.
