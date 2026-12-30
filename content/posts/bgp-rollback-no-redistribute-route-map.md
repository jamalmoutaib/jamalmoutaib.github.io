---
title: "One 'no' Command, Half a Rollback: When BGP Redistribution Stays On Without Its Filter"
date: 2027-01-31
draft: false
tags: ["bgp", "redistribution", "route-map", "cisco-ios-xe", "rollback", "change-management"]
categories: ["incident", "architecture"]
summary: "A BGP rollback command removed only the route-map, leaving static redistribution unfiltered and routes advertised to the wrong region. Here is the fix."
description: "A BGP rollback command removed only the route-map, leaving static redistribution unfiltered and routes advertised to the wrong region. Here is the fix."
cover:
  image: "images/covers/bgp-rollback-no-redistribute-route-map.png"
  alt: "The command no redistribute static route-map RT-FAILOVER leaves redistribute static in BGP with no filter"
---

## The short version

During a rollback, I typed a `no` command that the switch accepted without any error. It did not remove what I thought it removed. The result was a P1: static routes that had been deliberately filtered out of BGP were suddenly advertised to our carrier.

## State and impact

A change had moved a client's application traffic from an existing circuit to two new circuits. Every test passed during implementation. The next morning, users at several sites reported intermittent latency, and the decision was made to roll back that evening.

One step of the rollback touched BGP on a core switch at a regional hub. That step caused a second incident: routes for a cloud platform were advertised from one region towards another over our carrier. The P1 lasted about two hours.

## Environment

- Cisco IOS-XE core switch, BGP with static routes redistributed into it
- A route-map attached to the redistribution, acting as a failover filter so that only selected statics reach BGP

The original configuration looked like this:

```
router bgp 64496
 address-family ipv4
  redistribute static route-map RT-FAILOVER
```

## What I ran, and what it did

To roll back, I removed the redistribution using the command as it appeared in the config:

```
router bgp 64496
 address-family ipv4
  no redistribute static route-map RT-FAILOVER
```

The switch accepted it with no warning. But under `router bgp`, a `no redistribute` with a keyword removes that keyword, not the whole statement. Cisco's [IOS XE IP Routing Configuration Guide](https://www.cisco.com/c/en/us/td/docs/routers/ios/config/17-x/ip-routing/b-ip-routing/m_iri-iprouting.html) calls this the subtractive keyword method: under BGP, OSPF and RIP, `no redistribute` removes only the keywords you list. Its own example is `no redistribute static route-map interior`, which leaves `redistribute static` in place with no filter. EIGRP and IS-IS behave differently and remove the whole statement. So the resulting config was:

```
router bgp 64496
 address-family ipv4
  redistribute static
```

The filter was gone, and the redistribution was still there. Every static route on the switch was now eligible for BGP, including the ones the route-map had been holding back.

## Diagnostic path

The engineer troubleshooting the platform issue noticed that its routes had been refreshed, and a traceroute showed traffic taking the other region's path. The timing lined up with the last rollback step on the core switch.

## Root cause

The command I used matched the line in the running config, but it removed only the route-map. In the absence of an error, there was no signal that the redistribution was still active. The route-map had been the only thing stopping those static routes from reaching BGP, so removing it changed what was advertised to the carrier.

## Fix

```
router bgp 64496
 address-family ipv4
  no redistribute static
```

With no keyword, this removes the whole redistribution statement. Once applied, routing returned to normal.

## Lessons

1. **An accepted command is not a verified result.** The switch never complained. The only way to know the intended end state is to look at it, using `show running-config | section router bgp` after each step.
2. **Check what you advertise, not just what you configure.** After any BGP or redistribution change, including a rollback, compare `show ip bgp neighbors <peer> advertised-routes` against what you expect.
3. **Write the expected config next to every rollback step.** If the plan says what the section should look like afterwards, a mismatch shows up immediately.
4. **Rollbacks deserve the same review as the change.** The rollback was the part that caused the P1.

---

*Part of The War Room series: real incidents, anonymised, with the mistakes left in.*