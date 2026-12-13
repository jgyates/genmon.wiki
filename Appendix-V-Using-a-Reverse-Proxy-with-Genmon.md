## Using a reverse proxy with genmon

A reverse proxy is a web server (for example [Caddy](https://caddyserver.com/) or [nginx](https://nginx.org/)) that browsers connect to instead of genmon. It passes each request on to genmon and sends back the reply. Most genmon users do not need one: genmon has its own HTTPS, and the `localca` certificate mode gives a trusted connection on your home network.

A reverse proxy is useful if you want to:

- use a Let's Encrypt certificate that renews by itself (see also [Appendix K](https://github.com/jgyates/genmon/wiki/Appendix-K-Adding-LetsEncrypt-certificates-to-Genmon)),
- reach genmon on port 443 with a name, alongside other services on your network (Home Assistant, a NAS, etc.) that the same proxy already serves,
- make genmon reachable from the internet. **Read [the note on the Home page](https://github.com/jgyates/genmon/wiki#connectivity) first.** Genmon can start and stop your generator and switch your house to it, so this is only for people who know how to run a service on the internet securely. If you are not sure, use a VPN instead. See [On the internet](#on-the-internet) below.

## Setting up genmon

1. **Keep HTTPS on in genmon** (Settings, Use Secure Web Server). The login, MFA and passkeys only work with it. The proxy connects to genmon over HTTPS; genmon's self-signed or `localca` certificate is fine for that connection.
2. **Move genmon's HTTPS port** if the proxy runs on the same computer and needs port 443: Settings, Advanced, Override HTTPS port, e.g. 8443.
3. **Tell genmon a proxy is in front of it.** Turn on Settings, Advanced, Behind a Reverse Proxy and save (genmon restarts), or add `web_behind_proxy = True` to genmon.conf and restart genmon.

    genserv then takes the browser's address and the name it used (`https://genmon.example.com`) from the X-Forwarded-For, X-Forwarded-Proto and X-Forwarded-Host headers the proxy adds. Passkeys check the name the browser used, so they need this with a proxy that does not pass on the browser's Host header (Caddy does not when it connects to genmon over HTTPS; the nginx example below does). Turn it on with any proxy. genserv.log shows `web_behind_proxy is set in genmon.conf, using the X-Forwarded headers from the reverse proxy` at each start. Leave it off when there is no proxy: anyone could send those headers.
4. **Only let the proxy reach genmon.** If the proxy runs on the same computer as genmon, add this line to genmon.conf so genmon only answers on that computer:

        flask_listen_ip_address = 127.0.0.1

    If the proxy runs on another computer, use a firewall on the Pi so only the proxy can reach genmon's web ports.

## Caddy

Caddy adds the X-Forwarded headers by itself. Example Caddyfile, with genmon's HTTPS on port 8443 on the same computer:

    genmon.example.com {
        reverse_proxy https://127.0.0.1:8443 {
            transport http {
                # genmon's certificate is self-signed; the connection does not leave this computer
                tls_insecure_skip_verify
            }
        }
    }

For a name that is only used on your home network, Caddy needs the Let's Encrypt DNS challenge, which takes a Caddy build with your DNS provider's module. See Caddy's documentation for the `tls` directive.

## nginx

nginx does not add the X-Forwarded headers by itself, and by default replaces the Host header and refuses uploads over 1 MB (a configuration backup restored from the web interface can be up to 10 MB). Example, with genmon's HTTPS on port 8443 on the same computer:

    server {
        listen 443 ssl;
        server_name genmon.example.com;
        ssl_certificate     /etc/letsencrypt/live/genmon.example.com/fullchain.pem;
        ssl_certificate_key /etc/letsencrypt/live/genmon.example.com/privkey.pem;

        client_max_body_size 11m;

        location / {
            proxy_pass https://127.0.0.1:8443;
            proxy_set_header Host $http_host;
            proxy_set_header X-Forwarded-For $remote_addr;
            proxy_set_header X-Forwarded-Proto $scheme;
            proxy_set_header X-Forwarded-Host $http_host;
        }
    }

## Checking it

- Open `https://genmon.example.com`, log in, and save a setting. If saving fails, genserv.log shows `CSRF blocked: Origin mismatch` with the names genmon trusts: the proxy is not sending the Host or X-Forwarded-Host header.
- If passkeys fail, check that Behind a Reverse Proxy is on and that genserv.log shows the line from step 3.

## On the internet

Making genmon reachable from the internet puts your generator at risk if anything is missed. If you decide to do it, all of these apply:

- **Never forward a port on your router straight to genmon.** Only the proxy is reachable from the internet, and only the proxy can reach genmon (step 4 above).
- **Only the web interface goes through the proxy.** Never make genmon's own port (9082 by default) or an add-on's port (for example genhalink, 9083, or genhubitat, 9084) reachable from the internet. These do not use the web login, and genmon's port can start the generator.
- **Add a login at the proxy**, in front of genmon's: for example an allow list of addresses, a single sign-on service, or the proxy's own password protection. This is the strongest step, since requests from strangers then never reach genmon.
- **Turn on genmon's login and MFA** with a strong password for the admin user. Use a read only user for people who only need to look.
- **Keep everything updated**: the proxy, genmon and the Pi's operating system.
- **Watch the proxy's access log** for requests you do not expect.

If any of this is unfamiliar, use a VPN (WireGuard, Tailscale or your router's VPN server) instead. It gives you the whole web interface away from home without making genmon reachable from the internet.
