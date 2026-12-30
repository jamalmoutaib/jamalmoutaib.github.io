---
title: "Belgium's DNS Blocking Order: Why Public Resolvers Are Leaving, and What to Audit Before 9 January 2027"
date: 2026-12-20
draft: false
categories: ["explainer", "architecture"]
tags:
  - dns
  - public-resolvers
  - cloudflare
  - opendns
  - google-public-dns
  - resilience
  - dhcp
  - belgium
summary: "A Brussels court order makes public DNS resolvers block sports-piracy domains for Belgian users. Cisco has suspended OpenDNS and Cloudflare withdraws 1.1.1.1 on 9 January 2027, while Google complies. Here is what changes and what to check in your own network."
description: "Belgium's DNS blocking order explained: OpenDNS suspended from 17 Dec, 1.1.1.1 gone on 9 Jan 2027, Google returning REFUSED. The resolver audit to run now."
cover:
  image: "images/covers/belgium-dns-blocking-order-public-resolvers.png"
  alt: "In Belgium: Cisco OpenDNS suspended, Cloudflare 1.1.1.1 ends 9 January 2027, Google 8.8.8.8 blocks the listed domains"
---

On 9 January 2027, Cloudflare stops serving 1.1.1.1 to anyone whose IP address geolocates to Belgium. According to Cisco's notice, OpenDNS has been unavailable there since 17 December. Both addresses tend to end up in DHCP scopes, firewall forwarders and appliance defaults. Often someone typed them in years ago as a quick fix and nobody has looked at them since. Now a court order has removed them for a whole country with a few weeks' notice, over the holidays. That is worth an hour of any network team's time, inside Belgium or not.

## What the court ordered

The case goes back to 28 March 2025. At the request of DAZN and The 12th Player, the President of the French-speaking Business Court of Brussels issued an ex parte order (ref. RR/25/00020). It covers the five Belgian access providers (VOO, Orange Belgium, Proximus, Telenet and Digi) and three public resolver operators: Cloudflare, Google and Cisco.

The resolver operators must block, "from Belgian territory", a list of domains that the court found give access to infringing sports streams. The list is a moving target: mirrors, redirections and copycat sites get added as the Belgian anti-piracy department or DAZN notify them, and names that no longer serve the target sites get unblocked. Updates are tied to the football calendar. DAZN names the matchday each update is for, the operators get it about a week ahead, and the blocks must be live 1 hour 30 minutes before kick-off. There is at most one update a week, with up to 100 new sites. The 2025 order set the penalty at €100,000 per day of non-compliance.

Google, Cloudflare and Cisco challenged it. On 20 August 2026 the same court, now hearing both sides, mostly confirmed the order, with these changes:

- **No notice page.** The original order also required operators to redirect users to a notice page. The court removed that duty for the resolver operators.
- **Cisco OpenDNS LLC dropped.** The court declared the case against that entity inadmissible. The department notes it no longer runs the service itself since Cisco acquired it. Cisco Systems Inc. stays bound.
- **Deadlines.** The resolver operators get three months from service of the ruling to put the blocks in place, then five days for each update.
- **A softer penalty.** The €100,000 only becomes due after those three months, and only counts days when matches DAZN holds rights to are broadcast live. It doesn't apply to under-blocking caused by an exceptional geolocation error. It stops at €20 million per operator.

The court orders themselves are not public. The details above come from the department's decision of 7 September 2026, which quotes them.

Whether DNS blocking is the right tool against sports piracy is for the courts to settle, and the appeals are still running. This post stays out of that. The operational risk is the same whichever way they rule.

## How each operator responded

| Operator | Service | Response | Date | Source |
|---|---|---|---|---|
| Cisco | OpenDNS (208.67.222.222, 208.67.220.220) | Suspended for users in Belgium; appeal pending | From 17 Dec 2026 | Cisco notice |
| Cloudflare | 1.1.1.1 (1.1.1.1, 1.0.0.1, 2606:4700:4700::1111, ::1001) | Withdrawn for Belgium-geolocated clients, which get a DNS error; appeal pending | 9 Jan 2027 (moved from 2 Jan) | Cloudflare blog |
| Google | Google Public DNS (8.8.8.8) | Complies: listed domains return `REFUSED`, optionally with Extended DNS Error 16 (Censored) | In force | Google "Blocking Behavior" page |

Cisco's argument to the Belgian department sums up the engineering problem. In its words, the global public DNS architecture "does not allow for the implementation of selective, geolocated and dynamic blocking as required by the order". The order asks for blocking that is:

- **selective**: a specific list of names,
- **geolocated**: only for clients that geolocate to Belgium,
- **dynamic**: updated within days, and timed against a match calendar.

All of it has to run on an anycast resolver serving the whole world. Cisco says switching OpenDNS off for Belgium is the only measure it can technically take. Cloudflare reached the same answer for 1.1.1.1 and calls withdrawal its "only viable option" for avoiding the penalties, which it says start to accrue in January, before its appeal can be heard. Google already operates per-country court-ordered blocking (Belgium is on its list next to Australia, France, India, Italy and Portugal) and absorbed one more list.

Cisco's own commercial products are a different case. Cisco says registered Umbrella and Secure Access devices and networks are not affected. The suspension hits the public OpenDNS resolvers.

My reading of why the operators split this way: Google already had the machinery. It runs court-ordered block lists country by country, so Belgium meant one more list in a system that was already built and tested. Cisco and Cloudflare would have had to build that system first, on a global anycast service. It would need a geolocation decision on every query and a list that changes within days, with blocks timed to kick-off. Cisco says the changes would compromise the performance, stability and security of the service, and Cloudflare calls them unworkable. With penalties of up to €20 million each accruing before the appeal is heard, leaving the country is the cheaper and cleaner move. That's my interpretation of their public statements, not something either company has said in those words.

## What failure looks like

This is the part that will cost helpdesks time. Cloudflare will answer Belgium-geolocated clients with a DNS error instead of a valid answer. There is no notice page and no explanation. Applications just fail to resolve names.

Three details make it harder to spot:

- **Two addresses, one resolver.** 1.0.0.1 is a second address for the same Cloudflare resolver. A DHCP scope or forwarder list that holds both has no fallback once Cloudflare withdraws.
- **Geolocation, not location.** The trigger is the client's egress IP geolocating to Belgium. Cloudflare warns that users in northern France and the southern Netherlands may be caught. The CCB notes it's the egress IP that counts, not where the user is.
- **The symptom looks like a dead link.** IP connectivity works and names don't. The CCB advises helpdesks to ask first which resolver the device uses.

Google's behaviour is different and more visible: a `REFUSED` response code. Google says it may add Extended DNS Error 16 (Censored), so a client that reads the EDE can tell a policy block from a broken path.

## The audit: where public resolvers hide

The CCB's advisory gives the list. Here it is as an audit order for an enterprise or campus network:

1. **DHCP option 6** in every scope, including guest, branch and OT/IoT VLANs.
2. **Forwarders** on domain controllers, firewalls and any internal recursive resolver (Unbound, BIND, Pi-hole upstreams).
3. **Static resolver settings** on servers, routers, switches, wireless controllers and appliances.
4. **Encrypted DNS profiles**: DoH settings pushed to browsers, and Android Private DNS on managed phones.
5. **Applications** that carry their own resolver configuration.
6. **Hardcoded resolvers** in printers, cameras, TVs, sensors, NAS boxes and access points. Cloudflare warns that where the manufacturer offers no update, some won't work again until they're replaced.

For the change itself:

- **Replace, don't just add.** Move to a resolver you control or another service, and make the secondary come from another operator, not a second address of the first.
- **Test the failure.** Flush caches and confirm names still resolve with 1.1.1.1 unreachable.
- **Monitor it.** Add a synthetic query to 1.1.1.1 from each site, so the withdrawal shows up in monitoring before it shows up in tickets.

For a single machine, Cloudflare's check page (one.one.one.one/help) shows whether it is "Connected to 1.1.1.1". As the CCB points out, one browser saying "No" doesn't clear the rest of the estate. The scopes and forwarders still need checking.

If I were setting the rule for an enterprise network, it would be this: clients never talk to a public resolver directly. They use internal resolvers that you run and monitor. Those resolvers either do full recursion themselves or forward to at least two different operators. Then, for each site, you need to know how you would find out that an upstream had stopped answering. Set up that way, an event like this one means changing one forwarder setting. Without it, you are searching through hundreds of devices.

## Beyond Belgium

Belgium isn't the first case. Cloudflare's post notes that Quad9 has already pulled out of France over the same kind of order. A free public resolver is a third-party service you have no contract with, and any country's courts can switch it off. Treat it like any other upstream dependency: know where it is configured, make sure the backup comes from a different operator, and monitor it from where your users are. Then run the audit above, whether or not you have a single user in Belgium.

---

*Sources: [Belgian FPS Economy, Anti-Piracy Department, decision 260907-BAPO-D-FR-025 of 7 Sep 2026 (English copy)](https://torrentfreak.com/images/260907-BAPO-D-FR-025-EN.pdf) · [Cloudflare, "Cloudflare's forced withdrawal of 1.1.1.1 from Belgium"](https://blog.cloudflare.com/1111-withdrawal-from-belgium/) · [Cisco, "OpenDNS Service Unavailable to Users In Belgium"](https://community.cisco.com/t5/security-knowledge-base/opendns-service-unavailable-to-users-in-belgium/ta-p/5590519) · [Cisco, "Cisco OpenDNS Shutdown in Belgium will not Impact Umbrella Customers"](https://community.cisco.com/t5/umbrella-announcements/cisco-opendns-shutdown-in-belgium-will-not-impact-umbrella/ta-p/5591194) · [Google Public DNS, "Blocking Behavior"](https://developers.google.com/speed/public-dns/blocking) · [Centre for Cybersecurity Belgium advisory](https://ccb.belgium.be/advisories/warning-cloudflare-1111-withdrawal-belgium-check-your-dns-resolver-2-january)*
