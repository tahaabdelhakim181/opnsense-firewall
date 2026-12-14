# Logical architecture

```mermaid
flowchart LR
 A["WAN"] --> B["OPNsense"]
 B --> C["LAN"]
 B --> D["Public DMZ"]
 B --> E["Production DMZ"]
```
