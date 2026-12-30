---
title: "Palo Alto Policy Cleanup: Finding and Removing Unused Security Rules Without Breaking Anything"
date: 2027-03-28
draft: false
categories: ["explainer", "security"]
tags:
  - palo-alto
  - pan-os
  - firewall
  - policy-optimizer
  - rule-cleanup
  - hit-count
  - panorama
summary: "Hit counts tell you which Palo Alto security rules haven't matched traffic, but they reset more often than people think and aren't synced between HA peers. A safe cleanup checks both peers, disables before it deletes, and waits."
description: "Clean up unused PAN-OS security rules safely: Policy Optimizer, hit-count CLI, the reset and HA traps, and a disable-first process that avoids outages."
cover:
  image: "images/covers/palo-alto-unused-security-rule-cleanup.png"
  alt: "Three steps for an unused rule: disable, wait one full business cycle, delete"
---

Every firewall rulebase grows. Rules get added for a project, a migration or a one-off request, and almost nobody removes them when the reason goes away. After a few years you have hundreds of rules, nobody is sure which ones still matter, and every new change takes longer to review because of it.

PAN-OS gives you the data to clean this up: per-rule hit counts and the Policy Optimizer. This post covers how to read that data, the traps that make a rule look unused when it isn't, and a process that removes rules without causing an outage.

## Where the data comes from

PAN-OS keeps a hit count for each rule, with the first and last time it matched. There are two ways to read it.

**In the GUI**, Policy Optimizer has a Rule Usage view. Filter on **Unused** and pick a timeframe, for example 90 days. The same view has an option to **exclude rules reset during the last N days**. Use it, so a rule whose counter was cleared last week doesn't show up as "unused for 90 days".

**From the CLI**, the management-plane view (since PAN-OS 8.1):

```text
show rule-hit-count vsys vsys-name vsys1 rule-base security rules all
```

and the data-plane counter:

```text
show running rule-use hit-count vsys vsys1 rule-base security rules all
```

The CLI is the quicker way to export the full list for a spreadsheet or a script.

## The traps

A zero hit count only means the counter is zero. Before you trust it, know what resets it or hides traffic from it.

- **Renaming a rule resets its counter.** So does clearing it by hand (`clear rule-hit-count …`). Reboots and upgrades do not; the count survives them.
- **HA peers don't share hit counts.** In an active/passive pair, the passive peer's counters only show traffic from the times it was active. A rule can show zero on today's active firewall and still carry traffic every time the cluster fails over. Check both peers, or use Panorama, which collects the usage from every managed firewall.
- **The timeframe has to cover your real cycles.** Year-end processing, an annual audit export, a disaster-recovery test twice a year: some traffic only happens a few times a year. A 30-day window will call those rules unused.
- **Shadowed rules look unused too.** If a broader rule above matches the traffic first, the lower rule never counts a hit. It may still be wrong to delete it without asking why the broader rule exists.

## A cleanup process that doesn't cause an outage

Palo Alto's own best practice is to disable first and delete later. Here is how I'd run it:

1. **Export the candidates.** Unused rules over your chosen window, with the reset-exclusion option on. Remove any rule created recently; it may simply not be in use yet.
2. **Check every peer.** Compare with the other HA peer, or pull the list from Panorama. A rule unused on one peer but used on the other stays.
3. **Ask the owner, briefly.** If the rule has a description or a ticket reference, ask that team. If nobody claims it, that is useful information too.
4. **Disable, don't delete.** Disabled rules stay in the config with their history and can be re-enabled in seconds. Tag them, for example `cleanup-disabled-<date>`, so the batch is easy to find.
5. **Wait at least one full business cycle.** Watch traffic logs for denies that match what the disabled rules used to allow. A deny that appears here is the cheapest way to learn a rule mattered.
6. **Delete in a separate change.** After the waiting period, delete the tagged rules. That change is now low-risk, because the rules have already been off.

Small batches help. Twenty rules disabled at once is easy to roll back and easy to explain. Two hundred at once is hard to troubleshoot if anything breaks.

## Keeping it clean afterwards

A one-time cleanup wears off. A few habits stop the rulebase from growing back:

- Require a description and an owner or ticket reference on every new rule.
- Put an end date in the description for temporary rules, and review those first.
- Rerun the unused-rule report on a regular schedule, quarterly for example, so each cleanup is small.

Aim to know why every rule is there. That is what makes the next change review fast and the next audit easy.

---

*Sources: [Palo Alto Networks, PAN-OS 11.1 Admin Guide: Monitor Policy Rule Usage](https://docs.paloaltonetworks.com/pan-os/11-1/pan-os-admin/policy/monitor-policy-rule-usage) · [PAN-OS 11.1 Web Interface Help: Rule Usage Query](https://docs.paloaltonetworks.com/pan-os/11-1/pan-os-web-interface-help/policies/rule-usage-query) · [Palo Alto Networks Best Practices: Remove Unused Rules](https://docs.paloaltonetworks.com/best-practices/10-1/best-practices-for-migrating-to-application-based-policy/best-practices-for-migrating-to-application-based-policy/migrate-to-application-based-policy-using-policy-optimizer/rules-to-begin-converting-after-30-days/remove-unused-rules) · [Palo Alto Networks Knowledge Base: How to check policy rule hit count from Management and Data plane](https://knowledgebase.paloaltonetworks.com/KCSArticleDetail?id=kA14u000000kEZrCAM)*
