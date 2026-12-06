# Network Transport Policy

HIVE provides separate controls for exposure, outbound routing, and DNS resolution.
The controls are not independent booleans: the backend validates the complete proposed
state and rejects incompatible combinations before writing settings or starting processes.

## Settings

### Exposure

- **Cloudflare quick tunnel** starts `cloudflared` against HIVE's loopback web listener
  and captures the temporary `trycloudflare.com` URL for copy/open actions.
- A public tunnel is an exposure mode, not a route-to-Tor option.

### Outbound route

- **Tor routing** uses the configured local SOCKS address.
- **Tor/onion posture** declares a Tor-oriented isolation policy.
- **Tailscale** provides private overlay routing.
- **Global proxy** provides a separate upstream proxy route.

HIVE does not allow two route-level providers to own the same outbound path.

### DNS

- **DNSCrypt** starts a local resolver with a curated profile.
- **Cloudflare** profile: DNSCrypt/HTTPS transport, advertised no-logging and DNSSEC support.
- **Quad9** profile: DNSCrypt transport, advertised no-logging and DNSSEC support.

Reverse DNS/PTR support is a separate capability. The current curated profiles do
not advertise reverse-DNS/PTR support, so enabling **Require reverse DNS** intentionally
rejects both profiles until a verified profile is added.

## Conflict rules

The backend returns HTTP `409` with structured entries:

| Code | Blocked state |
|---|---|
| `DNSCRYPT_TOR_CONFLICT` | DNSCrypt plus Tor routing or onion posture |
| `TUNNEL_TOR_CONFLICT` | Cloudflare quick tunnel plus Tor routing or onion posture |
| `TOR_TAILSCALE_CONFLICT` | Tor plus Tailscale |
| `TOR_PROXY_CONFLICT` | Tor plus a global proxy |
| `DNSCRYPT_RESOLVER_UNKNOWN` | Resolver profile not in HIVE's verified catalog |
| `DNSCRYPT_CAPABILITY_MISMATCH` | Profile does not meet selected strict flags |

The UI opens an "Incompatible Network & Privacy Settings" dialog listing every
returned conflict. The invalid state is not applied.

## Lifecycle

- Disabling a component cancels or stops its HIVE-managed process.
- Enabling Cloudflare Tunnel requires `cloudflared` in `PATH`.
- Enabling DNSCrypt requires `dnscrypt-proxy` in `PATH`.
- DNSCrypt configuration is generated under HIVE's runtime data directory.
- Child-process failures roll the corresponding enabled setting back to disabled.
- A restart reconciles persisted desired state with available binaries.

## Verification

1. Open **System > Network**.
2. Enable DNSCrypt and confirm status, resolver, and capability badges.
3. Enable Tor routing or onion posture and confirm a conflict dialog appears.
4. Confirm the settings remain unchanged after dismissing the dialog.
5. Enable Cloudflare Tunnel only while Tor/onion is disabled.
6. Confirm HIVE shows the generated `trycloudflare.com` URL.
7. Disable the tunnel and confirm the URL and running state are cleared.
