---
title: "Pushing Config to Hundreds of Devices Without Taking the Network Down"
date: 2027-04-25
draft: false
categories: ["explainer", "automation"]
tags:
  - ansible
  - network-automation
  - cisco-ios-xe
  - change-management
  - rollback
  - configure-replace
summary: "Automation makes a mistake reach every device in minutes. Ansible's serial waves and failure limits contain the damage, and IOS XE's confirmed configure replace gives each router its own way back. Here is how the two fit together."
description: "Roll out network config safely at scale: Ansible serial batches, max_fail_percentage, a verify step, and IOS XE configure replace with auto-revert as the safety net."
cover:
  image: "images/covers/pushing-config-to-hundreds-of-devices-safely.png"
  alt: "Rollout in waves: one device, then five, then 25% at a time"
---

The good news about network automation is that one playbook can change four hundred routers in the time it used to take to change four. The bad news is the same sentence. A wrong line, pushed to everything at once, is an outage on every site at once.

So build the rollout so that a mistake shows up on one device, stops the run, and can be undone. Ansible and IOS XE both have what you need. This post puts them together.

## Waves, not one big push

By default Ansible runs each task on every host in the play before moving to the next task. For network changes, that's the wrong shape. The `serial` keyword makes Ansible run the whole play on one batch of hosts before it starts the next.

`serial` takes a number, a percentage, or a list. A list is the useful one, because the batches can grow as confidence grows:

```yaml
serial:
  - 1
  - 5
  - "25%"
```

One canary device first. Then five. Then a quarter of the remaining fleet at a time. If the canary breaks, nothing else has been touched.

## Stop when something fails

`serial` alone doesn't stop the rollout. A failed host drops out, and the next batch still runs. Two settings change that:

- **`max_fail_percentage`** aborts the play when the share of failed hosts in the current batch is *over* the value. Over, not equal to: with batches of 4 and a limit of 49, two failures (50 %) stop the run, one failure (25 %) doesn't. Set it to `0` and any single failure stops everything.
- **`any_errors_fatal: true`** has a similar effect: when a host fails, Ansible finishes the current task on the current batch, then stops.

For network changes I'd recommend `max_fail_percentage: 0` with a canary batch of 1. The first failure is the signal. You want a person looking at it before batch two starts.

## Verify before you save

A task that "succeeded" only means the device accepted the commands. The real test is whether the device is doing what you intended. So the playbook checks after the change and saves the config only if the check passed:

```yaml
- name: Add an NTP server to every IOS XE router, in waves
  hosts: ios_xe
  gather_facts: false
  serial:
    - 1
    - 5
    - "25%"
  max_fail_percentage: 0

  tasks:
    - name: Apply the change
      cisco.ios.ios_config:
        lines:
          - ntp server 192.0.2.123
        save_when: never

    - name: Check the router now knows the new server
      cisco.ios.ios_command:
        commands:
          - show running-config | include ntp server
        wait_for:
          - result[0] contains 192.0.2.123
        retries: 3
        interval: 10

    - name: Save only after the check passed
      cisco.ios.ios_config:
        save_when: always
```

The order matters. The change goes into the running config only. `ios_command` with `wait_for` retries the check, and fails the host if the condition never holds. Only then does the last task write memory. A router that fails the check is left with an unsaved change, the play stops at that batch, and a reload would bring it back to its last saved config.

Replace the NTP line and the check with your own change. The check should test the effect you care about, not just repeat the command you sent.

## The device's own way back: confirmed configure replace

Some changes can cut you off: an ACL on the management interface, a routing change on the path Ansible uses to reach the device. When that happens, a playbook can't roll back, because it can't reach the router anymore. The router has to undo it alone.

IOS XE can do this with a confirmed configure replace. It needs a configuration archive first:

```text
archive
 path flash:myconfig
 maximum 14
 time-period 10
```

Then, before a risky change, save the current config to the archive (`archive config`) and work from a known-good file. `configure replace` with `time` applies a file and starts a timer:

```text
configure replace flash:new-config time 5
```

If you don't enter `configure confirm` within 5 minutes, the router rolls back to the config it had before. If you lost access, you wait five minutes and it comes back on its own.

Two details to know:

- **`configure replace` replaces, it doesn't merge.** Commands that aren't in the file are removed from the running config. That's what makes it a real rollback, and also why the file has to be complete. `copy <file> running-config` is the merge.
- **You can adjust the timer** with `configure revert timer <minutes>`, roll back early with `configure revert now`, or use `configure revert timer idle <minutes>` to revert only after a period with no activity.

## Putting it together

For a change across hundreds of devices, this is the order I'd follow:

1. **Test in the lab first**, on the same platform and software version as production.
2. **Take a backup** of every device's running config before the run.
3. **Canary of one**, with `max_fail_percentage: 0`, and check that device by hand before the next batch.
4. **Grow the batches**: 1, 5, then a percentage.
5. **Verify on the device, then save.** Never save a change you haven't checked.
6. **For anything that can cut access, use confirmed configure replace**, so the device can roll itself back.

None of this slows a good change down much. It changes what a bad change costs: one router for five minutes instead of the whole network until someone drives to a site.

---

*Sources: [Ansible documentation, "Controlling playbook execution: strategies and more"](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_strategies.html) · [Ansible documentation, "Error handling in playbooks"](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_error_handling.html) · [cisco.ios collection: ios_config and ios_command modules](https://docs.ansible.com/ansible/latest/collections/cisco/ios/index.html) · [Cisco IOS XE 17.x System Management Configuration Guide: Configuration Replace and Configuration Rollback with confirmed change](https://www.cisco.com/c/en/us/td/docs/routers/ios/config/17-x/syst-mgmt/b-system-management/m_cm-config-rollback-confirmed-change.html)*
