# MPLS VPN Megalab (EVE-NG)

A 26-device Cisco lab in which two fictional companies connect their sites through one MPLS service provider. Each company has an HQ with access, distribution and core layers, plus three branches.

![Topology](megalab-topology.png)

## Networks

- **Service provider:** two provider edge routers and two LSRs, running OSPF, LDP and VPNv4 iBGP through a route reflector. Each company has its own VRF.
- **Asteria Foods:** multi-area OSPF at HQ and two branches. The third branch runs EIGRP over a GRE over IPsec tunnel.
- **Boreal Motors:** EIGRP named mode at HQ and two branches. The third branch runs OSPF over a GRE over IPsec tunnel.

## Technologies

- **Access layer:** VLANs, 802.1Q trunking, port security
- **Routing:** multi-area OSPF, EIGRP named mode, iBGP with a route reflector, redistribution
- **Provider and VPN:** MPLS, VRF, site-to-site GRE over IPsec
- **Services:** DHCP, SSH on one device

## Scope

The lab aims to explore how different clients can connect to a service provider over an MPLS backbone, and ensure end-to-end connectivity between all sites.
