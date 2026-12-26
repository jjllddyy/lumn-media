# lumn-media

Over-the-air content configuration for the LūMN projector interface.

This repository holds only **non-secret content configuration** that LūMN
devices fetch to update their media behaviour without a full app release:

- the content catalogue (countries, services, app tiles);
- provider definitions (how each streaming service is browsed and played);
- web-player adjustments (selectors for dismissing site banners and dialogs).

It never contains application source code, credentials, account data, device
identifiers, or firmware images.

Updates are published as **signed bundles**; a device verifies the signature
before applying one, so only authentic updates are ever trusted. A public
repository is readable by anyone, which is fine for non-secret configuration,
but integrity — not secrecy — is what the signature protects.

**Status:** placeholder. The bundle format and the configuration files land
when the over-the-air update mechanism is built.
