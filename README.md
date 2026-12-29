# Artem Avetian

I build tools for Windows, Linux and Home Assistant. My home automation projects help estimate how long a battery will last during an outage. On my workstation, I keep Docker data and Git worktrees on a separate SSD so I can run coding agents for longer without stopping WSL to compact its disk.

## Home power

[**Home Assistant Power Suite**](https://artemiuss.github.io/ha-power-suite/) brings together five tools for monitoring and managing electricity at home.

- [Forecast battery runtime](https://github.com/artemiuss/ha-battery-forecast) and [see which plugs draw the most power](https://github.com/artemiuss/ha-plug-monitoring).
- [Switch loads during outages](https://github.com/artemiuss/ha-grid-load-manager) and [schedule updates around power availability](https://github.com/artemiuss/ha-power-aware-updates).
- [Check grid and battery status from the Windows tray](https://github.com/artemiuss/ha-battery-tray).

## Windows and WSL

| Project | What it does |
| --- | --- |
| [WSL Physical Disk Automount](https://github.com/artemiuss/wsl-physical-disk-automount) | Keeps Docker data and Git worktrees on a dedicated ext4 disk and restores mounts when WSL restarts. |
| [Sysadmin Toolkit](https://github.com/artemiuss/sysadmin-toolkit) | Previews cleanup, compacts WSL disks and verifies Windows file backups. |
| [Powercom UPS Beeper](https://github.com/artemiuss/powercom-ups-beeper) | Reads and controls the alarm on a supported UPS over USB HID from PowerShell. |

## Databases and streaming

I maintain a [PostgreSQL agent skill](https://github.com/artemiuss/postgresql-skill) for database design and operations. My experiments include [comparing PostgreSQL, MySQL and MongoDB](https://github.com/artemiuss/DBs_performance_benchmarking) and [measuring Kafka throughput](https://github.com/artemiuss/kafka_throughput_investigation) as the number of producers, consumers and partitions changes.

## Cycling

Curious who created a segment on Strava? [Strava Segment Data](https://github.com/artemiuss/Strava-Segment-Data) adds the creator and creation date to the segment page in Chrome.
