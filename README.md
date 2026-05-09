# Zabbix Template — Windows Server Base

A generic Zabbix 7.4 base template for monitoring Windows Server via Zabbix Agent 2.
Designed as a foundation to be extended by role-specific templates (Domain Controller, File Server, etc.).

## What it monitors

**CPU**
- Total CPU utilization % with triggers at configurable thresholds
- Number of CPU cores

**Memory**
- Total RAM
- Available RAM
- Memory usage % with triggers at configurable thresholds

**Disk Volumes (auto-discovered)**
- Usage % per NTFS volume with triggers at configurable thresholds
- Free space per volume
- Total size per volume
- Filters out non-NTFS volumes (CD-ROM, network drives)

**Windows Update**
- Number of pending updates
- Trigger when one or more updates are pending

**System**
- Uptime with restart detection trigger
- Hostname
- Operating system version

**Event Log**
- Critical events in System Event Log — HIGH trigger
- Error events in System Event Log — AVERAGE trigger
- Error events in Application Event Log

## Requirements

- Zabbix 7.4 or higher
- Zabbix Agent 2 installed on the Windows Server
- Windows Server 2016 / 2019 / 2022
- Zabbix Agent 2 Windows Update plugin enabled (for pending updates item)

## Installation

1. Import `windows_server_base_template.xml` via Data collection > Templates > Import
2. Create a host for each Windows server
3. Add a Zabbix Agent interface with the server IP and port 10050
4. Assign the template `Windows Server Base`
5. Run LLD rules manually: Hosts > [host] > Discovery rules > Execute now

## Macros

All thresholds are configurable via macros. Override at host level for server-specific values.

| Macro | Default | Description |
|-------|---------|-------------|
| {$CPU_WARN} | 85 | CPU warning threshold (%) |
| {$CPU_CRIT} | 95 | CPU critical threshold (%) |
| {$MEM_WARN} | 85 | Memory warning threshold (%) |
| {$MEM_CRIT} | 95 | Memory critical threshold (%) |
| {$DISK_WARN} | 80 | Disk usage warning threshold (%) |
| {$DISK_CRIT} | 90 | Disk usage critical threshold (%) |
| {$UPDATE_WARN} | 1 | Pending updates warning threshold |
| {$UPTIME_MIN} | 600 | Minimum uptime in seconds for restart detection |

## Template structure

This template is designed to be used as a base. Role-specific templates should link to this base and add their own items:

```
Windows Server Base (this template)
├── Windows Server — Domain Controller
├── Windows Server — File Server
├── Windows Server — Application Server
└── Windows Server — Web Server
```

## Important notes

- The Windows Update item requires the Zabbix Agent 2 Windows Update plugin. Make sure it is enabled in the agent configuration.
- Event Log items use `skip` mode — they only report new events since the last check, not historical ones.
- The disk discovery rule filters for NTFS volumes only. ReFS volumes will not be discovered.

## Tested on

- Windows Server 2019
- Zabbix Agent 2
- Zabbix 7.4

## License

MIT License — free to use, modify and distribute.
