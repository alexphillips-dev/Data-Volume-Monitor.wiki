# Data Volume Monitor

Data Volume Monitor is an Unraid plugin for interface traffic accounting with
vnStat. It displays network usage and can run configured notifications, Docker
operations, VM network-link changes, and custom functions when limits change
state. It is maintained by [alexphillips-dev](https://github.com/alexphillips-dev).

The first stable release is [2026.11.04.11](https://github.com/alexphillips-dev/Data-Volume-Monitor/releases/tag/2026.11.04.11), with the full cumulative change list from the original plugin in its release notes.
Stable (`main`) and Development (`dev`) share the same `dvm` identity. Use Stable
for the published release or Development to test subsequent changes. Read the
installed version/channel before following these guides. Live host acceptance
remains separate from automated validation.

## Start here

- [Installation and release channels](https://github.com/alexphillips-dev/Data-Volume-Monitor/wiki/Installation-and-Release-Channels)
- [First-time setup](https://github.com/alexphillips-dev/Data-Volume-Monitor/wiki/First-Time-Setup)
- [Thresholds and notifications](https://github.com/alexphillips-dev/Data-Volume-Monitor/wiki/Thresholds-and-Notifications)
- [Docker, VM, and custom actions](https://github.com/alexphillips-dev/Data-Volume-Monitor/wiki/Docker-VM-and-Custom-Actions)
- [Reports, dashboard, and footer](https://github.com/alexphillips-dev/Data-Volume-Monitor/wiki/Reports-Dashboard-and-Footer)

## Operate and recover

- [Configuration editor and scripts](https://github.com/alexphillips-dev/Data-Volume-Monitor/wiki/Configuration-Editor-and-Scripts)
- [Storage, backup, and recovery](https://github.com/alexphillips-dev/Data-Volume-Monitor/wiki/Storage-Backup-and-Recovery)
- [Migration from the original plugin](https://github.com/alexphillips-dev/Data-Volume-Monitor/wiki/Migration-from-Original-Plugin)
- [Reset, purge, and uninstall](https://github.com/alexphillips-dev/Data-Volume-Monitor/wiki/Reset-Purge-and-Uninstall)
- [Troubleshooting and support](https://github.com/alexphillips-dev/Data-Volume-Monitor/wiki/Troubleshooting-and-Support)

## Maintain and qualify

- [vnStat 2.14 backend](https://github.com/alexphillips-dev/Data-Volume-Monitor/wiki/Backend-vnStat-214)
- [Development, testing, and releases](https://github.com/alexphillips-dev/Data-Volume-Monitor/wiki/Development-Testing-and-Releases)
- [Host acceptance](https://github.com/alexphillips-dev/Data-Volume-Monitor/wiki/Host-Acceptance)

Traffic belongs to interfaces. Matching a container or VM supplies a label; it
does not create independent application-level accounting. Virtual interfaces
can change when workloads restart, so prefer physical interfaces for important
automation.

[Source repository](https://github.com/alexphillips-dev/Data-Volume-Monitor) ·
[Development source](https://github.com/alexphillips-dev/Data-Volume-Monitor/tree/dev) ·
[Report an issue](https://github.com/alexphillips-dev/Data-Volume-Monitor/issues) ·
[Upstream vnStat](https://humdi.net/vnstat/)
