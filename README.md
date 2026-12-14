# OPNsense Firewall and DMZ Segmentation

**Technology stack:** OPNsense · NAT · Squid · VMware Workstation

## Architecture

```mermaid
flowchart LR
 A["WAN"] --> B["OPNsense"]
 B --> C["LAN"]
 B --> D["Public DMZ"]
 B --> E["Production DMZ"]
```

## Implementation
- Configure four firewall interfaces.
- Restrict management to authorized admin host.
- Permit designated DNS and required application flows.
- Forward WAN HTTPS to public web server.
- Configure Squid proxy on TCP 3128 with domain filtering and 20 MB download limit.

## Results
- Firewall, NAT and proxy configuration documented.
- End-to-end test outcomes not established.

## Documentation
- [docs/implementation.md](docs/implementation.md)
- [docs/validation.md](docs/validation.md)
- [docs/troubleshooting.md](docs/troubleshooting.md)
- [docs/security.md](docs/security.md)
- [examples/README.md](examples/README.md)
- [architecture/README.md](architecture/README.md)

Original enterprise files are not distributed. Examples are illustrative.
