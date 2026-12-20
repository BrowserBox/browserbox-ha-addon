# BrowserBox configuration

This experimental add-on runs the official BrowserBox image, version 21.1.9, on AMD64 and AArch64. A license is required: [request an evaluation or obtain a license](https://browserbox.io/go/cat-homeassistant?to=evaluate).

Before starting, choose one of two ways to get HTTPS. BrowserBox needs HTTPS on four ports (8886, 8887, 8888 and 8889).

1. **A reverse proxy you run** (`TLS mode` = `external`, the default). The proxy must terminate TLS separately on each of the four ports and forward each to the corresponding add-on backend port, preserving the Host header, WebSocket upgrades and public scheme. The backend ports are HTTP and must be reachable only from the proxy or a trusted network. If the proxy runs on the Home Assistant host, map the add-on backend to different host ports in Network so the proxy can listen on ports 8886-8889.
2. **No proxy** (`TLS mode` = `provided`). The add-on serves HTTPS itself from `fullchain.pem` and `privkey.pem` in Home Assistant's `/ssl` folder (mounted read-only inside the add-on at `/run/browserbox-certs`). See "No HTTPS proxy" below.

Home Assistant ingress is not configured by this add-on.

In Configuration:

- Set `LICENSE_KEY` to your BrowserBox license key. Do not publish it.
- Set `BBX_HOSTNAME` to the hostname used by your proxy, without a scheme or port.
- Set `LOGIN_TOKEN` to a privately generated random value of 32 to 128 hexadecimal characters. Keep it secret. For example, `openssl rand -hex 32` generates one.
- Set `BBX_TLS_MODE` (shown as TLS mode) to `external` (default; you run an HTTPS proxy) or `provided` (the add-on serves HTTPS from `/ssl`).
- Read the [BrowserBox license terms](https://github.com/BrowserBox/BrowserBox/blob/main/LICENSE.md) and the terms included with your license. Set `BBX_TEST_AGREEMENT` to `true` only if you accept them.

Save and start the add-on. On the first setup, the expected login URL is `https://YOUR_HOSTNAME:8888/login?token=YOUR_LOGIN_TOKEN`. The token is a credential; do not post the URL. On a persistent installation BrowserBox retains its configured token; changing this option later does not necessarily change the existing token.

The Open Web UI button uses the hostname used to reach Home Assistant and the mapped backend port. These can differ from the proxy hostname and HTTPS port. Use the login URL above if the button does not reach your HTTPS proxy. Keep the private add-on data when restarting. In `external` mode with no proxy, the viewer does not open: the backend speaks plain HTTP only, and a browser given the plain address shows a blank page. Use `provided` mode, or a proxy.

## No HTTPS proxy

1. Put `fullchain.pem` and `privkey.pem` in Home Assistant's `/ssl` folder. If you use the official **Let's Encrypt** or **Duck DNS** add-on with default settings, its documentation says it writes these two files there; use your own domain as `BBX_HOSTNAME`. Otherwise install the official **Terminal & SSH** add-on, open its terminal and paste this line (change `ha.example.test` to your hostname). It installs `openssl` in that add-on, makes a self-signed certificate valid 10 years and does nothing if either file already exists:

```
if [ -e /ssl/fullchain.pem ] || [ -e /ssl/privkey.pem ]; then echo "STOP: certificate files already exist in /ssl"; else apk add --no-cache openssl && openssl req -x509 -newkey rsa:2048 -nodes -days 3650 -subj "/CN=ha.example.test" -addext "subjectAltName=DNS:ha.example.test" -keyout /ssl/privkey.pem -out /ssl/fullchain.pem; fi
```

   Do not overwrite certificate files that already exist in `/ssl`: Home Assistant itself may be using them. If they already exist, use a certificate that matches your hostname (for example from the add-ons above) or run a proxy.
2. Set `BBX_TLS_MODE` to `provided` and `BBX_HOSTNAME` to the name on the certificate, then start (or restart) the add-on.
3. From a computer where that name resolves to your Home Assistant machine, open `https://YOUR_HOSTNAME:8888/login?token=YOUR_LOGIN_TOKEN`. A self-signed certificate shows a browser warning; accept it for that name. All four ports use the same name. `localhost` and an SSH tunnel do not work with `external`.

Keep the private add-on data when restarting.

What was tested (2026-12-16 and 2026-12-17, Home Assistant OS 18.4 generic x86-64 in a virtual machine, Home Assistant 2026.12.2, Supervisor 2026.12.2): 

- With a self-signed HTTPS proxy on the four ports, a license key, a test hostname, a login token and the agreement set to `true`: opening the login URL and accepting the certificate warning showed a web page in the BrowserBox viewer ("1 client online"), also after restarting the add-on.
- With no proxy: the line above run in the Terminal & SSH add-on made the two files in an empty `/ssl` (it installed `openssl`; run a second time it printed the STOP line). With `TLS mode` = `provided`, the login URL over HTTPS on port 8888 (host name mapped to the VM) showed a web page in the viewer after accepting the certificate warning, and again after restarting the add-on.
- With `TLS mode` = `external` (default) and an empty `/ssl`, the add-on started and answered plain HTTP on port 8888. On 21.1.6 the answer was `HTTP/1.1 200 OK`.
- On 21.1.6, on a new install with no earlier BrowserBox data, `TLS mode` = `provided` and a 61-character host name with its own certificate showed a web page in the viewer. After the container was killed with `docker kill` and the add-on was started again from the Supervisor, the new container had the same host name and the viewer showed a web page. I did not test host names longer than 61 characters.
- After updating from 21.1.6 to 21.1.7 from the same repository, the options were unchanged and the viewer showed a web page. It showed one again after stopping and starting the add-on. After removing the add-on together with its data and installing 21.1.7 again, the viewer showed a web page on the first start.

The tests used Supervisor's API, which the Home Assistant screens call, not the screens themselves.

Not tested: version 21.1.9 on a live Home Assistant host (updated from 21.1.7 before the 2026-12-25 07:52:13 UTC cutoff for versions below 21.1.9; configuration YAML validated only), certificates from the Let's Encrypt or Duck DNS add-ons (documentation read only), a proxy on the Home Assistant host, a real DNS name, host names longer than 61 characters, `external` mode behind a proxy after the `TLS mode` option was added, shared-memory size under heavy use, data across add-on upgrades, AArch64 with a license, and every browser feature.
