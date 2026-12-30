---
title: "Config Backups for IOS-XE with Nornir and Git: Every Change Becomes a Diff"
date: 2027-02-28
draft: false
categories: ["explainer", "automation"]
tags:
  - nornir
  - netmiko
  - git
  - cisco-ios-xe
  - config-backup
  - python
  - network-automation
summary: "A Nornir script that pulls the running config from every IOS-XE device in parallel and commits only what changed to Git, so the backup history doubles as a change log."
description: "Back up IOS-XE configs with Nornir and Netmiko, commit only real changes to Git, and turn your backup folder into a searchable change history."
cover:
  image: "images/covers/nornir-git-config-backups-ios-xe.png"
  alt: "A diff of configs/edge-rtr-01.cfg with one added line, an ip route"
---

A config backup that overwrites yesterday's file answers one question: what does the device look like now. A backup that lives in Git answers the better one: what changed, when, and on which box. That second question is the one you're asking at 2 a.m. during a P1.

This post builds the smallest version of that: a Nornir script that pulls `show running-config` from every IOS-XE device in parallel, writes one file per device, and commits to Git only when something actually changed.

## Why Nornir for this

Netmiko on its own can do the SSH work. What Nornir adds is the part you'd otherwise write yourself: an inventory with groups and defaults, a threaded runner, and a result object that tells you which hosts failed. For a backup job across dozens or hundreds of devices, that's most of the code you don't want to maintain.

Versions used here: Nornir 3.6, nornir-netmiko 1.1, Netmiko 4.8.

```bash
python3 -m venv ~/venv/nornir-backup
source ~/venv/nornir-backup/bin/activate
pip install nornir nornir-netmiko
```

## The inventory

Nornir's `SimpleInventory` reads three things: a config file, hosts and groups.

`config.yaml`:

```yaml
inventory:
  plugin: SimpleInventory
  options:
    host_file: inventory/hosts.yaml
    group_file: inventory/groups.yaml
runner:
  plugin: threaded
  options:
    num_workers: 20
```

`inventory/hosts.yaml`:

```yaml
edge-rtr-01:
  hostname: 192.0.2.1
  groups: [ios_xe]
edge-rtr-02:
  hostname: 192.0.2.2
  groups: [ios_xe]
```

`inventory/groups.yaml`:

```yaml
ios_xe:
  platform: cisco_xe
```

`platform` is the Netmiko device type. Credentials stay out of the inventory; the script reads them from environment variables, so nothing secret ends up in the repository.

## The script

```python
#!/usr/bin/env python3
"""Pull the running config from every host and commit the changes to Git."""
import os
import subprocess
import sys
from pathlib import Path

from nornir import InitNornir
from nornir_netmiko.tasks import netmiko_send_command

BACKUP_DIR = Path("configs")


def backup(task):
    result = task.run(netmiko_send_command, command_string="show running-config")
    (BACKUP_DIR / f"{task.host.name}.cfg").write_text(result.result)


def main():
    BACKUP_DIR.mkdir(exist_ok=True)
    nr = InitNornir(config_file="config.yaml")
    nr.inventory.defaults.username = os.environ["NORNIR_USERNAME"]
    nr.inventory.defaults.password = os.environ["NORNIR_PASSWORD"]

    results = nr.run(task=backup)
    for host in results.failed_hosts:
        print(f"FAILED: {host}", file=sys.stderr)

    subprocess.run(["git", "add", str(BACKUP_DIR)], check=True)
    changed = subprocess.run(["git", "diff", "--cached", "--quiet"]).returncode != 0
    if changed:
        subprocess.run(["git", "commit", "-m", "Config backup"], check=True)

    sys.exit(1 if results.failed else 0)


if __name__ == "__main__":
    main()
```

What it does, in order:

1. **One task per host, in parallel.** `nr.run()` hands `backup` to 20 worker threads. Each one runs `show running-config` through Netmiko and writes `configs/<host>.cfg`.
2. **Failures don't stop the run.** An unreachable device lands in `results.failed_hosts`. The others still get backed up, and the failed names go to stderr.
3. **Commit only real changes.** `git diff --cached --quiet` exits 0 when nothing is staged. If no device changed since the last run, there is no commit, so the history stays clean: every commit is a real change.
4. **A non-zero exit if anything failed.** That's what lets cron or a CI job alert on a partial backup instead of reporting success.

Before the first run, turn the folder into a repository:

```bash
git init
NORNIR_USERNAME=backup NORNIR_PASSWORD='...' python3 backup.py
```

Then schedule it. Point cron at the venv's Python, not the system one:

```bash
0 2 * * * cd /opt/nornir-backup && . ./.env && /home/netops/venv/nornir-backup/bin/python backup.py
```

## Reading the history

This is where the Git part pays off:

```bash
git log --stat -- configs/edge-rtr-01.cfg     # when did this device change?
git log -p -1 -- configs/edge-rtr-01.cfg      # what changed last time?
git log -S "ip route 10.20.0.0" -- configs/   # when did this line appear or disappear?
```

`git log -S` is the one I'd reach for first after an incident. It finds the commit where a line appeared or disappeared across every device, without knowing in advance which box to look at.

## Things to decide before you rely on it

- **Noise in the config.** IOS-XE adds header lines such as `! Last configuration change at …`. They change whenever the config changes, which is fine, but check a few diffs before trusting that every commit is meaningful. If something changes on every run for no reason, strip that line before writing the file.
- **Secrets in the files.** A running config holds password hashes, SNMP communities and keys. Treat the backup repository like a secrets store: private, access-controlled, and never pushed to a public remote.
- **A backup user with the least access.** The account only needs to read the config. Give it that, not full admin rights.
- **Know when it stops working.** A backup job that has failed quietly for three weeks is worse than none, because everyone assumes it works. Alert on the non-zero exit.

## Where this goes next

Once every device's config is in Git, the same repository can feed drift checks (compare today's file with an approved baseline) and pre-change snapshots (run the script right before a change window, then diff after). The backup job becomes the base for the rest of the automation.

---

*Sources: [Nornir documentation](https://nornir.readthedocs.io/) · [nornir_netmiko plugin](https://github.com/ktbyers/nornir_netmiko) · [Netmiko](https://github.com/ktbyers/netmiko) · [Git documentation, git-log](https://git-scm.com/docs/git-log)*
