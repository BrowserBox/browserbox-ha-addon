# BrowserBox configuration

This experimental add-on was installed on Home Assistant OS AArch64 and tested with an invalid key. A licensed browser session and HTTPS proxy have not yet been verified. It runs the official BrowserBox image, version 21.1.2, on AMD64 and AArch64. A license is required: [request an evaluation or obtain a license](https://browserbox.io/go/cat-homeassistant?to=evaluate).

Before starting, configure an HTTPS reverse proxy for a hostname you control. The proxy must terminate TLS separately on ports 8886, 8887, 8888 and 8889 and forward each to the corresponding add-on backend port, preserving the Host header, WebSocket upgrades and public scheme. The backend ports are HTTP and must be reachable only from the proxy or a trusted network. If the proxy runs on the Home Assistant host, map the add-on backend to different host ports in Network so the proxy can listen on ports 8886-8889. Home Assistant ingress is not configured by this add-on.

In Configuration:

- Set `LICENSE_KEY` to your BrowserBox license key. Do not publish it.
- Set `BBX_HOSTNAME` to the hostname used by your proxy, without a scheme or port.
- Set `LOGIN_TOKEN` to a privately generated random value of 32 to 128 hexadecimal characters. Keep it secret. For example, `openssl rand -hex 32` generates one.
- Read the [BrowserBox license terms](https://github.com/BrowserBox/BrowserBox/blob/main/LICENSE.md) and the terms included with your license. Set `BBX_TEST_AGREEMENT` to `true` only if you accept them.

Save and start the add-on. On the first setup, the expected login URL is `https://YOUR_HOSTNAME:8888/login?token=YOUR_LOGIN_TOKEN`. The token is a credential; do not post the URL. On a persistent installation BrowserBox retains its configured token; changing this option later does not necessarily change the existing token.

The Open Web UI button uses the hostname used to reach Home Assistant and the mapped backend port. These can differ from the proxy hostname and HTTPS port. Use the login URL above if the button does not reach your HTTPS proxy. Keep the private add-on data when restarting. This configuration has not yet established whether Supervisor's shared-memory size is sufficient, whether data persists across upgrades, or whether all browser features work through the proxy.
