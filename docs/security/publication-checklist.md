# Public Publication Security Checklist

Before pushing screenshots, scripts, exports, or documentation to a public repository, verify that they do not expose:

- VPN private keys, preshared keys, client profiles, QR codes, or certificates.
- Passwords, API tokens, cloud credentials, SSH private keys, or recovery codes.
- OCI tenancy/user identifiers, OCIDs, account email addresses, or billing details.
- Public IP addresses, DDNS hostnames, personal device names, or personal usernames.
- Full firewall backups, unredacted VPN exports, or secrets embedded in scripts.
- Internal DNS names or identifying details that are not necessary for the portfolio.

Keep only the minimum technical details needed to explain the architecture. Review image metadata and visible browser tabs, terminal prompts, bookmarks, and notifications.
