---
title: "100-Day Certificates Start on 15 March: Which Firewalls and Load Balancers Can Renew Themselves"
date: 2027-02-28
draft: false
categories: ["explainer", "security", "automation"]
tags:
  - tls-certificates
  - acme
  - fortigate
  - cisco-asa
  - cisco-ftd
  - palo-alto
  - f5-big-ip
  - netscaler
  - vpn
summary: "From 15 March 2027, a new public TLS certificate lasts 100 days at most, and 47 days from March 2029. Web servers mostly handle this already. VPN gateways, firewalls and load balancers often don't. Here is what each vendor supports, where automatic renewal breaks, and what to do in the next two weeks."
description: "Public TLS certificates drop to 100 days on 15 March 2027. ACME support on FortiGate, Cisco ASA and FTD, Palo Alto, F5 and NetScaler, and how to check it."
cover:
  image: "images/covers/100-day-tls-certificates-firewalls-load-balancers.png"
  alt: "Maximum public TLS certificate lifetime: 398 days until March 2026, then 200, 100 from 15 March 2027, 47 from March 2029"
---

From 15 March 2027, a certificate authority can't issue a public TLS certificate that lasts longer than 100 days. Until that day the limit is 200. Before March 2026 it was 398, and one calendar reminder per device was enough.

Web servers will mostly cope, because many of them have renewed automatically for years. The awkward certificates are on the boxes the network team owns: the VPN portal, the firewall's admin page, the load balancer in front of everything. Those are often renewed by hand, by the one person who remembers how. When one of them expires, remote users see it first.

## What changes, and when

The dates are in the CA/Browser Forum Baseline Requirements, the rules public CAs have to follow:

| Certificate issued | Maximum lifetime | Domain validation can be reused for |
|---|---|---|
| Before 15 March 2026 | 398 days | 398 days |
| From 15 March 2026 | 200 days | 200 days |
| From 15 March 2027 | 100 days | 100 days |
| From 15 March 2029 | 47 days | 10 days |

Three points matter for planning:

- **The issue date decides.** A certificate issued on 14 March 2027 keeps its longer life. Nothing gets cut short on the 15th.
- **Only public certificates are covered.** An internal CA follows your own policy.
- **Validation shrinks too.** By 2029, proving you control the domain becomes something you do about as often as you renew. A process that needs someone to approve an email or add a DNS record by hand won't keep up.

Let's Encrypt has moved faster than the rules require. Since 10 February 2027 its default certificate lasts 64 days, and it plans 45 days in 2028. If a device already renews through Let's Encrypt, the shorter lifetime has reached you.

At 100 days you renew at least four times a year. At 47 days it is eight or more. Multiply that by the number of gateways you run and manual renewal stops being realistic.

## Who can renew without help

ACME is the protocol that lets a device ask for a certificate, prove it controls the name and install the result. This is what I found in vendor documentation:

| Platform | Built-in ACME | How it proves the domain | Main limits |
|---|---|---|---|
| FortiGate (FortiOS) | Yes, since 7.0 | TLS-ALPN-01 on 443 or HTTP-01 on 80 | One name per certificate, no wildcards, no loopback interface |
| Cisco ASA | Yes, from 9.23.1 | HTTP-01 on 80 | No wildcards, one interface per trustpoint, not in multiple context mode |
| Cisco FTD with FMC | Yes, from 10.0.0 (both) | HTTP-01 on 80 | No wildcards, one interface per trustpoint |
| F5 BIG-IP | Yes, from 21.1.0 | HTTP-01 | Older versions need an external client such as certbot or acme.sh |
| NetScaler | Through NetScaler Console | DNS-01 | Console needs credentials for your DNS provider |
| Palo Alto (PAN-OS) | None found | n/a | Renew outside the firewall, then import |

On Palo Alto, a community team member stated in January 2025 that PAN-OS doesn't natively support ACME, and pointed to SCEP instead. I found no ACME entry in the PAN-OS 12.2 new features either. If you run a newer release, check before you build a workaround.

### Don't pick the version for ACME alone

ASA 9.23 is the first train with ACME, and FTD 10.0 is the first on the FTD side. Both are also trains where Cisco's answer to the December SSL VPN flaws is "migrate to a fixed release". I covered that in [the post on CVE-2026-131524](/posts/cisco-asa-ftd-cve-2026-131524-hardening-release/). If ACME is your reason to upgrade a VPN gateway, plan for ASA 9.24 or FTD 10.1, at a build that includes those fixes.

A downgrade has a cost as well. Going back to a version without ACME loses the ACME trustpoint configuration, and the private keys are detached from their certificates after the first save and reboot. Cisco's advice is to export the certificates as PKCS12 first.

## Where automatic renewal breaks

**The CA has to reach the box.** HTTP-01 needs TCP 80 open from the internet to the interface that holds the name. Many networks closed port 80 on the outside interface years ago, for good reasons. Geo-IP filtering is a quieter trap: Let's Encrypt validates from several places around the world, and Fortinet lists blocked regions as a cause of failed renewals.

**Something else owns the port.** Fortinet's list of common causes includes SSL VPN on the same port, the admin HTTPS redirect, a virtual IP on 443, and the default IKE TCP port, which has been 443 since FortiOS 7.6.1. So a FortiGate that renewed without trouble for years can stop after an upgrade or a VPN migration.

**The renewal timer was set for a longer certificate.** FortiGate starts renewing 30 days before expiry by default. ASA and FTD use a percentage of the lifetime instead:

| Certificate lifetime | FortiGate default (30 days before) | ASA or FTD at 80% |
|---|---|---|
| 100 days | Day 70, 30 days to spare | Day 80, 20 days to spare |
| 64 days | Day 34, 30 days to spare | Day 51, 13 days to spare |
| 47 days | Day 17, 30 days to spare | Day 37, 9 days to spare |

Neither one breaks. But at 47 days, 80% leaves nine days to notice a failure and fix it, and that has to cover a holiday week. Let's Encrypt recommends renewing at about two thirds of the lifetime. I'd use the same on a VPN gateway.

**Renewed isn't the same as served.** The new certificate can be on the device while the service still presents the old one, because a profile points at the old object or a commit never happened. Palo Alto documents this kind of mistake for GlobalProtect: if the profile isn't updated after a replacement, the client can report the certificate as revoked.

So check from the outside, the way a client would see it:

```bash
echo | openssl s_client -connect vpn.example.com:443 -servername vpn.example.com 2>/dev/null \
  | openssl x509 -noout -serial -issuer -enddate
```

Run it from a machine outside your network, on a schedule, against every public name you own. Alert when the end date gets closer than your renewal point. That one check catches a failed renewal, a missed commit and a forgotten device, whatever the vendor.

## If the box can't do it

Run the ACME client somewhere else and push the result to the device. For a firewall that shouldn't expose port 80, I prefer this even when built-in ACME exists. With DNS-01, the CA checks a DNS record and never connects to the firewall.

The pattern has four steps:

1. A small internal host runs certbot, acme.sh or a similar client, using DNS-01.
2. It imports the certificate and key through the device's API, then commits.
3. It runs the outside check above and compares serial numbers.
4. It raises a ticket if any step fails.

That host now holds private keys, API credentials for your firewalls and the right to edit DNS. Treat it like the firewalls themselves: a dedicated account per device with the smallest role that can import a certificate, DNS rights limited to the validation records, and no other jobs on the machine.

## One more change on the same day

From 15 March 2027, Chrome's root policy requires new public TLS certificates to be for server authentication only. If a device uses its public certificate to identify itself as a *client*, in a mutual TLS connection for example, that use goes away when the certificate is renewed. Look for it now, because the renewal will succeed and the failure will show up on the other side. Client identities belong on a private CA.

## What to do before 15 March

1. **List every public certificate on network devices**: VPN portals, firewall admin pages, load balancer virtual servers, wireless guest portals. Record the name, issuer, end date and who renews it.
2. **Renew the hard ones early.** A certificate issued by 14 March can still run up to 200 days, which takes you to late September. It buys time for the boxes with no automation. It doesn't solve the problem.
3. **Start the outside check today.** It needs no change on any device.
4. **Automate one low-risk device first.** Force a renewal and confirm the served serial number changes.
5. **Then make it fail on purpose.** Block the validation path, and see whether anyone gets an alert before the certificate runs out.

The fifth step is the one I'd insist on. Every automated renewal works on the day it is set up. What matters is who finds out when it stops, and how many days they have left.

---

*Sources: [CA/Browser Forum, TLS Baseline Requirements 2.3.2, sections 4.2.1 and 6.3.2](https://github.com/cabforum/servercert/blob/main/docs/BR.md) · [Let's Encrypt, "64-Day Certificate Lifetimes Coming Feb 2027"](https://letsencrypt.org/2026/10/07/64-day-certs) · [Chrome Root Program Policy 1.8](https://googlechrome.github.io/chromerootprogram/crp/policy/) · [Fortinet, "Automatically provision a certificate"](https://docs.fortinet.com/document/fortigate/8.0.0/administration-guide/822087/automatically-provision-a-certificate) · [Fortinet, common causes for ACME renewal failure](https://community.fortinet.com/fortigate-3/troubleshooting-tip-common-causes-for-let-s-encrypt-acme-certificate-renewal-failure-129200) · [Cisco, ACME on Secure Firewall ASA](https://www.cisco.com/c/en/us/support/docs/security/secure-firewall-asa/222809-configure-certificate-enrollment-with-ac.html) · [Cisco, ACME on FTD managed by FMC](https://www.cisco.com/c/en/us/support/docs/security/secure-firewall-threat-defense/225683-configure-certificate-enrollment-with.html) · [F5, K000151451](https://my.f5.com/manage/s/article/K000151451) · [NetScaler Console, certificate renewal with ACME](https://docs.netscaler.com/us/en/netscaler-application-delivery-management-software/current-release/infrastructure/ssl-certificate-dashboard/automated-certificate-management-environment.html) · [Palo Alto LIVEcommunity, ACME thread (field report)](https://live.paloaltonetworks.com/t5/next-generation-firewall/is-there-a-way-to-configure-pan-os-to-integrate-with-an-acme/td-p/1003001) · [Palo Alto, PAN-OS 12.2 new features](https://docs.paloaltonetworks.com/ngfw/new-features/by-version/panos/12-2) · [Palo Alto, GlobalProtect "certificate is revoked" after replacement](https://knowledgebase.paloaltonetworks.com/KCSArticleDetail?id=kA14u000000sacJCAQ)*
