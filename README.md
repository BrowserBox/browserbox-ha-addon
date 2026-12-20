# BrowserBox add-on for Home Assistant

Experimental. Tested on 2026-12-17 on Home Assistant OS 18.4 (generic x86-64, Home Assistant 2026.12.2, Supervisor 2026.12.2) in a virtual machine, with a licensed BrowserBox session and `TLS mode` set to `provided` with a self-signed certificate in `/ssl` (see below):

- With version 21.1.2 installed, the viewer at `https://HOSTNAME:8888` showed a real web page after accepting the certificate warning.
- After updating the add-on to 21.1.6 from the same repository, the options were still set, the viewer showed a real web page, and it showed one again after restarting the add-on.
- On a new install with no earlier BrowserBox data, a 61-character host name with its own certificate showed a real web page from the first start.
- After the add-on's container was killed with `docker kill` and started again from the Supervisor, the Supervisor made a new container with the same host name, and the viewer showed a real web page.
- With `TLS mode` set to `external` and an empty `/ssl`, plain HTTP on port 8888 answered `200 OK`.
- After updating from 21.1.6 to 21.1.7 from the same repository, the options were unchanged and the viewer showed a real web page; it showed one again after stopping and starting the add-on. After removing the add-on together with its data and installing 21.1.7 again, the viewer showed a real web page on the first start.

Not tested: the Home Assistant screens (the tests used the same Supervisor calls the screens make), a certificate from the Let's Encrypt or Duck DNS add-ons, a proxy in front of the four ports, host names longer than 61 characters, a name resolved by real DNS, and AArch64. Version 21.1.9 itself has not yet been runtime-tested on a live Home Assistant host (updated from 21.1.7 before the 2026-12-25 07:52:13 UTC cutoff for versions below 21.1.9; configuration YAML validated only). This repository uses the published BrowserBox image; it does not build an image. BrowserBox requires a license and HTTPS on four ports.

1. In Home Assistant, open **Settings > Apps > Install app** (called **Add-ons > Add-on Store** in older versions), open the menu, select **Repositories**, and add `https://github.com/BrowserBox/browserbox-ha-addon`.
2. Find **BrowserBox**, install it, and read its Documentation tab before configuring or starting it.
3. Obtain an [evaluation or license](https://browserbox.io/go/cat-homeassistant?to=evaluate).
4. Either configure an HTTPS reverse proxy (leave `TLS mode` at `external`), or follow **No HTTPS proxy?** below. Then configure and start the add-on.

## No HTTPS proxy?

The add-on can serve HTTPS itself from the certificate files `fullchain.pem` and `privkey.pem` in Home Assistant's `/ssl` folder, which it sees read-only. Set `TLS mode` to `provided`, set `BBX_HOSTNAME` to the name on the certificate, and open `https://HOSTNAME:8888/login?token=YOUR_LOGIN_TOKEN` from a computer that resolves that name to your Home Assistant machine.

Getting the two files into `/ssl`:

- If you already use the **Let's Encrypt** or **Duck DNS** add-on with its default settings, its documentation says it writes `fullchain.pem` and `privkey.pem` to `/ssl`. Use your own domain name as `BBX_HOSTNAME`. We read this documentation; we did not run those add-ons.
- Otherwise, install the official **Terminal & SSH** add-on, open its terminal and paste the line below (change `ha.example.test` to your hostname). It makes a self-signed certificate valid 10 years, installs `openssl` in the terminal add-on first (it is not included), and does nothing if either file already exists. Do not overwrite existing certificate files: Home Assistant itself may be using them.

```
if [ -e /ssl/fullchain.pem ] || [ -e /ssl/privkey.pem ]; then echo "STOP: certificate files already exist in /ssl"; else apk add --no-cache openssl && openssl req -x509 -newkey rsa:2048 -nodes -days 3650 -subj "/CN=ha.example.test" -addext "subjectAltName=DNS:ha.example.test" -keyout /ssl/privkey.pem -out /ssl/fullchain.pem; fi
```

A self-signed certificate makes the browser show a warning once; accept it for that name and port. Restart the add-on after changing the certificate files. `localhost` and an SSH tunnel do not work with `external`.

The backend ports are plain HTTP in `external` mode. Do not expose them to untrusted networks. The Home Assistant Open Web UI button uses the Home Assistant hostname and the mapped backend port; if it does not reach the right address, use the login URL described in the documentation.
