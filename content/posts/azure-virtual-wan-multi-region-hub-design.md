---
title: "Azure Virtual WAN Across Regions: The Hub Decisions You Can't Undo"
date: 2027-04-11
draft: false
categories: ["explainer", "cloud-networking"]
tags:
  - azure
  - virtual-wan
  - hub-and-spoke
  - routing-intent
  - azure-firewall
  - cloud-networking
summary: "Azure Virtual WAN makes a multi-region hub-and-spoke look simple, but a few early choices are one-way: the SKU upgrade, the hub address space, and changes to the default route table under routing intent. Here is what to settle before the first hub goes live."
description: "Planning Azure Virtual WAN across regions: Basic vs Standard, hub address sizing, hub capacity, and routing intent's limits. The choices you can't take back."
cover:
  image: "images/covers/azure-virtual-wan-multi-region-hub-design.png"
  alt: "Azure Virtual WAN choices: Basic to Standard is one-way, hub address space is fixed at creation, routing intent rewrites routes"
---

Azure Virtual WAN takes most of the routing work out of a hub-and-spoke design. You deploy a hub per region, connect VNets, VPN sites and ExpressRoute circuits, and Microsoft runs the hub routers. In Standard, the hubs connect to each other in a full mesh without you building any peering.

That convenience comes with a few decisions you make once. Change your mind later and you are rebuilding a hub, not editing a setting. This post covers those decisions, from Microsoft's documentation, in the order you meet them.

## Basic or Standard

**Basic** supports site-to-site VPN only. **Standard** adds what a multi-region design actually needs: ExpressRoute, point-to-site VPN, transit between hubs and between VNets through the hub, Azure Firewall and network virtual appliances in the hub.

You can upgrade Basic to Standard. You can't go back. For anything spanning more than one region, start on Standard.

## The hub address space

Each hub needs its own address range, and Microsoft's rules are strict:

- It can't be changed after the hub is created.
- The minimum is a /24. Microsoft recommends a /23, and a /22 if you plan to put Azure Firewall in the hub.
- It must not overlap with any VNet or on-premises range.

So size the hub for what it might hold in three years, not for what it holds on day one. A /22 per hub from a block reserved for vWAN costs almost nothing in address space and keeps Azure Firewall open as an option. Reserve the next ranges for future regions at the same time, so new hubs don't land wherever there happens to be space.

## Hub capacity

The hub router handles up to 50 Gbps. By default a hub supports 2,000 VMs across all connected VNets. Beyond that, you add routing infrastructure units: each adds 1 Gbps and capacity for 1,000 more VMs.

The VM count is the one people miss. It is counted across every spoke attached to the hub, so a region with many VNets can reach it before throughput is anywhere near the limit. Check it per hub when you plan which spokes attach where.

## Routing intent: decide early

Routing intent is how you tell a hub to send traffic through a security appliance (Azure Firewall, an NVA or a SaaS security solution) in that hub. There are two policies:

- **Internet traffic policy**: traffic to the internet goes through the appliance.
- **Private traffic policy**: traffic between VNets, branches and other hubs goes through the appliance. By default it covers the RFC 1918 ranges.

What makes it an early decision:

- **It is the only supported way to inspect traffic between hubs.** If traffic from a spoke in one region to a spoke in another must pass a firewall, you need routing intent, and it has to be configured on every hub involved.
- **It doesn't work with custom route tables.** It can only be configured on a hub with no custom route tables, and no static routes in the defaultRouteTable pointing to a VNet connection. If your design relies on custom route tables to steer traffic, routing intent replaces that model rather than sitting alongside it.
- **Changes it makes to the defaultRouteTable can't be reversed.** Static routes for 0.0.0.0/0 or the RFC 1918 supernets are removed, and in the portal the remaining static routes are merged into one route called `private_traffic`. Export the route table before you enable it.
- **Non-RFC 1918 private ranges need adding.** If branches or VNets use anything outside RFC 1918, add those prefixes to the private traffic policy, and add the same prefixes on every hub that has one. You may also need to turn off SNAT for those ranges on the firewall.

My recommendation: if inspection between regions is a requirement now or likely later, design with routing intent from the first hub. Adding it to a live multi-region vWAN that was built on custom route tables is a migration, not a setting.

## A checklist before the first hub

1. Standard SKU.
2. A reserved address block for vWAN, with a /22 per hub and room for future regions.
3. VNet-to-hub mapping per region, with the VM count per hub checked against 2,000.
4. A decision on routing intent, internet and private, before any custom route tables are built.
5. The full list of private prefixes, including anything outside RFC 1918.

Everything on that list is cheap to decide on paper and expensive to change once production traffic runs through the hubs.

---

*Sources: [Microsoft Learn, "What is Azure Virtual WAN?"](https://learn.microsoft.com/en-us/azure/virtual-wan/virtual-wan-about) · [Microsoft Learn, "Virtual hub settings"](https://learn.microsoft.com/en-us/azure/virtual-wan/hub-settings) · [Microsoft Learn, "How to configure Virtual WAN Hub routing intent and routing policies"](https://learn.microsoft.com/en-us/azure/virtual-wan/how-to-routing-policies)*
