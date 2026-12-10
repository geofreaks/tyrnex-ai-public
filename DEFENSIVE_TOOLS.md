# Defensive Tools update

Included in the [protected runtime ZIP](downloads/TYRNEX-AI-Local-Runtime-Kit.zip)
built from source revision `33e6706`.

- **Subdomain lookup** uses the prepared Subfinder and dnsx binaries and shows
  DNS-resolved names first.
- **Email lookup** checks the provider reference and pasted message headers
  locally. The opt-in MX, SPF, and DMARC check sends only the displayed domain
  to Google Public DNS. The mailbox address and headers remain in the browser.
- **Phone lookup** uses local numbering-plan metadata. The optional NANPA
  reference update downloads the same public U.S. prefix file for everyone,
  then matches numbers inside the browser. It does not send digits or identify
  a subscriber or current carrier.
- **Organization lookup** is opt-in. **CyberChef** works offline when its
  verified bundle is prepared. Existing evidence and reports remain available.

The email and phone tools require no additional installation after runtime
setup. Fresh public lookups and reference downloads require connectivity;
local header and numbering checks and previously cached prefixes work offline.

Release qualification: 106 checks passed offline from a fresh extraction of
the protected ZIP, using prepared local tool bundles and simulated network
responses. No live scans ran during qualification.
