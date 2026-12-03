# Publishing an internal IIS app through a Cloudflare Tunnel behind a gate

> **DRAFT.** Sanitized template. Values in `<angle brackets>` are placeholders. Do not add real hostnames, IP addresses, IDs, thumbprints, usernames, or passwords to this file.

This describes how an internal web application hosted on Windows IIS was made reachable from outside the network, without opening a firewall port, and with a shared login in front of it. It also covers how to test, operate, and roll it back.

For the certificate side (a free wildcard certificate from Let's Encrypt with automatic renewal), see [iis-wildcard-lets-encrypt](https://github.com/leetnooblet/iis-wildcard-lets-encrypt).

## What this sets up

| Piece | Purpose |
|---|---|
| Cloudflare Tunnel `<tunnel-name>` | Outbound-only connection from the app server to Cloudflare. No inbound firewall rule. |
| `cloudflared` Windows service | Runs the connector on the app server. |
| Proxied public DNS record `<public-host>` | Sends visitors into Cloudflare. |
| Cloudflare Worker `<gate-name>` | Enforces the shared login and limits paths to `/<app>`. |
| Hidden origin hostname `<origin-host>` | Reachable only through Cloudflare Access with a service token. |
| Access service token `<token-name>` | Lets the Worker, and nothing else, reach the hidden origin. |

## Traffic flow

```
Visitor
  -> https://<public-host>/<app>/
  -> Cloudflare edge (proxied DNS record)
  -> Worker <gate-name> (route <public-host>/*)
       - path not starting with /<app>  -> 404
       - missing or wrong Basic auth    -> 401 (browser login prompt)
       - correct credentials            -> remove Authorization header,
                                           add Access service-token headers,
                                           send to <origin-host>
  -> Cloudflare Access (<origin-host>)  -> allows service token only
  -> Tunnel <tunnel-name>
  -> connector on app server
  -> https://<internal-ip>:443  with Host: <public-host>
  -> IIS serves the app
  -> the app's own login page
```

The visitor sees two logins: the gate (shared) and the app's own login.

## Prerequisites

- A Windows server running IIS with the app already working internally.
- A Cloudflare account that manages the domain's DNS.
- A Cloudflare API token with the permissions needed for Tunnel, DNS, Workers Routes, Workers Scripts, and Access. Start with the narrowest set that works, and record which ones you added.
- Admin access on the app server.
- Decide up front: the public hostname, the path to expose, the hidden origin hostname, and who gets the shared login.

## Steps

### 1. Create the tunnel and its ingress rule

Create a remotely managed tunnel named `<tunnel-name>` in Cloudflare Zero Trust, or through the API.

Ingress rules:

1. Hostname `<origin-host>` to service `https://<internal-ip>:443`, with the origin request host header set to `<public-host>` so IIS serves the right site.
2. Catch-all: `http_status:404`.

Record the choice you make for origin TLS verification. Verification depends on whether the certificate name matches the origin name you use.

### 2. Create the hidden origin path (Access)

1. Create a service token `<token-name>`. Save its client ID and secret in a password manager or Worker secret only.
2. Create a self-hosted Access application for `<origin-host>`.
3. Add one policy that allows only the service token (decision "non_identity"). No user identity should be able to reach the origin directly.
4. Set a session duration that fits your needs.

### 3. Create the DNS records

- `<public-host>`: proxied CNAME to `<tunnel-id>.cfargotunnel.com`.
- `<origin-host>`: proxied CNAME to `<tunnel-id>.cfargotunnel.com`.

Note: if you try to attach the Worker as a custom domain while these records exist, Cloudflare returns a conflict. A route on the zone was simpler for us.

### 4. Build the gate Worker

- Use `optional/gate-worker.js` in the `iis-wildcard-lets-encrypt` repo as a starting point. Do not use it unchanged without reading it.
- Worker secrets: `GATE_USER`, `GATE_PASS`, `ACCESS_CLIENT_ID`, `ACCESS_CLIENT_SECRET`.
- Worker variable: `ORIGIN_HOST` = `<origin-host>`.
- Add a route `<public-host>/*` to the Worker on the zone.

Use a long, random `GATE_PASS`. Shared Basic auth is weak. Plan to move to per-user Access (email one-time codes or your identity provider) when you can.

### 5. Install the connector

1. Install `cloudflared` as a Windows service using the tunnel token.
2. **Do not start it yet.** Set the service to Manual and keep it stopped until steps 4 and 6 pass.
3. Start the service only after the gate is in place. See lessons learned.

### 6. Test before you announce

Test from a machine outside the network. Use `curl.exe` with `--resolve` to point the public name at the Cloudflare edge if DNS is still propagating.

| Test | Expected result |
|---|---|
| `/` (bare host) | 404 |
| `/<app>/` with no credentials | 401 with a login prompt |
| `/<app>/` with correct credentials | 302 to the app's login page |
| `<origin-host>` directly, no service token | 403 |
| Internal access to the app | Unchanged (200 or the app's normal redirect) |

Do not print credentials in test output. Our first test printed a redirect URL with the password in it, and that password had to be rotated.

### 7. Make it survive reboots

Once the tests pass:

```powershell
Set-Service -Name <service-name> -StartupType Automatic
Start-Service -Name <service-name>
```

Use `-StartupType`. `-StartType` is not a valid parameter.

## Operating it

| Task | How |
|---|---|
| Check the connector | `Get-Service <service-name>` should say Running |
| Check the tunnel | Zero Trust dashboard, Networks, Tunnels. Status Healthy with connectors listed |
| Cut off public access fast | `Stop-Service <service-name>`. Internal users are not affected |
| Restore public access | `Start-Service <service-name>` |
| Change the shared password | Update `GATE_PASS` in the Worker, deploy, then test in a private browser window (browsers cache Basic auth) |
| Review traffic | Cloudflare Analytics and Logs, filtered to the public host. Watch 401 counts and request totals by hour |

## Roll back

1. On the app server: `Stop-Service <service-name>`, then uninstall the service with `cloudflared service uninstall`.
2. Delete the Worker route, then the Worker.
3. Delete the Access application, then the service token.
4. Delete both DNS records.
5. Delete the tunnel once the connector is gone.

The internal site does not change during any of these steps.

## Lessons learned

- **Build the gate before starting the connector.** We started the connector before the gate existed, so the public name reached the app without a login for about four minutes. The fix was to stop the connector and build the gate. Check the Cloudflare logs for any window like this.
- **Keep credentials out of output.** Test scripts and session logs printed a password. Rotate any credential that appears in logs.
- **Route beats custom domain for a Worker** when DNS records already exist.
- **Token permissions are easy to miss.** Route creation returned 403 until Workers Routes Write was added to the token.
- **Give propagation time.** Right after a route is created, you can see 404 even though the config is correct. Retest after a short wait.
- **Use curl for these tests.** `Invoke-WebRequest` failed against IIS in our case, and `curl.exe --resolve` worked.
- **Check which certificate you are seeing.** The browser shows Cloudflare's public certificate for the public name. The IIS certificate only matters for the origin connection.

## Open items to decide

- Per-user login instead of a shared password (Cloudflare Access with email codes or your identity provider).
- Traffic alerts (requires a token with Notifications permission).
- Rotating the Cloudflare API token used on the app server after setup.
- Scheduling a periodic review of gate logins and failed attempts.

## Security notes

- A shared gate password on a public page is a single point of failure. Anyone with the password can reach the app's login page.
- The app's own login still protects the data. Keep the app patched and its accounts managed.
- Keep the tunnel token, Worker secrets, and the service token out of scripts, tickets, and chat.

## Disclaimer

This is a description of one setup, shared to help others plan. Review it against your own environment, policies, and any data-protection requirements before you publish anything similar.
