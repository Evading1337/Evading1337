<div align="center">

# Evading

**Game Hacking · Anti-Cheat Research · Windows Internals · Reverse Engineering**

<sub>UEFI · Hypervisor · Kernel · Usermode · Game-Client-Analyse</sub>

<br>

![Focus](https://img.shields.io/badge/Focus-Game%20Hacking-8B0000?style=for-the-badge)
![Research](https://img.shields.io/badge/Research-Anti--Cheat-0078D6?style=for-the-badge&logo=windows&logoColor=white)
![Kernel](https://img.shields.io/badge/Level-Firmware%20→%20Usermode-2E2E2E?style=for-the-badge)

<br>

*Analysieren · Verstehen · Entwickeln · Dokumentieren*

</div>

---

### Über mich

Ich untersuche Spiele und Betriebssysteme dort, wo Abstraktionen enden: an der Grenze zwischen **Firmware, Hypervisor, Kernel und Usermode**. Mich interessiert, wie Anti-Cheat-Systeme aufgebaut sind, was sie prüfen und wo ihre architektonischen Grenzen liegen.

Mein Fokus liegt auf Game Hacking, Anti-Cheat-Forschung und systemnaher Windows-Entwicklung.

> [!IMPORTANT]
> Game Hacking & Anti-Cheat-Bypass-Forschung, **ausschließlich in eigenen Projekten und autorisierten Testumgebungen**.

---

## Schwerpunkte

Ich analysiere Anti-Cheat-Systeme von der Firmware bis in den Usermode, also wie sie erkennen, was sie prüfen und an welchen Stellen sie sich umgehen lassen. Das setze ich in eigenen Testumgebungen praktisch um.

<details open>
<summary><b>01 · Firmware & Pre-Boot (UEFI)</b></summary>
<br>

- **UEFI-Entwicklung:** Eigene UEFI-Treiber mit `EDK II`, EFI Runtime Services.
- **Boot-Kette:** Analyse von `bootmgfw.efi` → `winload.efi` und der Übergabe an den Kernel.
- **Plattform-Grenzen:** DMA-Konzepte, Secure Boot und TPM aus Sicht von Anti-Cheat-Systemen.

</details>

<details open>
<summary><b>02 · Hypervisor</b></summary>
<br>

- **Virtualisierung:** Intel VT-x / AMD-V Grundlagen und EPT-Hooking.
- **Sichtbarkeit:** Wie Anti-Cheats Hypervisoren und virtualisierte Umgebungen erkennen.

</details>

<details open>
<summary><b>03 · Kernel</b></summary>
<br>

- **Treiberentwicklung:** WDM/KMDF, IRQL-Management, MDL-Speicheroperationen.
- **Speicherzugriff:** `MmCopyVirtualMemory`, physischer Speicherzugriff, `CR3`-Translation.
- **Syscall-Ebene:** SSDT- und ETW-basierte Hook-Konzepte (`InfinityHook`), Grenzen von PatchGuard.
- **Anti-Cheat-Mechanismen:** `ObRegisterCallbacks`, Handle-Stripping, Stack-Walking, DPC-/NMI-Checks.
- **Treiber-Spuren:** `PiDDBCacheTable`, `MmUnloadedDrivers`, Pool-Tags, BigPool-Einträge.

</details>

<details open>
<summary><b>04 · Usermode & Injection</b></summary>
<br>

- **Hooking:** Inline-, IAT/EAT- und VMT-Hooking.
- **Injection:** Manual Mapping, Reflective DLL Injection, Thread Hijacking, APC Injection.
- **Ausführung über Fremdkomponenten:** Signierte Systemkomponenten und Callbacks.

</details>

<details open>
<summary><b>05 · Game-Client-Analyse</b></summary>
<br>

- **Reverse Engineering:** Rekonstruktion von Datenstrukturen, Pointer-Chains, Entity-Listen und Bone-Matrizen.
- **Automatisierung:** Offset-Dumping, Signatur-Scans und Pattern-Automatisierung, die auch Client-Updates überstehen.

</details>

---

## Tech Stack

<div align="center">

<img src="https://skillicons.dev/icons?i=c,cpp,rust,go,py,linux,windows,powershell,bash,docker,git,postgres,ts&perline=13" alt="Tech Stack" />

</div>

<br>

| Bereich | Werkzeuge |
| :--- | :--- |
| **Sprachen** | `C` · `C++` · `Rust` · `Go` · `Python` · `x86/x64 Assembly` |
| **Low-Level & Plattformen** | `Windows Kernel (WDM/KMDF)` · `EDK II (UEFI)` · `Linux` · `QEMU/KVM` |
| **Reverse Engineering & Debugging** | `IDA Pro` · `Ghidra` · `WinDbg` · `x64dbg` · `GDB` · `ReClass.NET` · `Cheat Engine` |
| **Engineering & Infrastruktur** | `Git` · `Docker` · `PostgreSQL` · `TypeScript` · `PowerShell` · `Bash` |

---

## Projekte & Forschung

| Projekt | Beschreibung | Status |
| :--- | :--- | :---: |
| **[4am Knowledge](#)** | Technische Wissensbasis mit ausführlichen Writeups zu Reverse Engineering, Windows-Internals und Anti-Cheat-Forschung, mit nachvollziehbaren Analysewegen statt reiner Ergebnisse. | ![](https://img.shields.io/badge/-Im%20Aufbau-orange?style=flat-square) |
| **[Evading AI](#)** | Experimente mit LLM-gestützten Abläufen: automatisierte Recherche, Triage und Unterstützung bei der Analyse. | ![](https://img.shields.io/badge/-Aktiv-brightgreen?style=flat-square) |

---

## Praxis & Labs

- **Berufspraxis:** 1 Jahr in einem privaten IT-Unternehmen mit Schwerpunkt Systembetrieb und Sicherheit.
- **Offensive & Defensive Labs:** Regelmäßige Arbeit auf TryHackMe und in CTFs: Web Application Security, Enumeration, Privilege Escalation (Linux/Windows) und OSINT.
- **Ausgewählte Challenges:** *Mr. Robot CTF* · *Anonymous* · *Internal* · *Iron Corp* · *Uranium CTF*

---

## Arbeitsweise

> **Reproduzierbarkeit vor Tempo.**

| Prinzip | Umsetzung |
| :--- | :--- |
| **Saubere Testumgebungen** | Isolierte VMs, Snapshots und kontrollierte Ausgangszustände |
| **Klare Hypothesen** | Jede Analyse beginnt mit einer Frage und endet mit einem belegten Ergebnis |
| **Dokumentierte Artefakte** | Notizen, Dumps und Writeups, die auch Dritte nachvollziehen können |
| **Werkzeuge statt Wiederholung** | Was ich zweimal manuell mache, wird automatisiert |

---

<div align="center">

<!-- Links eintragen, nicht benötigte Badges entfernen -->
[![Blog](https://img.shields.io/badge/4am%20Knowledge-Blog-black?style=for-the-badge&logo=gitbook&logoColor=white)](#)
[![TryHackMe](https://img.shields.io/badge/TryHackMe-Profil-212C42?style=for-the-badge&logo=tryhackme&logoColor=white)](#)
[![Mail](https://img.shields.io/badge/Kontakt-E--Mail-555555?style=for-the-badge&logo=protonmail&logoColor=white)](#)

<sub>PGP: <code>XXXX XXXX XXXX XXXX</code></sub>

</div>
