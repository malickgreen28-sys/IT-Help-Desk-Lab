# Ticket 002: Slow Computer Troubleshooting

## Issue Reported
A slow-computer troubleshooting investigation was performed on a MacBook to evaluate CPU utilization, memory usage, storage capacity, background processes, and overall system performance.

## Environment
- Device: MacBook
- Operating System: macOS
- Diagnostic Tool: Activity Monitor
- Additional Tool: Terminal
- Physical Memory: 8 GB

## Troubleshooting Steps

### 1. CPU Process Analysis

Tool Used: Activity Monitor

Observed Process:
- Microsoft Edge
- CPU Usage: 24.77% at the time of observation

Finding:
CPU usage fluctuates depending on application activity. This observation alone did not establish a CPU performance problem.

### 2. Memory Usage Analysis

Tool Used: Activity Monitor

Observed Results:
- Physical Memory: 8.00 GB
- Initial Memory Used: 6.60 GB
- Later Memory Used: 6.86 GB
- Cached Files: 1.10 GB
- Swap Used: 2.60 GB
- Initial Memory Pressure: Green
- Later Memory Pressure: Yellow

Finding:
Memory usage was relatively high, and memory pressure changed from green to yellow during testing. macOS was using swap space to support memory management.

### 3. Storage Analysis

Tool Used: System Settings

Observed Results:
- Total Storage: 245.11 GB
- Storage Used: 174.94 GB
- Available Storage: 70.18 GB

Finding:
Approximately 28.6% of storage remained available. No obvious storage capacity issue was identified.

### 4. Background Process Analysis

Tool Used: Activity Monitor

Five observed background processes:

1. recentsd - 0.00% CPU
2. AirPlayReceiverWidgetExtension - 0.00% CPU
3. ContentLinking - 0.00% CPU
4. familyintents - 0.00% CPU
5. commerce - 0.00% CPU

Finding:
All five observed processes showed 0.00% CPU during the observation. No unusual CPU consumption was identified among these processes.

### 5. System Load Analysis

Tool Used: Terminal

Command:
`uptime`

Results:
- System uptime: 3 days, 14 hours, 14 minutes
- Logged-in users: 2
- 1-minute load average: 4.33
- 5-minute load average: 4.95
- 15-minute load average: 4.30

Additional Command:
`sysctl -n hw.ncpu`

Result:
- Logical CPU count: 8

Finding:
The load averages were below the number of logical CPUs. These results did not independently indicate sustained system overload.

### 6. CPU Utilization Analysis

Tool Used: Activity Monitor

Observed Results:
- System CPU: 6.35%
- User CPU: 8.95%
- Idle CPU: 91.92%

Finding:
The Mac had a high percentage of idle CPU capacity during the observation. No evidence of sustained heavy CPU utilization was identified at that time.

### 7. Application Memory Investigation

Application Identified: PyCharm

Observed Results:
- PyCharm memory usage: 1.20 GB
- Memory pressure before closing PyCharm: Yellow
- Memory pressure after closing PyCharm: Returned toward Green

Troubleshooting Action:
Saved work and completely closed PyCharm to investigate whether the application was contributing to increased memory pressure.

Results:
Memory pressure changed from yellow toward green after PyCharm was closed.

Finding:
PyCharm's memory consumption was likely contributing to increased memory pressure.

## Overall Resolution

The investigation identified increased memory pressure as an area worth addressing. PyCharm was using approximately 1.20 GB of memory, and closing it coincided with memory pressure returning toward green.

CPU utilization and available storage did not show obvious performance limitations during testing.

The recommended action is to close unused resource-intensive applications when they are not needed and monitor memory pressure during normal use.

The Mac was operating normally by the end of the investigation. No persistent performance issue was confirmed.

## Skills Demonstrated

- macOS troubleshooting
- Activity Monitor
- CPU utilization analysis
- Memory management
- Storage analysis
- Process monitoring
- System load interpretation
- Terminal commands
- Application resource investigation
- Troubleshooting documentation

## Evidence

Screenshots are stored in the `02-Screenshots` folder.

Planned evidence files:
- Ticket-002-CPU-Usage.png
- Ticket-002-Memory-Usage.png
- Ticket-002-Storage-Analysis.png
- Ticket-002-System-Load.png
- Ticket-002-Memory-After-Troubleshooting.png