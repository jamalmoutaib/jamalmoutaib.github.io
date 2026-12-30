---
title: "MPLS to SD-WAN Migration: Start at the Data Center, and Plan the Loop Before It Happens"
date: 2027-03-14
draft: false
categories: ["explainer", "architecture"]
tags:
  - sd-wan
  - cisco-sd-wan
  - mpls
  - migration
  - omp
  - bgp
  - routing-loops
summary: "During an MPLS to Cisco SD-WAN migration, migrated and legacy sites must keep talking. The data center is the bridge, and two DC edges redistributing between OMP and the LAN is where routing loops start. Here is the order of work and the loop controls Cisco documents."
description: "Moving sites from MPLS to Cisco SD-WAN: why the data center goes first as transit, how the two-edge redistribution loop forms, and the controls that stop it."
cover:
  image: "images/covers/mpls-to-sdwan-migration-data-center-transit.png"
  alt: "The data center links a legacy branch and an SD-WAN branch during the migration"
---

A WAN migration is never a single night. For weeks or months you run two networks: sites already on SD-WAN and sites still on MPLS, and they still have to reach each other. How well that works decides how smooth the whole project feels. Most of the hard design work happens in that in-between phase, well before the final cutover.

This post walks through the order Cisco's SD-WAN design and migration guides recommend, and the routing loop that design has to plan for from day one.

## Start at the data center

Cisco's guidance is to migrate the data center first. Once the DC has SD-WAN edges, it can act as the transit point between the two worlds:

- An SD-WAN branch reaches the DC over the overlay.
- A legacy MPLS branch reaches the DC over MPLS, as it always has.
- Traffic between a migrated branch and a legacy branch goes through the DC, where the SD-WAN edges and the MPLS side meet.

This means every branch can be moved on its own schedule. A site cutover touches only that site. Nothing else has to change at the same time.

My view: treat the DC phase as its own project with its own success criteria. It is the riskiest step, it carries every site's traffic, and every later branch cutover depends on it being solid.

## Where the loop comes from

A data center almost always has two SD-WAN edges, for redundancy. Each one learns branch routes from OMP (the SD-WAN control plane) and redistributes them into the LAN routing protocol so the DC core can reach the branches. Each one also learns routes from the LAN and redistributes them into OMP so the branches can reach the DC.

With two edges doing both, a route can go full circle: OMP into the LAN on edge A, LAN back into OMP on edge B, and out to the overlay again as if the DC owned it. Now the overlay has two versions of the same prefix with different paths, and traffic can loop or take a path nobody intended. The MPLS side adds another way in, because routes from legacy sites arrive in the DC through MPLS as well.

Two defaults are worth knowing before you start:

- An edge advertises its connected and static routes into OMP by default.
- OMP routes are not redistributed into BGP by default. You have to turn that on, which means every place it is on is a place you chose.

## The controls Cisco documents

The design guide and the TAC write-up on DC loops list several ways to stop a redistributed route from coming back in. Which one fits depends on the LAN protocol:

- **BGP to the core, same AS on both edges.** If both DC edges use the same AS number and peer eBGP with the core, standard BGP loop prevention drops a route that already carries the edges' own AS.
- **Route tags or communities.** Mark prefixes when one DC edge redistributes them into the LAN, and filter them on the other edge when it learns from the LAN side.
- **Overlay AS.** Give the overlay its own AS number so OMP routes carry it when redistributed into BGP. Edges with the same overlay AS count as one AS, so they do not forward a route that already carries it. On IOS XE edges it is set under OMP, from `config-transaction`:

  ```text
  sdwan
   omp
    overlay-as 64512
  ```

- **Site of Origin (SoO).** Mark routes with the site they came from and filter them at that site.
- **`propagate-aspath`.** Carries the BGP AS path through OMP instead of dropping it, so the path stays visible to BGP on the far side.

Pick one primary method for the DC and write it down. Mixing tags on one edge and AS-path filtering on the other is how a design works in the lab and fails on the day one edge goes down.

## The order I'd follow

This is the sequence I'd recommend, built from the guides above:

1. **Map the current routing.** Every prefix the DC advertises to MPLS and every prefix it learns back. This list is the baseline for checking each step.
2. **Bring up the DC edges and pick the loop control.** Test failover of each edge in the lab with the loop control in place, before any branch moves.
3. **Prove transit with one pilot branch.** Migrated pilot to legacy branch and back, through the DC. Check the path, not only the ping.
4. **Move branches in waves.** Small first, then larger. After each wave, compare the DC routing table with the baseline from step 1.
5. **Retire MPLS last.** Only when no legacy site is left, remove the redistribution towards MPLS, then the circuits.

One habit that helps at every step: check where each important prefix is learned from (OMP, BGP or the LAN protocol) on both DC edges. If the two edges disagree about where the same prefix comes from, find out why before the next wave.

## The short version

The data center carries the migration, so it goes first and gets the most testing. Two edges redistributing in both directions will loop unless you stop it on purpose, and Cisco gives you tags, AS-based methods and SoO to do that. Choose one, test it with each edge failed, and check the routing table against your baseline after every wave.

---

*Sources: [Cisco SD-WAN Design Guide (CVD)](https://www.cisco.com/c/en/us/td/docs/solutions/CVD/SDWAN/cisco-sdwan-design-guide.html) · [Cisco TAC document 215992 on routing loops in SD-WAN data center designs](https://www.cisco.com/c/en/us/support/docs/routers/sd-wan/215992-understand-and-prevent-routing-loops-in.html) · [Cisco SD-WAN Migration Guide](https://www.cisco.com/c/dam/en/us/td/docs/solutions/CVD/SDWAN/cisco-sdwan-migration-guide.pdf)*
