<div align="center">

# Evading

**Game Hacking · Anti-Cheat Research · Windows Internals · Reverse Engineering**

<br>

![Focus](https://img.shields.io/badge/Focus-Game%20Hacking-8B0000?style=for-the-badge)
![Research](https://img.shields.io/badge/Research-Anti--Cheat-0078D6?style=for-the-badge&logo=windows&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-Windows%20x64-2E2E2E?style=for-the-badge)

<br>

*Analysieren · Verstehen · Entwickeln · Dokumentieren*

</div>

---

### Über mich

Ich beschäftige mich mit Game Hacking, Anti-Cheat-Systemen und Windows-Internals. Mich interessiert, wie Spiele und ihre Schutzmechanismen intern funktionieren, was Anti-Cheats prüfen und wo ihre Grenzen liegen.

Meine Ergebnisse dokumentiere ich in Writeups und eigenen Tools.

> [!IMPORTANT]
> Alle Arbeiten entstehen **ausschließlich in eigenen Projekten und autorisierten Testumgebungen**.

---

## Schwerpunkte

### Vertieft

- **Game-Client-Analyse:** Rekonstruktion komplexer Spielstrukturen und Objektgraphen (Pointer-Chains, Entity-Arrays, Bone-Matrizen) sowie automatisiertes Offset-Dumping und update-resiliente Signatur-Pipelines.
- **Usermode-Instrumentation & Stealth-Mapping:** Header-freies Manual PE-Mapping (inkl. manueller TLS-, Import- und `.pdata`/Exception-Registrierung), Module-Stomping signierter Module, Shadow-VMT- & Page-Guard-/VEH-Hooking sowie Wahrung konsistenter Callstacks bei indirekten Ausführungspfaden.
- **Kernel-Architektur & Physischer Speicherzugriff:** Systemnahe Kernel-Entwicklung abseits klassischer `IOCTL`-Device-Objekte – attach-freie `CR3`-/Page-Table-Walks (`PML4` → `PT`), dynamisches PTE-Remapping und direkter physischer Speicherzugriff, MDL-Operationen sowie IRQL-sichere, lockfreie Inter-Process-Kommunikation.
- **Moderne Anti-Cheat-Telemetrie & Kernel-Forensik:** Tiefenanalyse aktueller Erkennungsarchitekturen – `NMI`- sowie `APC`/`DPC`-basiertes Stack-Unwinding über System-Threads, `EtwTi`-Telemetrie, PFN- und `BigPool`-Inspektion, `ObRegisterCallbacks` sowie persistente Lade-Spuren (`PiDDBCacheTable`, `MmUnloadedDrivers`, `KernelHashBucketList`, `WdFilter`) unter `HVCI`/`VBS`- und `PatchGuard`-Grenzen.

### Aktuell in Arbeit

- **Hypervisor & SLAT:** Intel VT-x / AMD-V Architektur, EPT-Split-Views (Trennung von Execute- und Read/Write-Sichten) sowie Analyse von VM-Exit- und Timing-Verhalten.
- **UEFI & Pre-Boot:** Entwicklung von `EDK II`-Treibern, EFI Runtime Services sowie Analyse der Boot-Transition (`bootmgfw.efi` → `winload.efi` bis `ExitBootServices`).

---

## Tech Stack

<div align="center">

<img src="https://skillicons.dev/icons?i=c,cpp,rust,go,py,js,ts,linux,windows,powershell,bash,docker,git,postgres&perline=14" alt="Tech Stack" />

</div>

<br>

| Bereich | Werkzeuge |
| :--- | :--- |
| **Sprachen** | `C` · `C++` · `Rust` · `Go` · `Python` · `x86/x64 Assembly` |
| **Low-Level & Plattformen** | `Windows Kernel (WDM/KMDF)` · `EDK II (UEFI)` · `Linux` · `QEMU/KVM` |
| **Reverse Engineering & Debugging** | `IDA Pro` · `Ghidra` · `WinDbg` · `x64dbg` · `GDB` · `ReClass.NET` · `Cheat Engine` |
| **Forensik & Monitoring** | `Volatility` · `YARA` · `Sysmon` · `Wireshark` · `Autopsy` |
| **Engineering & Infrastruktur** | `Git` · `Docker` · `PostgreSQL` · `JavaScript` · `TypeScript` · `PowerShell` · `Bash` |

---

## Projekte

| Projekt | Beschreibung | Status |
| :--- | :--- | :---: |
| **[4am Knowledge](#)** | Writeups zu Reverse Engineering, Windows-Internals und Anti-Cheat-Forschung, jeweils mit nachvollziehbarem Analyseweg. | ![](https://img.shields.io/badge/-Im%20Aufbau-orange?style=flat-square) |
| **[Evading AI](#)** | Experimente mit KI-gestützter Recherche, Triage und Automatisierung in Sicherheits- und Analyse-Workflows. | ![](https://img.shields.io/badge/-Aktiv-brightgreen?style=flat-square) |

---

## Erfahrung & Labs

- **Berufspraxis:** 1 Jahr in einem privaten IT-Unternehmen (Systembetrieb & Sicherheit).
- **Labs & CTFs:** TryHackMe und CTFs mit Fokus auf Web-Sicherheit, Enumeration, Privilege Escalation und OSINT.
- **Ausgewählte Challenges:** *Mr. Robot CTF* · *Anonymous* · *Internal* · *Iron Corp* · *Uranium CTF*

---

## Arbeitsweise

> **Reproduzierbarkeit vor Tempo.**

- **Isolierte Testumgebungen:** VMs, Snapshots und reproduzierbare Ausgangszustände.
- **Dokumentation:** Jede Analyse wird so festgehalten, dass Dritte sie nachvollziehen können.
- **Automatisierung:** Wiederkehrende Schritte werden in eigene Tools gegossen.

---

<div align="center">

<!-- Links bei (#) eintragen oder nicht benötigte Badges löschen -->
[![Blog](https://img.shields.io/badge/4am%20Knowledge-Blog-black?style=for-the-badge&logo=gitbook&logoColor=white)](#)
[![TryHackMe](https://img.shields.io/badge/TryHackMe-Profil-212C42?style=for-the-badge&logo=tryhackme&logoColor=white)](#)
[![Mail](https://img.shields.io/badge/Kontakt-E--Mail-555555?style=for-the-badge&logo=protonmail&logoColor=white)](#)

</div>
