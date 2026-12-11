# cv-assets

Public assets (diagrams, images) referenced from my CV.

Everything here is served through jsDelivr, pinned to a commit SHA so the
links stay immutable:

```
https://cdn.jsdelivr.net/gh/OdyAsh/cv-assets@<commit-sha>/diagrams/<file>
```

## Contents

| File | Used by |
|---|---|
| `diagrams/ansari-whatsapp-flow.png` | Ansari Project bullet — "WhatsApp integration" |

## Regenerating a diagram

The `.mmd` source and the mermaid-cli config live next to each PNG.

```bash
npx -y @mermaid-js/mermaid-cli \
  -i diagrams/ansari-whatsapp-flow.mmd \
  -o diagrams/ansari-whatsapp-flow.png \
  -b white -c diagrams/mmdc-config.json -s 2
```

After regenerating, commit and update the SHA in the CV link.
