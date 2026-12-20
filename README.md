# aco.ergo

Serves https://acosmrkas.github.io/ at the Handshake name `aco.ergo`.

`aco.ergo` has a CNAME record pointing to `acosmrkas.github.io`, so Handshake browsers reach GitHub Pages and ask for `aco.ergo`. This repo is the Pages site with that custom domain. The workflow in `.github/workflows/mirror.yml` copies the content of [AcoSmrkas/acosmrkas.github.io](https://github.com/AcoSmrkas/acosmrkas.github.io) and publishes it here, so the address stays `http://aco.ergo`. It runs daily; after changing the main site, run it from the Actions tab ("Run workflow") to update at once. Plain `http://` only: GitHub can't issue a certificate for a Handshake name.

The name link https://names.mewfinance.com/aco.ergo follows the same CNAME to https://acosmrkas.github.io/.
