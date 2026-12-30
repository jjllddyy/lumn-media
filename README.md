# lumn-media

Over-the-air content configuration for the LūMN projector interface.

This repository holds only **non-secret content configuration** that LūMN
devices fetch to update their media behaviour without a full app release:

- the content catalogue (countries, services, app tiles);
- provider definitions (how each streaming service is browsed and played);
- web-player adjustments (selectors for dismissing site banners and dialogs).

It never contains application source code, credentials, account data, device
identifiers, or firmware images.

## `logos/` — provider tile logos

`logos/<serviceId>.png` is the logo LūMN fills a Country Content tile with, fetched
over HTTPS from this repo (host pinned in the app; the app builds the URL from the
service id, so only files named for a real service id are ever requested). Naming
contract:

- Filename is exactly `<serviceId>.png` (the id from the catalogue, e.g.
  `bbc-iplayer.png`, `tf1.png`).
- **Transparent background**; the app shows it on a light card. Replace any by
  dropping a PNG under the same filename — no app change, it arrives on the next load.
- A missing file is fine — the tile falls back to the service name.

**Trademarks.** The logos here are the trademarks of the respective broadcasters and streaming apps, used
only to identify each service in this personal TV launcher (nominative use). They are
not covered by this repository's licence and remain the property of their owners. The
current files were sourced from Wikimedia Commons.

Updates are published as **signed bundles**; a device verifies the signature
before applying one, so only authentic updates are ever trusted. A public
repository is readable by anyone, which is fine for non-secret configuration,
but integrity — not secrecy — is what the signature protects.

**Status:** placeholder. The bundle format and the configuration files land
when the over-the-air update mechanism is built.
