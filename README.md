# B Memory Scanner

Windows memory scanner for Minecraft Java Edition. Detects known cheat clients, suspicious modules, injected DLLs and manually mapped PE images directly from the running game's process memory.

Results are displayed in a modern dark-themed GUI with severity levels, evidence, risk scoring and exportable reports.

## Features

- **Live process scanning** - scans the memory of running Minecraft Java processes (`javaw.exe` / `java.exe`).
- **Cheat client detection** - identifies known cheat clients using built-in and custom signatures.
- **Memory string analysis** - searches process memory for cheat-related strings in UTF-8 and UTF-16.
- **DLL analysis** - checks loaded modules for suspicious names, locations and digital signatures.
- **Manual mapping detection** - identifies potential manually mapped PE images that are not listed as normal process modules.
- **JVM argument analysis** - detects suspicious Java agents, modified boot classpaths and external mod loading.
- **Custom signatures** - supports additional detection patterns through `signatures.txt`.
- **Risk assessment** - calculates a risk score from 0 to 100 based on detected indicators.
- **Report export** - copy scan results to clipboard or save them as a TXT report.

## Installation

Download the latest release from the GitHub Releases section.

1. Download `BMemoryScanner.exe`.
2. Run the application.
3. Accept the Windows UAC administrator prompt.
4. Start Minecraft Java Edition before scanning.
5. Press **Scan**.

The application requires Administrator privileges to access protected process memory and inspect loaded modules.

## Usage

### Main interface

The scanner automatically searches for running Minecraft Java processes.

Once a process is found, it performs several analysis stages:

1. JVM command-line inspection.
2. Loaded DLL and module analysis.
3. Process memory region enumeration.
4. Manual mapping detection.
5. Cheat signature matching.
6. Final risk assessment.

Results appear in the main window as they are detected.

### Controls

| Button | Description |
|---|---|
| Scan again | Starts a new scan |
| Stop | Stops the current scan |
| Copy report | Copies the complete report to clipboard |
| Save report | Saves the report to Desktop |
| F5 | Starts a new scan |
| Page Up / Page Down | Scrolls through findings |

Reports are saved as:

`Desktop\BMemoryScanReport.txt`

## How It Works

### Phase 1: Process Detection

The scanner searches for running Java processes:

- `javaw.exe`
- `java.exe`

It analyzes process command lines to identify Minecraft instances using indicators such as:

- `net.minecraft`
- `fabric`
- `forge`
- `quilt`
- `lwjgl`
- `launchwrapper`
- `--gameDir`
- `--assetsDir`

If a Minecraft process cannot be identified, the scanner falls back to available `javaw.exe` processes.

### Phase 2: JVM Argument Analysis

Inspects the Java process command line and referenced argument files (`@argfile`).

Detects:

| Indicator | Description |
|---|---|
| `-javaagent` | Java agents attached to the JVM |
| `-agentpath` | Native JVM agent libraries |
| `-agentlib` | Native JVM agents |
| `-Dfabric.addMods` | Mods loaded from external directories |
| `-Xbootclasspath` | Modified Java boot classpath |
| `-XX:+DisableAttachMechanism` | Disabled JVM attach mechanism |
| `-noverify` | Disabled bytecode verification |
| `-Xverify:none` | Disabled bytecode verification |

Known launcher agents such as `theseus.jar`, `metadata.jar` and `newlaunch.jar` are treated as informational rather than suspicious.

### Phase 3: Loaded Module Analysis

Enumerates DLL modules loaded inside the Minecraft process.

Checks:

- DLL filenames matching known cheat client signatures.
- Missing DLL files that may have been deleted after loading.
- Digital signature validity using Windows Trust Verification.
- DLLs loaded from suspicious directories.
- Modules outside Windows and Java installation directories.

Suspicious locations include:

- `%TEMP%`
- `Downloads`
- `Desktop`
- `Users\Public`
- `ProgramData`
- `OneDrive`

Common Minecraft native libraries and launcher dependencies are excluded through allowlisting.

### Phase 4: Manual Mapping Detection

Enumerates virtual memory regions using `VirtualQueryEx`.

Searches for potential PE images that are stored outside normal image-backed memory.

Checks:

- DOS header (`MZ`).
- PE signature.
- `SizeOfImage`.
- Memory allocation boundaries.
- Executable memory protection.
- Whether the image is missing from the normal module list.

Executable PE images found in private or mapped memory are classified as critical indicators.

### Phase 5: Memory Signature Scanning

Scans readable process memory for known cheat-related strings.

The scanner uses the **Aho-Corasick multi-pattern matching algorithm** to efficiently search many signatures in a single pass.

Supported encodings:

- UTF-8 / ASCII
- UTF-16 LE

Memory is processed in 4 MB chunks, with matcher state preserved between consecutive chunks.

Each detected signature stores:

- Signature name.
- Number of matches.
- Memory address.
- Memory region type.
- Text preview.
- Encoding information.

### Built-in Detection Database

The scanner includes signatures for known Minecraft cheat clients and common modules.

**Known clients:**

- Doomsday Client
- Vape
- Meteor Client
- LiquidBounce
- Wurst
- Aristois
- Future
- Novoline
- Astolfo
- Sigma
- RusherHack
- ThunderHack
- 3arthh4ck
- SalHack
- KAMI Blue
- Prestige Client
- Argon Client
- Krypton Client
- Novoware
- 198Macros
- Asteria
- Xenon
- Hellion
- Osiris
- Cosmos
- Sorus
- Azura

**Combat:**

- KillAura
- AutoCrystal
- AutoAnchor
- TriggerBot
- AimAssist
- SilentAim
- AutoHitCrystal
- AutoDoubleHand
- ShieldBreaker
- AutoClicker

**Player / Utility:**

- AutoTotem
- AutoPot
- AntiKnockback
- FakeLag
- PingSpoof
- NoFall
- Freecam
- SelfDestruct

**Other indicators:**

- ClickGUI
- JNativeHook
- ImGui
- Phantom refmap
- Known suspicious package names

These patterns are heuristic indicators and are not all exclusive to cheat software.

## Custom Signatures

You can extend the built-in signature database using `signatures.txt` located next to the executable.

### Format

```text
client|Example Client|exampleclient,example/client,example.client
module|Example Module|examplemodule,example module
```

Each line contains:

`type|name|pattern1,pattern2,pattern3`

Supported types:

- `client` - known cheat client signatures.
- `module` - individual cheat module signatures.

Lines starting with `#` are ignored.

Patterns shorter than 4 characters are skipped.

The scanner automatically supports slash/dot package variants.

## Detection Severity

Every finding receives one of four severity levels.

| Severity | Description |
|---|---|
| INFO | Informational indicator, not necessarily suspicious |
| REVIEW | Minor indicator requiring manual verification |
| SUSPICIOUS | Potentially suspicious activity or module |
| CRITICAL | Strong indicator of injection or a known cheat client |

## Risk Score

The scanner calculates an overall risk score from 0 to 100.

| Finding | Score |
|---|---:|
| Critical indicator | +70 |
| Additional critical indicator | +10 |
| Suspicious indicator | +18 |
| Review indicator | +6 |

The final score is capped at 100.

A confirmed known cheat client signature results in a **Cheat client detected** verdict.

Possible verdicts:

- No indicators found
- Review needed
- Suspicious activity found
- Injection indicators found
- Cheat client detected

The score is a heuristic assessment, not a probability that the player is cheating.

## Report Sections

Each finding contains:

- Severity level.
- Detection category.
- Finding title.
- Description.
- Evidence.
- Associated process and PID.

The report also includes:

- Computer name.
- Scan timestamp.
- Final verdict.
- Risk score.
- Total memory scanned.
- Processes inspected.

## Demo Mode

The application includes a demo mode for testing the interface and generating screenshots without scanning a real Minecraft process.

Run:

```cmd
BMemoryScanner.exe --demo
```

Generate a screenshot:

```cmd
BMemoryScanner.exe --shot screenshot.png
```

The demo uses simulated findings. It does not represent a real scan.

## Self-Test

The project includes built-in tests for:

- Signature database loading.
- Case-insensitive matching.
- UTF-8 and UTF-16 scanning.
- Matches across memory chunk boundaries.
- PE header detection.
- JVM argument analysis.
- Access token protection.
- Verdict calculation.

Run:

```cmd
BMemoryScanner.exe --selftest
```

## Requirements

- Windows 10 / Windows 11
- Administrator privileges
- Minecraft Java Edition
- .NET Framework compatible with the compiled WinForms application
- 64-bit Windows recommended

## Privacy

B Memory Scanner performs its analysis locally.

- No memory contents are uploaded.
- No scan results are automatically transmitted.
- No external detection API is required.
- Custom signatures are read locally from `signatures.txt`.
- Reports are saved locally or copied to the clipboard only when requested.

**Important:** JVM command lines can contain sensitive launcher information. The scanner avoids including full command lines and access tokens in findings and reports.

## Limitations

B Memory Scanner is a heuristic detection tool, not a guaranteed cheat detector.

- Unknown cheat clients may not be detected.
- Stringless or heavily obfuscated cheats may evade signature scanning.
- Kernel-level cheats are outside the scope of this scanner.
- Some legitimate mods, overlays and Java agents may trigger false positives.
- Manually mapped PE detection can identify legitimate software components.
- Digital signatures alone do not determine whether a module is malicious.
- Memory access may be restricted by Windows security features or other software.

A clean scan does not guarantee that a Minecraft client is cheat-free.

Always manually verify suspicious findings before taking action.

## Disclaimer

This project is intended for educational purposes, Minecraft client integrity checks and defensive security research.

The scanner should not be used as the sole basis for player bans or disciplinary decisions.

## Credits

Made by **boniec**

Discord: **bboniec**
