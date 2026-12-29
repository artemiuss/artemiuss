![Artem Avetian · @artemiuss — a cyclist climbing past a lit cabin at sunset](./skyline.svg)

I build tools for Home Assistant, Windows and Linux. I like knowing how long a battery will last, what’s filling up a disk and who created that climb on Strava.

## ⚡ Will the battery last until morning?

I built [**Home Assistant Power Suite**](https://github.com/artemiuss/ha-power-suite) to work out what I can leave on during an outage.

In the demo, a 14.4 kWh battery at 76% charge lasts about **12 h 20 min** at 720 W. Double the load to 1,440 W and the estimate drops to **6 h 10 min**.

**[Try the battery calculator →](https://artemiuss.github.io/ha-power-suite/)** · Runs in your browser with sample data.

- [Battery Forecast](https://github.com/artemiuss/ha-battery-forecast) estimates runtime. [Plug Monitoring](https://github.com/artemiuss/ha-plug-monitoring) shows where the watts go.
- [Grid Load Manager](https://github.com/artemiuss/ha-grid-load-manager) can switch off appliances by priority. [Power-Aware Updates](https://github.com/artemiuss/ha-power-aware-updates) waits for stable power.
- [BatteryTray](https://github.com/artemiuss/ha-battery-tray) puts the battery level and outage alerts in the Windows system tray.

## 🛠️ Windows & WSL

I moved Docker data and Git worktrees to a dedicated SSD. Now I can let coding agents build and test for hours without stopping WSL to compact its virtual disk.

- [**WSL Physical Disk Automount**](https://github.com/artemiuss/wsl-physical-disk-automount) reconnects the SSD and restores the mounts after a restart.
- [**Sysadmin Toolkit**](https://github.com/artemiuss/sysadmin-toolkit) lets me preview cleanup, compact WSL disks and test Windows backup restores.
- [**Powercom UPS Beeper**](https://github.com/artemiuss/powercom-ups-beeper) reads battery stats and controls the alarm on my UPS from PowerShell.

## 🗄️ Databases & streaming

I maintain a [**PostgreSQL skill for coding agents**](https://github.com/artemiuss/postgresql-skill) covering schema design, migrations and production troubleshooting.

- [**Database benchmarks**](https://github.com/artemiuss/DBs_performance_benchmarking) — I extended YCSB to test PostgreSQL’s `jsonb` and MySQL’s binary JSON alongside MongoDB.
- [**Kafka throughput**](https://github.com/artemiuss/kafka_throughput_investigation) — I used a million Reddit comments to test how throughput changes with the number of producers, consumers and partitions.

## 🚴 After the ride

My Chrome extension [**Strava Segment Data**](https://github.com/artemiuss/Strava-Segment-Data) adds a **Segment info** button to Strava. Click it to see who created the segment and when.
