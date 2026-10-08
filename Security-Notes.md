# Security Notes

- Never publish RADIUS shared secrets.
- Never publish JumpCloud LDAP bind credentials.
- Never commit API keys or service-account passwords.
- Replace internal IP addresses, MAC addresses, VLAN IDs and directory identifiers in public examples.
- Review `SSL Verify Mode = none` before production.
- Review whether EAP-MD5 is actually required.
- Use explicit PacketFence categories for MAB devices.
- Keep policy rules ordered from specific to broad.
- Prefer upstream fixes over permanent local source-code patches.
