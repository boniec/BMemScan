# \# B Service Checker

# 

# Windows tool that checks the system services commonly used to investigate cheating in Minecraft (screenshares). It scans them one by one, shows what each one does, and lets you start, stop or reconfigure them from a single dark, animated window.

# 

# \## Installation

# 

# \### Download

# 

# Download `BServiceChecker.exe` from the \[Releases](https://github.com/boniec/BServiceChecker/releases) page and run it. Windows asks for Administrator rights on startup, because starting, stopping and reconfiguring services requires them.

# 

# \### Build from source

# 

# You don't need Visual Studio, `csc.exe` ships with Windows. Put `Program.cs` and `app.manifest` in one folder and run in CMD:

# 

# ```

# C:\\Windows\\Microsoft.NET\\Framework64\\v4.0.30319\\csc.exe /target:winexe /platform:x64 /win32manifest:app.manifest /r:System.ServiceProcess.dll /r:System.Windows.Forms.dll /r:System.Drawing.dll /out:BServiceChecker.exe Program.cs

# ```

# 

# The program is a single file, the interface is drawn in code and there are no extra dependencies.

# 

# \## Usage

# 

# When the program starts, it scans all services automatically. Every row is revealed as soon as it has been checked.

# 

# \- Click the \*\*switch\*\* on a row to start or stop a service

# \- Click the \*\*START\*\* chip on a row to cycle its start type

# \- Press \*\*F5\*\* or click \*\*Scan again\*\* to run the scan again

# \- \*\*PageUp / PageDown\*\* and the mouse wheel scroll the list

# 

# Stopping a service and setting its start type to Disabled both ask for confirmation first.

# 

# To look around without touching the system, run it in demo mode with fake data:

# 

# ```

# BServiceChecker.exe --demo

# ```

# 

# \## How It Works

# 

# \### Scan

# 

# For each service the program reads:

# 

# \- \*\*Start type\*\* from the registry (`HKLM\\SYSTEM\\CurrentControlSet\\Services\\<name>`), including the delayed start flag

# \- \*\*Current state\*\* from the Service Control Manager

# 

# A service whose registry key does not exist is shown as \*\*NOT INSTALLED\*\*. If the state can't be read, it is shown as \*\*NO ACCESS\*\*.

# 

# After the first scan the list refreshes in the background every 4 seconds, so you see changes while they happen.

# 

# \### Actions

# 

# | Action | What it does |

# |---|---|

# | Switch off | Stops the service together with its dependent services, then waits until it is stopped |

# | Switch on | Starts the service. If its start type is Disabled, it is set to Manual first |

# | START chip | Cycles the start type: Automatic → Manual → Disabled → Automatic |

# | Enable all | Starts every service that is currently stopped |

# | Copy report | Copies a plain text report of all services to the clipboard |

# 

# \### Status

# 

# | Status | Meaning |

# |---|---|

# | RUNNING | The service is running (also while starting or continuing) |

# | STOPPED | The service is stopped |

# | PAUSED | The service is paused |

# | NOT INSTALLED | The service does not exist on this system |

# | NO ACCESS | The state could not be read, usually missing Administrator rights |

# 

# \## Checked Services

# 

# Services marked \*\*KEY\*\* are the most important ones for activity traces and get a badge in the list.

# 

# | Service | Name | What it keeps |

# |---|---|---|

# | `SysMain` \*\*KEY\*\* | SysMain (Superfetch / Prefetch) | Prefetch files: what was launched and when |

# | `PcaSvc` \*\*KEY\*\* | Program Compatibility Assistant | Traces of launched `.exe` and `.jar` programs |

# | `DPS` \*\*KEY\*\* | Diagnostic Policy Service | System diagnostics, supports collecting activity traces |

# | `DiagTrack` \*\*KEY\*\* | Connected User Experiences and Telemetry | Telemetry and diagnostics |

# | `EventLog` \*\*KEY\*\* | Windows Event Log | Logons, startups and service changes (IDs 7036, 7040, 1102) |

# | `bam` \*\*KEY\*\* | Background Activity Moderator | Last execution time of programs |

# | `WdiServiceHost` | Diagnostic Service Host | Host for diagnostic services running in service context |

# | `WdiSystemHost` | Diagnostic System Host | Host for diagnostic services running as SYSTEM |

# | `WSearch` | Windows Search | File index, including hidden and recently deleted files |

# | `VSS` | Volume Shadow Copy | Background copies, restore points, previous file versions |

# | `WinDefend` | Microsoft Defender Antivirus | Antivirus detections and protection history |

# | `SgrmBroker` | System Guard Runtime Monitor | Runtime system integrity monitoring |

# | `DusmSvc` | Data Usage | Network usage statistics per application |

# 

# \## Overview Panel

# 

# The top panel summarizes the scan:

# 

# \- A ring with the percentage of services that are active (not counting ones that aren't installed)

# \- A verdict: \*\*All services are running\*\*, or the number of stopped services

# \- Counters for running, stopped and missing services

# \- The time of the last read

# 

# The verdict turns red when a \*\*KEY\*\* service is stopped, and amber when only other services are stopped or can't be read.

# 

# A stopped service alone is not proof of anything. Services can be stopped by the user, by updates, or by other software. Check \*\*when\*\* it was stopped in the Event Log (System log, event IDs `7036` and `7040`).

# 

# \## Report

# 

# \*\*Copy report\*\* puts a text summary in the clipboard, ready to paste into a ticket or a chat:

# 

# ```

# B Service Checker - report 2026-12-15 23:30:00

# Computer: PC-NAME

# 

# \[ON ] SysMain          Running        Start: Automatic  (SysMain (Superfetch / Prefetch))

# \[OFF] DPS              Stopped        Start: Disabled   (Diagnostic Policy Service)

# \[N/A] SgrmBroker       Not installed  Start: -          (System Guard Runtime Monitor)

# ```

# 

# \## Command Line

# 

# | Argument | Description |

# |---|---|

# | `--demo` | Uses fake service data, nothing in the system is read or changed |

# | `--shot <file.png>` | Renders the window to a PNG file in demo mode and exits |

# | `--scroll <pixels>` | Scroll position used together with `--shot` |

# 

# \## Requirements

# 

# \- Windows 10 / 11

# \- .NET Framework 4.x (included in Windows 10 and 11)

# \- Administrator rights to start, stop and reconfigure services

# 

# \## Privacy

# 

# The program works fully offline. Nothing is sent anywhere, and the only things it reads are service states and start types.

# 

# \## Limitations

# 

# The program shows the state of services, it does not detect cheats by itself. A stopped or disabled service is a hint, not proof, and a running one doesn't prove that nothing was removed. Always verify manually before taking action.

# 

# Stopping or disabling system services changes how Windows behaves. Use it carefully, especially on a computer you don't own.

# 

# Since the executable is not code signed, Windows SmartScreen or your antivirus may show a warning on the first run.

# 

# \## Contacts

# 

# Made by \*\*Boniec\*\*

# 

# Discord: bboniec

