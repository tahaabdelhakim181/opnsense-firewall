# OPNsense LAN and DMZ Security Architecture

## Project overview
Collaborative 2025–2026 academic project (TAHA–MATAICH–KHARBOUCH).

Segment a virtualized network and restrict administrative, application and internet access.

## Logical architecture

```mermaid
flowchart LR
  WAN --> OPNsense
  OPNsense --> LAN
  OPNsense --> PublicDMZ
  OPNsense --> ProductionDMZ
```

*Reconstructed logical diagram based on the project report; not a physical network inventory.*

## Implementation
Five VMware Workstation VMs: OPNsense, Windows ADMIN, Windows CLIENT, Apache public DMZ server and Tomcat production DMZ server. Four firewall interfaces. LAN administration restricted to ADMIN over HTTPS/SSH; designated DNS resolver; LAN access to Apache HTTP/HTTPS and Tomcat TCP 8080; WAN HTTPS NAT to Apache; Squid proxy TCP 3128 with domain blacklist and 20 MB download limit.

## Troubleshooting and limitations
The practical report's DMZ interface addresses differ between table and console screenshot. The public DMZ table duplicates production aliases, while the screenshot shows public DMZ aliases. Theoretical private DMZ, two-firewall and active-passive designs are proposals, not implemented topology.

## Results and project status
Configuration screenshots document firewall, NAT and proxy settings. End-to-end traffic test outcomes are not independently established by the supplied reports.

## Source and attribution
Practical report pp. 2–7; theoretical report pp. 2–5. This documentation summarizes original project work. Full reports, credentials and sensitive infrastructure identifiers are intentionally excluded.
