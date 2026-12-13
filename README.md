# BrowserBox add-on for Home Assistant

Experimental: installation and the unlicensed startup path were tested on Home Assistant OS (AArch64). A licensed browser session and HTTPS proxy have not yet been verified. This repository uses the published BrowserBox image; it does not build an image. BrowserBox requires a license and HTTPS on four ports.

1. In Home Assistant, open **Settings > Apps > Install app** (called **Add-ons > Add-on Store** in older versions), open the menu, select **Repositories**, and add `https://github.com/BrowserBox/browserbox-ha-addon`.
2. Find **BrowserBox**, install it, and read its Documentation tab before configuring or starting it.
3. Obtain an [evaluation or license](https://browserbox.io/go/cat-homeassistant?to=evaluate), configure the add-on and an HTTPS reverse proxy, then start it.

The backend ports are plain HTTP. Do not expose them to untrusted networks; configure network isolation and HTTPS as described in the documentation. The Home Assistant Open Web UI button uses the Home Assistant hostname and the mapped backend port. It works only if that address reaches your HTTPS proxy. Otherwise use the BrowserBox login URL described in the documentation.
