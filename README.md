# vpn-route-bin

Release bucket for prebuilt `vpn-route` binaries.

This repository is intentionally small. Source code and implementation notes belong in the main `vpn-route` repository; this repository can be used for GitHub Releases, checksums, and platform-specific binary downloads.

## Intended Layout

```text
.
├── README.md
└── releases/ or GitHub Releases
```

## Release Checklist

```mermaid
flowchart LR
  Build["Build vpn-route"] --> Sign["Create checksum"]
  Sign --> Upload["Upload binary"]
  Upload --> Tag["Tag release"]
  Tag --> Verify["Verify download"]
```

## Notes

- Keep source changes in `vpn-route`.
- Attach binaries through GitHub Releases when possible.
- Publish SHA-256 checksums for every binary.
- Avoid committing local machine configuration or VPN profiles.
