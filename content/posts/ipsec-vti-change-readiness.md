---
title: "The Config Was Ready. The Router Wasn't: Pre-Change Readiness for an IPsec VTI on IOS XE"
date: 2027-01-17
draft: false
categories: ["incident", "security"]
tags:
  - ipsec-vpn
  - ikev2
  - vti
  - cisco-ios-xe
  - isr4000
  - catalyst-8500
  - licensing
  - securityk9
  - change-management
summary: "A reviewed, peer-checked IKEv2 VTI change hit '% Invalid input detected' on the very first crypto line. The cause was a missing securityk9 licence, and the fix needed a reload nobody had approved yet."
description: "Why an IKEv2 IPsec VTI change failed on an ISR4000: securityk9 not enabled. How to check licence, image, routing and approvals before the change window."
cover:
  image: "images/covers/ipsec-vti-change-readiness.png"
  alt: "A router rejects crypto ikev2 proposal with Invalid input detected, because securityk9 shows None"
---

## Introduction

The configuration was reviewed. The rollback was written. The CR was approved. People were waiting for my update.

I pasted the first line of the IKEv2 config on the ISR and got this:

```text
SITE-B-RTR(config)#crypto ikev2 proposal IPSEC-IKEV2-PROP
                               ^
% Invalid input detected at '^' marker.
```

Then four more errors, one for every line that followed.

Nothing was wrong with the configuration. The router simply could not do IPsec. The security licence was not enabled, and enabling it meant a reload, which was not in the change.

This article covers the design briefly, then focuses on the part that actually decides whether a change window goes well: checking that the platform, the routing and the approvals are ready **before** you start.

---

## Environment

| Component | Details |
| --- | --- |
| Site A router | Cisco Catalyst 8500L, IOS XE 17.9 |
| Site B router | Cisco ISR4431, IOS XE 17.9 |
| VPN type | Route-based IPsec, static VTI (`tunnel mode ipsec ipv4`) |
| Key exchange | IKEv2, pre-shared key |
| Crypto | AES-CBC-256, SHA-256, DH group 19, PFS group 19 |
| Tunnel endpoints | Loopback on each router |
| Protected traffic | One host behind each router (/32 static routes) |
| NAT between sites | None |

---

## Why a Route-Based VTI

The requirement was small: encrypt traffic between two hosts across the existing WAN, without touching the WAN configuration or any of the other VPNs on these routers.

A static VTI fits that well:

- **No crypto map on the WAN interface.** The existing transport configuration stays exactly as it is.
- **Loopback endpoints.** The tunnel does not depend on which physical WAN interface is up.
- **Routing decides what is encrypted.** One /32 static route per side sends the protected host into `Tunnel100`. Nothing else enters the tunnel.
- **Dedicated object names.** Every IKEv2 and IPsec object is new (`IPSEC-IKEV2-PROP`, `IPSEC-PROFILE`…), so the rollback removes only what the change added.

The design was not the problem. Readiness was.

---

## What Happened in the Window

### The symptom

Every `crypto ikev2` command was rejected on the ISR4431. The sub-commands (`encryption`, `integrity`, `prf`, `group`) failed too, but only because the parser never entered the proposal. The first error is the only one that matters.

When a whole command family is missing, not just one keyword, the platform is the suspect, not the syntax.

### The check

```text
SITE-B-RTR#show version | include Technology|security
securityk9
Technology Package License Information:
Technology    Technology-package           Technology-package
securityk9       None             Smart License    None
```

`None` under the current package and `None` for the next reboot. The securityk9 technology package was not active, so IOS XE hid the entire crypto command set.

```text
SITE-B-RTR#show license summary
License Usage:
  License                 Entitlement Tag               Count Status
  -----------------------------------------------------------------------------
  throughput              (ISR_4431_1G_Performance)         1 IN USE
```

The only licence in use was the throughput licence.

### The fix

```text
configure terminal
 license boot level securityk9
end
write memory
reload
```

Enabling a technology package on the ISR4000 only takes effect after a **reload**. That is a site outage, and it was not in the approved change.

I stopped the change. Once the router had been reloaded and came back with securityk9 active, the change continued as planned.

### Imagine the reload had been refused

This is the part worth thinking about. If the reload had not been authorised in that window:

- The change fails with zero configuration applied, and nothing is wrong with the configuration.
- Everyone waiting gets "postponed" instead of "done".
- A new CR is needed for the licence and reload, then the original CR is rescheduled.
- The real issue gets reported as "the VPN didn't work", which is not what happened.

All of that came from a two-second `show` command that nobody ran before the window.

---

## The Pre-Change Readiness Checklist

These checks are all read-only. Run them a few days before the window, not five minutes before.

### 1. Platform: can this router actually do it?

```text
show version | include Technology|security|image
show license summary
show platform hardware throughput crypto
```

| Check | Why it matters |
| --- | --- |
| securityk9 active (ISR4000) | Without it, no crypto commands exist. Enabling it needs a reload. |
| Image is not NPE | A `_npe` (No Payload Encryption) image has crypto removed. Only an image change fixes it. |
| HSEC authorisation | Without it, encrypted throughput is capped at about 250 Mbps. Fine for one host pair, a problem for a site VPN. |

If any of these fail, the fix is a **separate change** with its own reload, done before the VPN change.

### 2. Underlay: can the endpoints reach each other without the tunnel?

```text
show ip route <remote_loopback>
ping <remote_loopback> source <local_loopback> repeat 5
```

The route to the remote loopback must use the WAN, never `Tunnel100`. Otherwise the tunnel tries to reach its own destination through itself (recursive routing) and flaps.

### 3. Routing protocols: will anything pick up the new tunnel?

```text
show running-config | section router
```

A broad statement such as `network 10.0.0.0 0.255.255.255` puts the tunnel subnet into the IGP. The routers can then learn each other's loopbacks through the tunnel, which is the same recursive loop. Also check for `redistribute static`, so the new /32s do not leak into the routing domain.

### 4. Filtering: is IKE and ESP allowed end to end?

UDP 500, UDP 4500 and ESP (IP protocol 50) between the loopbacks. That includes the routers' own WAN ACLs and CoPP, not only the firewalls in the path.

### 5. Names and addresses: is anything already in use?

```text
show running-config | section crypto
show running-config | include Tunnel100
```

Pick unique object names and a tunnel subnet that does not exist anywhere else.

### 6. Fail-closed routing: what happens when the tunnel drops?

If the protected host is also reachable through the underlay, losing the tunnel silently sends the traffic **unencrypted** over the WAN. A floating Null0 route prevents that:

```text
ip route <remote_protected_host> 255.255.255.255 Tunnel100
ip route <remote_protected_host> 255.255.255.255 Null0 254
```

Agree this with the application owner first: while the VPN is down, the two hosts cannot talk at all.

### 7. Baseline: what does "no impact" look like?

Measure the RTT between the sites **before** the change. After the change I could show the tunnel at 64–68 ms, but "IPsec did not affect latency" is only provable against a number taken before.

### 8. Approvals: what is pre-authorised if a check fails on the night?

This is the lesson from this change. The CR should say, in advance:

- Is a reload of either router pre-approved as a contingency? If not, who can approve it on the night, and how do you reach them?
- What is the go/no-go point, and what does "no-go" look like?
- Who gets told what, and when, if the window is aborted.

If you can't answer these before the window, the window is not ready.

---

## The Result

Once securityk9 was active, the configuration went in exactly as written.

| Check | Result |
| --- | --- |
| Tunnel100 | up/up on both routers |
| IKEv2 SA | READY: AES-CBC-256, SHA256, DH group 19, PSK |
| IPsec SA | inbound and outbound ESP SAs active, counters increasing both ways |
| Tunnel RTT | 64/65/68 ms (min/avg/max) |
| Traceroute host to host | through the tunnel, about 65 ms |
| File copy across the tunnel | about 10.4 MB/s |

No RTT baseline was taken before the change, so the 64–68 ms can't prove that encryption added nothing, which is exactly why checklist item 7 is there. The other thing to watch afterwards is the `#recv errors` counter in `show crypto ipsec sa` on the ISR, which read 13138 after the change: it should stay flat, not keep climbing.

---

## Key Takeaways

- **`% Invalid input detected` on a whole command family is a platform problem, not a syntax problem.** Check licences and the image first.
- **On the ISR4000, securityk9 has to be active before any IPsec config exists.** Enabling it needs a reload.
- **The approved config is only half the change.** The other half is proving the platform, routing, filtering and approvals are ready.
- **Pre-approve the contingencies.** If a reload might be needed, put it in the CR as an option, with a named approver.
- **Measure before you change.** Without a baseline, "no impact" is an opinion.
- **Fail closed.** A Null0 backup route keeps protected traffic off the clear-text path when the tunnel drops.
