# Segmented Proxmox homelab

I built a two-host Proxmox VE lab behind my home router so I could test firewall rules without disrupting the rest of the household. OPNsense routes traffic between three VLANs, Pi-hole and Unbound handle DNS, and LibreNMS monitors six devices.

[![The home router connects to an OPNsense firewall and a managed switch serving three VLANs. Example paths show a workstation querying Pi-hole and LibreNMS polling a Proxmox host.](diagrams/topology.png)](diagrams/topology.png)

[Open the one-page PDF](diagrams/Homelab_Network_Topology.pdf) · [View the editable SVG](diagrams/topology.svg)

## How the network works

An 802.1Q trunk carries all three VLANs from the managed switch to a VLAN-aware bridge on Proxmox host 1. I connected the OPNsense virtual machine to that bridge, configured a DHCP scope for each VLAN and set firewall rules for traffic between them.

| VLAN | Purpose | Devices and services |
| --- | --- | --- |
| 10 | Management | Management interfaces for both Proxmox hosts and the switch, plus Pi-hole and Unbound in a Linux container on host 1 |
| 20 | Trusted | My wired workstation |
| 30 | Services | LibreNMS in a Linux container on host 2 |

Host 2 illustrates why I separated the networks. I administer the host on VLAN 10, while its LibreNMS container sends requests from VLAN 30. That lets me limit which management services the monitoring system can reach.

## What I tested

### Can the workstation bypass Pi-hole by changing its DNS server?

From VLAN 20, I sent a DNS query to Pi-hole and tried another resolver on port 53. The Pi-hole query succeeded. The OPNsense log confirmed that the firewall blocked the other request. When an allowed query misses the Pi-hole cache, Pi-hole forwards it to Unbound for recursive resolution.

This test covered conventional DNS on port 53. DNS over HTTPS falls outside its scope.

### Can LibreNMS collect metrics across VLANs?

I verified SNMPv3 polling for both Proxmox hosts, OPNsense and Pi-hole. I also configured an ICMP check for the managed switch. The check tells me whether the switch responds to a ping. It cannot measure traffic on individual switch ports.

The dashboard shows WAN traffic, DNS query volume and blocked requests. An active DNS check also tests whether the resolver can answer a query, even when the server itself responds to a ping.

## Diagram source

The [layered SVG](diagrams/topology.svg) separates the network, VLANs and example requests for editing in Inkscape. The PNG and PDF are exports of that source. The diagram shows logical connections and omits addresses, hostnames and credentials.
