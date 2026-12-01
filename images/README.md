# Project evidence images

This folder contains supporting SVG diagrams and the screenshot evidence for the final configuration stages.

## Evidence screenshots

| File | Description |
|---|---|
| `evidence/hotel-network-topology.png` | Overall Packet Tracer hotel network topology. |
| `evidence/guest-acl.png` | Extended `GUEST-IN` ACL configuration on the Layer 3 core switch. |
| `evidence/guest-wireless.png` | `Hotel-Guest` access-point settings (WPA2-PSK, AES). |
| `evidence/switch-port-security.png` | Sticky MAC port-security configuration on SW-A. |
| `evidence/ssh-management.png` | SSH account, RSA key, management ACL, and VTY setup (account secret masked). |

The screenshots are committed as full-resolution captures taken directly from Packet Tracer. The SSH account secret is masked in that screenshot (a black box covers the password only; the rest of the capture is unmodified). The guest Wi-Fi passphrase is intentionally visible because it is the credential hotel guests would receive; both are lab-only values.

## Supporting SVG diagrams

The SVG files in this directory are simplified diagrams or readable transcriptions of earlier project evidence. Use the files under `evidence/` when you need the original screenshot evidence for the final configuration stages.
