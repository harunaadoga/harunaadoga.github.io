---
title: "RHCSA EX200 on RHEL 10: what's new, what's removed, and what to study"
description: "Preparing for the RHCSA EX200 on RHEL 10? What's new since the RHEL 9.3 objectives, what's removed, and how to adjust your prep, with free hands-on labs."
date: 2026-12-21
topics: ["RHCSA", "Linux"]
---

If you started studying for the RHCSA on RHEL 9, there's a good chance you've seen that the exam now has a RHEL 10 version, and that the objectives changed with it.

The short answer: most of the exam is the same. Users and groups, LVM, NFS and autofs, firewalld, SSH keys, boot targets, tuning profiles, SELinux contexts and booleans are all still there. Two skills are new, one existing skill moved into its own section, and four were taken out. You can cover the difference in a weekend.

I went through the RHEL 9.3 objectives and the RHEL 10 ones line by line. This is the whole list.

| Objective | RHEL 9.3 exam | RHEL 10 exam |
|---|---|---|
| Flatpak repositories and packages | No | New |
| systemd timer units | No, at and cron only | New |
| RPM repositories and packages | Inside "install and update software" | Its own section |
| Containers with Podman | Yes | Removed |
| Set-GID directories for collaboration | Yes | Removed |
| Diagnose and address SELinux policy violations | Yes | Removed |
| MBR partitions | Yes | GPT only |

## What's new on RHEL 10

### Flatpak

You need to set up access to Flatpak repositories, and install and remove Flatpak packages. If you've never touched Flatpak, the basics are short:

```bash
dnf install -y flatpak
flatpak remote-add --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo
flatpak install -y flathub org.mozilla.firefox
flatpak list
```

Watch for one thing: system-wide and per-user are different. Add `--user` and the remote and the app go into that user's home directory, not the whole system. If a task says "only for user X", that's your clue. Run it as that user, not as root, or the app ends up in the wrong place. `flatpak list --user` and `flatpak list --system` show you where each app went.

### systemd timers

Scheduling used to mean `at` and `cron`. RHEL 10 adds systemd timer units. You write a service that does the job, and a timer that says when it runs:

```ini
# /etc/systemd/system/report.service
[Service]
Type=oneshot
ExecStart=/usr/local/bin/report.sh
```

```ini
# /etc/systemd/system/report.timer
[Timer]
OnCalendar=*-*-* 02:30:00
Persistent=true

[Install]
WantedBy=timers.target
```

```bash
systemctl daemon-reload
systemctl enable --now report.timer
systemctl list-timers
```

Enable the timer, not the service. And watch two traps: `Persistent=true` only works with `OnCalendar`, and a timer with only `OnUnitActiveSec` may never fire if the service has never run. If you're unsure what an `OnCalendar` value means, `systemd-analyze calendar '*-*-* 02:30:00'` shows the next time it will trigger. If the job didn't run, `journalctl -u report.service` tells you why.

### RPM repositories, now their own section

Configuring repositories and installing or removing packages was already on the RHEL 9 exam, inside "install and update software". On RHEL 10 it sits in a new "Manage software" section, next to Flatpak. The skill is the same. Be quick and accurate with a `.repo` file in `/etc/yum.repos.d/`, because other tasks depend on it working.

## What's gone on RHEL 10

**Containers.** Podman, container images and running containers as systemd services are no longer in the study points. Still worth learning for work, just not for this exam.

**Set-GID directories for collaboration.** No longer listed. You still need normal permissions and default file permissions.

**"Diagnose and address routine SELinux policy violations."** That line is gone, but don't drop SELinux. You still need to switch modes, list and restore file contexts, manage port labels and use booleans. That's most day-to-day SELinux work anyway.

**MBR partitions.** Partitioning is GPT only now. [Lab 04](https://github.com/harunaadoga/rhcsa-ex200-exam-labs/tree/main/exam_objectives/04-local-storage) walks through GPT partitions, LVM and swap from start to finish.

## What this means for your prep

If your exam is on RHEL 10, practise on RHEL 10, or on Rocky Linux or AlmaLinux 10, which are rebuilt from the same source. The Flatpak and timer tasks need a 10 system to practise properly.

If you were preparing for RHEL 9, keep everything you've learned. Add Flatpak and timers, get comfortable with GPT, and stop spending time on containers.

## Practise it

For everything in one place, start at my [RHCSA page](/rhcsa/). I keep a free set of [RHCSA labs on GitHub](https://github.com/harunaadoga/rhcsa-ex200-exam-labs), organised by the official objectives, with a video for every lab and a full mock exam with grading scripts. Everything above is covered:

- [Lab 11](https://github.com/harunaadoga/rhcsa-ex200-exam-labs/tree/main/exam_objectives/11-flatpak) for Flatpak, including installing for one user
- [Lab 06](https://github.com/harunaadoga/rhcsa-ex200-exam-labs/tree/main/exam_objectives/06-deploy-maintain) for systemd timers, with the traps above
- The [mock exam](https://github.com/harunaadoga/rhcsa-ex200-exam-labs/tree/main/mock-exam), whose last task has a RHEL 9 version and a RHEL 10 version
- The [full RHEL 9.3 objectives](https://github.com/harunaadoga/rhcsa-ex200-exam-labs/blob/main/docs/exam-objectives-v9.3.md), with every change marked. Red Hat no longer shows that list online

Don't want to build the VMs yourself? The [Vagrant lab](https://github.com/harunaadoga/rhcsa-ex200-exam-labs/tree/main/vagrant) builds the repo server and both nodes with one command.

I also walk through the changes in this video: [RHCSA EX200 on RHEL 10, what changed](https://www.youtube.com/watch?v=A8p1bZWebOI&t=44s).

Red Hat can change the objectives at any time, so read the current list on the [official EX200 page](https://www.redhat.com/en/services/training/ex200-red-hat-certified-system-administrator-rhcsa-exam) before you book.
