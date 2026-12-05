# Plan: link aggregation through a remote server (OpenMPTCProuter-style)

Status: **proposal, not implemented.** This document is a plan: nothing in it
describes behaviour present in the repository today. The technical assumptions
marked *to verify* have not been checked on the reference router.

## Goal

Use several uplinks at once — hotel WiFi, USB tethering, a second WiFi, the
Ethernet WAN — as **one faster and more resilient connection**, the way
[OpenMPTCProuter](https://github.com/Ysurac/openmptcprouter) (OMR) does: the
router splits the traffic across all the WANs, a server on a VPS puts it back
together, and the Internet sees a single public IP, the server's.

What mwan3 already does is different, and stays: failover and load balancing
choose **one WAN per connection**. A single download never goes faster than its
WAN, and a WAN that drops takes its connections with it. Aggregation instead
spreads **a single connection** over several WANs, and a WAN that drops loses
its share without breaking the connection.

## Requirements

These two requirements are fixed; the rest of the plan follows from them.

1. **The server is the original OpenMPTCProuter server**, installed on the VPS
   with the official script
   ([openmptcprouter-vps](https://github.com/Ysurac/openmptcprouter-vps)) and
   **not modified**. The project ships nothing to install on the server, no
   patches and no fork: it is the router that adapts to what the server
   speaks. A user who already has an OMR VPS must be able to reuse it as it is.
2. **The client is optional** and is turned on from the interface, with its
   configuration. Concretely:
   - after deployment nothing changes: no package installed, no capture rule,
     no process running, no change to routing or DNS;
   - the packages are installed only when the user enables the feature from the
     UI, with a confirmation that says what will be installed and how much
     space it takes;
   - turning it off restores the previous routing exactly; removing it also
     uninstalls the packages it brought;
   - the configuration (server, keys, choices) stays saved while the client is
     off, so turning it back on needs no retyping.

## Why not flash OpenMPTCProuter

OMR is a complete firmware, a fork of OpenWrt with its own kernel, packages and
LuCI. Installing it on the GL-MT3600BE (support requested upstream, not yet
available) would mean leaving vanilla OpenWrt 25.12, which is the premise of
this project: the project installs **on top of** an existing OpenWrt and does
not ship a firmware image. OMR also rewrites `network`, `firewall` and the
multi-WAN in its own way, and the two would fight over the same files.

The plan is therefore to bring the **client side** of the OMR model to vanilla
OpenWrt, using only upstream kernel features and packages, and to keep the
**server side** that OMR already provides and maintains.

## How OMR works, in short

| Traffic | Mechanism | Aggregated |
|---|---|---|
| TCP | LAN connections are captured on the router and handed to a local proxy (shadowsocks-rust or xray). The proxy talks to the server over **MPTCP**: one subflow per WAN, and the kernel scheduler spreads the data across them. The server opens the real connection to the destination. | Yes |
| UDP, ICMP, everything else | A tunnel to the server (glorytun, OpenVPN, WireGuard, depending on the version and the choice). | Depends on the tunnel; often failover only |
| Control | An API on the server (`omr-admin`) hands the client keys and parameters. | — |

The key point is that MPTCP is used **only between router and server**: the
destination sites see an ordinary TCP connection coming from the VPS.

## Feasibility on this project

**Yes, it can be integrated**, with one hard prerequisite and some limits that
must be stated plainly.

### Hard prerequisite: MPTCP in the kernel

Recent OMR versions use the **upstream MPTCP** of Linux (v1, in the kernel since
5.6), not the old out-of-tree patches. OpenWrt 25.12 uses a 6.x kernel, so the
code exists; what has to be checked is whether the `mediatek/filogic` build has
it enabled (`CONFIG_MPTCP`, `CONFIG_MPTCP_IPV6`). *To verify on the router*:

```sh
sysctl net.mptcp.enabled        # must exist and be 1
ip mptcp limits show            # needs ip-full, already installed by mwan3-setup
```

If the option is missing it **cannot** be fixed with an `apk add`: it would take
a custom kernel, that is a custom firmware, which contradicts the premise. In
that case only plan B below remains.

### Compatibility with the original server

Requirement 1 means the router must speak, unchanged, the protocols the OMR
server offers. The server exposes several services; the client needs only a
subset, and each one has an equivalent in the upstream OpenWrt feeds. Ports and
defaults below come from the OMR documentation and are *to verify* against the
version of `openmptcprouter-vps` in use before writing code.

| Server service | Role | Router side | Upstream OpenWrt | Use |
|---|---|---|---|---|
| shadowsocks-rust, MPTCP | TCP proxy (aggregation) | `sslocal` with `mptcp` | `shadowsocks-rust-sslocal` | **Phase 1, default** |
| xray (VLESS/VMess/Trojan), MPTCP | Alternative TCP proxy | `xray` client | `xray-core` | Phase 3, only if the server was installed with it |
| OpenVPN | Tunnel for UDP and the rest | `openvpn` client | `openvpn-openssl` | Phase 1, UDP with failover |
| WireGuard | Tunnel for UDP and the rest | netifd `proto wireguard` | already installed by the project | Phase 1 alternative, if the server version provides it |
| glorytun (TCP/UDP) | OMR's default tunnel, multipath UDP | `glorytun` | **not in the feeds** | Phase 4 / plan B only |
| `omr-admin` API | Hands out keys and settings to the client | `uclient-fetch` + `jsonfilter` | already present | Phase 3, automatic configuration |

What this implies:

- **No server changes are needed** for phases 1–3: the user installs the OMR
  VPS script as documented, picks shadowsocks-rust as proxy (OMR's usual
  default) and OpenVPN or WireGuard as tunnel, and copies the parameters the
  script prints into the router's UI.
- **The server must use upstream MPTCP (v1).** The old OMR kernels with the
  out-of-tree MPTCP v0 do not interoperate with the v1 of the OpenWrt kernel:
  a v0 server would see plain TCP and aggregation would silently not happen.
  The minimum supported server version is set in phase 0 and checked by
  `agg_test`, which reports "server reachable, but no MPTCP" as a distinct
  outcome instead of a generic failure.
- **glorytun is the only gap**: the default OMR tunnel is not packaged for
  vanilla OpenWrt. It is avoided by choosing OpenVPN/WireGuard on the server,
  which the official script offers; the price is UDP in failover instead of
  aggregated until phase 4.
- **The `omr-admin` API** is an interface of the OMR client, not a public
  contract, and can change between versions. It is therefore an optional
  convenience (phase 3): the manual configuration always works and is the
  reference path.
- **Server-side features** that assume the official OMR client (port
  forwarding towards the router, server-side statistics, multiple users) are
  out of scope for the first version and evaluated one by one.

### Limits to state in the UI and in the docs

- **A VPS is needed**, paid for and managed by the user, with the OMR server
  installed (`openmptcprouter-vps` script, Debian/Ubuntu). The project does not
  install or manage the server; it only connects to it.
- **The total speed is capped by the VPS** (its bandwidth and the latency
  towards it). Aggregating two slow hotel links through a distant VPS can be
  slower than one link alone.
- **UDP is not aggregated** in the first version: it goes over a single WAN with
  failover. This includes QUIC (HTTP/3), video calls and games. Browsers fall
  back to TCP when QUIC is blocked, so blocking UDP/443 towards the proxy is an
  option to make the web aggregate.
- **CPU cost**: proxy encryption runs on the router's four cores. The real
  throughput of shadowsocks-rust with AES-GCM on this SoC is *to measure*;
  `tools/measure-scan-impact.*` is the model for a measurement script.
- **The public IP becomes the VPS's**: some sites, streaming services and banks
  treat datacenter IPs differently.
- **Captive portals** must be logged into before aggregation can start, and
  each WAN has its own portal.

## Architecture of the integration

```mermaid
flowchart LR
    LAN[LAN devices] --> FW["fw4: capture of LAN TCP"]
    FW --> SS["sslocal (redir, MPTCP)"]
    SS -->|subflow| W1[wwan_radio0]
    SS -->|subflow| W2[wan_usb]
    SS -->|subflow| W3[wan]
    W1 & W2 & W3 --> VPS["VPS: OMR server"]
    VPS --> NET[Internet]
    LAN -->|UDP| TUN["UDP tunnel, one WAN with failover"] --> VPS
```

It reuses the project's existing pieces rather than duplicating them:

| Piece | Existing | Aggregation |
|---|---|---|
| WAN list and state | `travel.uplinks`, netifd, `wan` zone | Source of the MPTCP endpoints |
| Per-WAN routing | mwan3, one table per interface | Source-address rules so each subflow leaves through its own WAN |
| Health checks | mwan3 tracking | Decide which endpoints are active |
| Mode constraints | `policy_json`: `balance`, `ts_exit`, `wireguard` | New atom `aggregate` |
| Portal bypass | Table 97, `portal_resolve` | Portal traffic never enters the proxy |
| Kill switch | `travel_killswitch`, LAN → WAN | With aggregation on, "traffic not through the VPS" is what gets blocked |
| Hotplug | `30-travel-usb`, `40-travel-vpn` | New WAN up/down → update endpoints |

### Router components

1. **`/usr/share/travel/mptcp.sh`** — the single place that turns aggregation on
   and off, following the `wg.sh` model (`wg_switch`): `mptcp_switch on|off
   <ui|toggle|profile>`. It writes sysctls, MPTCP endpoints, rules, nft capture
   and starts or stops the proxy, and it is idempotent: asking for a state that
   is already true changes nothing.
2. **MPTCP endpoints**: one `ip mptcp endpoint add <wan address> dev <device>
   subflow` per WAN that is up and passing mwan3 tracking, plus `ip mptcp
   limits set subflows N add_addr_accepted N`. They are recomputed by a hotplug
   script (`/etc/hotplug.d/iface/50-travel-mptcp`) and by an mwan3 user script
   when a WAN changes state. `mptcpd` is an alternative to evaluate if it is in
   the 25.12 feed.
3. **Source routing**: a subflow bound to the address of `wan_usb` must leave
   from `wan_usb`, whatever the main table says. Rules `from <address> lookup
   <mwan3 table of that interface>` in a priority range of our own, kept away
   from mwan3 (1000+), from the portal (90) and from the VPN (899–901). Whether
   netifd's `ip4table` is enough instead is *to verify*.
4. **Proxy**: `shadowsocks-rust` (`sslocal`, OpenWrt packages feed) in `redir`
   mode with the `mptcp` option, towards the server port configured by OMR. The
   alternative is `xray-core`, also in the feed, if the OMR server is set up for
   it. The package choice follows what the OMR server version in use offers.
5. **TCP capture**: an fw4 include (`/usr/share/nftables.d/...`) that redirects
   LAN TCP to the proxy port, **excluding**: private and router destinations,
   the VPS address (otherwise the proxy would capture itself), the portal
   bypass marks and the Tailscale range `100.64.0.0/10`.
6. **UDP**: phase 1 sends UDP through the proxy's UDP relay (or a WireGuard
   tunnel to the VPS) over the best WAN chosen by mwan3. Real UDP aggregation is
   phase 4.
7. **DNS**: with aggregation on, DNS goes to the server (through the tunnel),
   not to the resolver of the current WAN, so name resolution does not change
   with every network or reveal the hotel's resolver.

### Configuration

A new section in `/etc/config/travel`, without secrets in other files:

| Type/section | Fields |
|---|---|
| `aggregate 'aggregate'` | `enabled` (default `0`), `installed`, `server` (host/IP), `proxy` (`shadowsocks`, later `xray`), `ss_port`, `ss_method`, `ss_key`, `udp_mode` (`openvpn`, `wireguard`, `relay`, `off`), tunnel parameters, `wans` (list of WANs to use; empty = all), `block_quic`, `api_user`/`api_key` (phase 3) |

The section is created empty by `setup.sh` with `enabled=0`, so the client is
off after every deployment and every update. `installed` records whether the
packages were added by the feature, so that removal uninstalls only what it
installed.

Import from the OMR server: the VPS script prints the parameters at the end of
the installation and saves them in a file on the server. Phase 1 accepts them
typed or pasted into the UI form; phase 3 can read them from the `omr-admin`
API given the server address and its key.

### Lifecycle from the interface

| State | What exists on the router | Action in the UI |
|---|---|---|
| Not installed (default) | Only the empty `travel.aggregate` section | "Set up": form with server and keys, then "Install and enable" |
| Installed, off | Packages and configuration; no process, no rules | Switch on; edit configuration; "Remove" |
| On | `sslocal` and tunnel running, endpoints, rules, capture | Switch off; live status per WAN |
| Suspended | As "on" minus the capture (server down, no WAN alive) | Shows the reason; returns to "on" by itself |

Installing needs Internet on at least one WAN, like the other on-demand
dependencies (`online.sh`). Turning off goes through the same `mptcp_switch
off` that removes endpoints, rules and capture before stopping the processes,
so there is no moment in which LAN traffic is captured towards a proxy that is
no longer there.

### RPC and ACL

New methods in the `travel` plugin, with English messages and error codes
(`fail_code`) translated in `frontend/src/i18n/backend.ts`:

| Method | Purpose |
|---|---|
| `agg_install` / `agg_remove` | Installs or uninstalls the packages on demand, reporting progress and space used |
| `agg_get` | Configuration (key masked), state of proxy, endpoints and subflows (`ip mptcp endpoint show`, `ss -M`), per-WAN traffic and the `policy` object |
| `agg_save` | Validates and saves the parameters; empty secret fields mean "unchanged", like `wg_save` |
| `agg_toggle` | `enabled` on/off through `mptcp_switch` |
| `agg_test` | Reaches the server from **each** WAN separately and reports per-WAN latency and MPTCP handshake outcome |

The ACL in `acl.d/travel.json` grants them with the same rules as the WireGuard
methods.

### Mode compatibility

`policy_json` gains a fourth atom, `aggregate`, with `blocked_by` and `reason`
like the others:

- **aggregate ⟂ balance**: balancing and aggregation both decide how to spread
  traffic over the WANs; with aggregation on, mwan3 stays in failover for the
  router's own traffic and for UDP.
- **aggregate ⟂ wireguard (full tunnel)** and **⟂ ts_exit**: both capture the
  default route; stacking them on the proxy is possible in theory but is not a
  first-version case.
- Tailscale as an ordinary connection to the tailnet and as subnet router stays
  compatible: its traffic is excluded from capture.

### Interface

- A new **Aggregation** screen next to VPN: server, key, which WANs, UDP mode;
  an on/off switch with the `policy` explanation when it is blocked.
- Status: a row per WAN with its subflow (active, backup, down), its share of
  traffic and its latency to the server; the public IP seen from outside.
- Dashboard: a badge "Aggregated over N connections" in place of the active WAN.
- Physical switch: `aggregate` as a new switch action, through the same
  `mptcp_switch`.
- Profiles: the `aggregate` flag in the snapshot (configuration, not keys).
- Simulator: aggregation scenarios in `mock.ts` (subflow drops, server down).
- Every new text in Italian and English in `frontend/src/i18n/`.

### Fail-safe behaviour

- **Server unreachable**: the capture rule is removed and traffic goes back to
  normal mwan3 routing, unless the kill switch is on, in which case traffic is
  blocked and the UI says why. The daemon checks the server every 20 s, like
  the kill-switch re-arm.
- **Captive portal**: a portal detected on a WAN removes that WAN from the
  endpoints until login; the portal flow (table 97) is untouched.
- **No WAN passes tracking**: aggregation suspends itself, it does not delete
  the configuration.
- `setup.sh` never turns aggregation on: it only installs packages if the user
  enables the feature.

## Phases

| Phase | Content | Outcome |
|---|---|---|
| **0 — Checks** | `CONFIG_MPTCP` on the filogic kernel of 25.12; the current `openmptcprouter-vps` version, its kernel (MPTCP v1), ports, proxy and tunnel choices; availability of `shadowsocks-rust-sslocal` / `xray-core` / `mptcpd` for the target in the 25.12 feed; throughput of the proxy on the SoC; a manual test with the OMR server on a VPS, two WANs, `ip mptcp` by hand and `sslocal` from the shell. | Go / no-go, with numbers |
| **1 — Backend MVP** | `mptcp.sh`, endpoints, source rules, nft capture, sslocal, UDP over relay with failover, `agg_get`/`agg_save`/`agg_toggle`, the `aggregate` atom in `policy`. Configuration typed by hand. | Aggregated TCP through the CLI and ubus |
| **2 — Interface** | Aggregation screen, dashboard, i18n, simulator, docs (`architecture.md`, `README.md` and `README-it.md` together). | Usable from the phone |
| **3 — Integration** | Hotplug and mwan3 tracking driving the endpoints, portals, kill switch, physical switch, profiles, `agg_test`, import from `omr-admin`, DNS through the server. | Behaves well when networks change |
| **4 — UDP and refinements** | Real UDP aggregation (multipath tunnel), QUIC blocking option, IPv6 through the server (see below), backup subflows for metered links (a phone tether used only when the others fail). | Complete feature |

### IPv6

The first version must not leave a **leak**: with aggregation on, LAN IPv6
traffic would go out directly through a WAN, bypassing the server. Phase 1
therefore stops announcing global IPv6 to the LAN while aggregation is on (the
ULA stays), and phase 4 evaluates carrying IPv6 through the server. The same
caution as the IPv6 section of the architecture applies: an IPv6 route that
leads nowhere fails silently, because IPv4 keeps working.

## Plan B: without MPTCP in the kernel

If phase 0 finds MPTCP disabled, aggregation is possible only in user space,
with a **multipath UDP tunnel** that spreads packets over the WANs (glorytun-udp
is the one OMR uses). It is not in the upstream OpenWrt feeds: it would have to
be built for `aarch64_cortex-a53` and distributed by the project, which today
copies only scripts and static files. It covers UDP as well as TCP, but TCP
inside a tunnel reacts worse to uneven links than real MPTCP. It is a heavier
choice to maintain and would be decided only after phase 0.

## What changes in the repository

| Path | Change |
|---|---|
| `package/travel/files/usr/share/travel/mptcp.sh` | New: switch, endpoints, rules, capture |
| `package/travel/files/usr/libexec/rpcd/travel` | `agg_*` methods, `aggregate` atom in the policy |
| `package/travel/files/usr/share/rpcd/acl.d/travel.json` | New methods |
| `package/travel/files/etc/hotplug.d/iface/50-travel-mptcp` | New: endpoints follow the WANs |
| `package/travel/files/usr/share/travel/traveld.uc` | Server check, suspension and re-enable |
| `package/travel/files/usr/share/travel/setup.sh` | `travel.aggregate` section, packages on demand |
| `frontend/src/screens/Aggregation.tsx`, `lib/aggregate.ts` | New screen and API |
| `frontend/src/i18n/aggregate.tsx`, `i18n/backend.ts` | IT/EN texts and error codes |
| `frontend/src/lib/mock.ts` | Scenarios |
| `docs/architecture.md`, `README.md`, `README-it.md` | Docs, once implemented |
