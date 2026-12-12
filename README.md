# NeXdocMan 🐳

[![Release](https://img.shields.io/github/v/release/Arelius-D/NeXdocMan?label=release&color=blue)](https://github.com/Arelius-D/NeXdocMan/releases) [![License](https://img.shields.io/github/license/Arelius-D/NeXdocMan)](https://github.com/Arelius-D/NeXdocMan/blob/main/LICENSE) [![Platform](https://img.shields.io/badge/Platform-Debian-%23A81D33.svg?logo=debian&logoColor=white)](#) [![Shell](https://img.shields.io/badge/Shell-Bash-%234EAA25.svg?logo=gnubash&logoColor=white)](#) [![Docker](https://img.shields.io/badge/Manages-Docker_%2B_Compose-%230db7ed.svg?logo=docker&logoColor=white)](#)

> **Version:** v3.3.1

Keeps a Docker host on Debian up to date and clean, on a schedule, with nothing running in between. It updates your containers, clears out what they leave behind, and installs and upgrades Docker itself. One script, run from cron, every step logged.

## What it does

**Updates your containers.** On a schedule, NeXdocMan checks your images against their registries, pulls the ones that changed, and recreates the Compose services that run them, keeping their settings and volumes.

- An update with no build for your machine (an amd64-only image on a Raspberry Pi) is skipped, so a publisher dropping your platform can't take your container down.
- Containers and images you list are left alone, by name or pattern.
- Update one container on its own, or only see what's out of date without pulling anything.
- A failed pull is retried before it counts as failed.

Unlike Watchtower (abandoned: no release since November 2023, and its repository is archived), nothing stays running: cron starts it, it does the job, it exits.

**Cleans up.** On a schedule it runs `docker system prune -a --volumes` and logs how much space came back.

**Installs and maintains Docker.** One command installs Docker and Compose on a Debian-based system, removing conflicting packages first and adding you to the `docker` group. Another upgrades them, another removes Docker completely.

**Updates itself** from its latest GitHub release.

Everything it does is logged in `/var/log/NeXdocMan/`, and old log lines are cleared out with the cleanup.

## Install

```bash
curl -L https://github.com/Arelius-D/NeXdocMan/releases/download/v3.3.1/NeXdocMan.tar.gz -o NeXdocMan.tar.gz && \
tar -xzvf NeXdocMan.tar.gz && cd NeXdocMan && \
sudo chmod +x nexdocman.sh && sudo ./nexdocman.sh -d && \
cd .. && rm -rf NeXdocMan NeXdocMan.tar.gz
```

Or with `wget`:

```bash
wget https://github.com/Arelius-D/NeXdocMan/releases/download/v3.3.1/NeXdocMan.tar.gz && \
tar -xzvf NeXdocMan.tar.gz && cd NeXdocMan && \
sudo chmod +x nexdocman.sh && sudo ./nexdocman.sh -d && \
cd .. && rm -rf NeXdocMan NeXdocMan.tar.gz
```

From then on it's `nexdocman`, anywhere. The download is removed, and the settings are in `/usr/local/lib/nexdocman/nexdocman.cfg`. Nothing is scheduled yet: switch on what you want there (see [Settings](#settings)), then run `nexdocman -C`.

## Use

Run `nexdocman` for the menu, or give it a command:

| Command | What it does |
| :--- | :--- |
| `nexdocman -k [name]` | Shows which images have updates. Changes nothing |
| `nexdocman -u [name]` | Pulls updates and recreates the containers that use them |
| `nexdocman -c` | Cleans up now |
| `nexdocman -s` | Shows your containers, and leftover images, volumes and networks |
| `sudo nexdocman -i` | Installs Docker and Compose |
| `nexdocman -m` | Upgrades Docker and Compose |
| `nexdocman -C` | Applies the schedules from the settings |
| `nexdocman -U` | Updates NeXdocMan |
| `nexdocman -r` | Removes NeXdocMan. Docker stays |
| `sudo nexdocman -p` | Removes Docker entirely, with every container, image and volume |

`[name]` narrows it to the containers, Compose services and images whose name contains it. `-y` answers every question with yes, as the scheduled runs do. `-V` shows everything as it happens, `-h` lists every option.

## Settings

In `/usr/local/lib/nexdocman/nexdocman.cfg`. After changing a schedule, run `nexdocman -C`.

| Setting | Default | What it does |
| :--- | :--- | :--- |
| `ENABLE_AUTO_IMAGE_UPDATE` | `false` | Updates containers on a schedule |
| `IMAGE_UPDATE_CRON` | `"0 4 * * 0"` | When: Sundays at 04:00 |
| `EXCLUDE_CONTAINERS` | off | What never gets updated, comma-separated: `"pihole,mysql:8.0,db_*"` |
| `ENABLE_PLATFORM_CHECK` | `true` | Skips updates with no build for this machine. Set `false` if you run foreign images under emulation on purpose |
| `ENABLE_AUTO_CLEANUP` | `true` | Cleans up on a schedule |
| `CLEANUP_CRON` | `"0 3 */2 * *"` | When: every other day at 03:00 |
| `LOG_LEVEL` | `INFO` | `DEBUG`, `INFO`, `WARNING` or `ERROR` |
| `LOGPRUNE_ENABLED`, `LOGPRUNE_MAX_AGE_DAYS` | `true`, `7` | Clears log lines older than this many days |

## Good to know

- Only Compose services are recreated. A container started with plain `docker run` is named in the log, for you to recreate.
- An image no registry answers for (built locally, or private) is skipped.
- After installing Docker, run `newgrp docker` or log in again before using `docker` without `sudo`.
- What the last cleanup freed: `grep "PRUNE SUMMARY" /var/log/NeXdocMan/nexdocman.log`

---

#### ⭐ Like This Utility?

🌟 [Star it on GitHub!](https://github.com/Arelius-D/NeXdocMan)  
🔔 **Stay updated** — [Watch for notifications](https://github.com/Arelius-D/NeXdocMan)  
💬 **Share ideas**: [GitHub Discussions](https://github.com/Arelius-D/NeXdocMan/discussions)  
🐞 **Found a bug?** [Report it here](https://github.com/Arelius-D/NeXdocMan/issues)  
💖 **Any form of contributions or donations is immensely appreciated.** [Sponsor here](https://github.com/sponsors/Arelius-D)
