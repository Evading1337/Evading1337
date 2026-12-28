<div align="center">

# Evading

**Security Research · Windows Internals · Reverse Engineering · Game Security**

<sub>Vulnerability Research · Malware-Analyse · Digitale Forensik · Kernel-Entwicklung</sub>

<br>

![Focus](https://img.shields.io/badge/Focus-Windows%20Internals-0078D6?style=for-the-badge&logo=windows&logoColor=white)
![Research](https://img.shields.io/badge/Research-Reverse%20Engineering-8B0000?style=for-the-badge)
![Forensics](https://img.shields.io/badge/Defense-Forensics%20%26%20Detection-2E7D32?style=for-the-badge)

<br>

*Analysieren · Verstehen · Entwickeln · Dokumentieren*

</div>

---

### Über mich

Ich untersuche Software, Spiele und Betriebssysteme dort, wo Abstraktionen enden: an der Grenze zwischen **Firmware, Kernel und Usermode**. Mich interessiert, wie Schutzmechanismen aufgebaut sind, wo ihre architektonischen Grenzen liegen und wie sich das Zusammenspiel von Angriff und Erkennung nachvollziehbar analysieren und dokumentieren lässt.

Mein Fokus liegt auf systemnaher Windows-Entwicklung, Binäranalyse, Anti-Cheat- und Pre-Boot-Forschung sowie forensischer Artefaktauswertung.

> [!IMPORTANT]
> Offensive Techniken untersuche ich **ausschließlich in eigenen Projekten und autorisierten Testumgebungen**, immer mit Blick darauf, welche Spuren sie hinterlassen und wie man sie erkennt.

---

## Schwerpunkte

<details open>
<summary><b>01 · Windows-Internals, Kernel & Speicherverwaltung</b></summary>
<br>

- **Treiberarchitektur:** Entwicklung und Analyse von WDM-/KMDF-Treibern unter Einhaltung der IRQL- und Synchronisationsregeln.
- **Speicherverwaltung & Adressierung:** MDL-basierte Speicheroperationen, Übersetzung virtueller in physische Adressen über `CR3` und Page Tables, Unterschiede zwischen prozessübergreifendem (`MmCopyVirtualMemory`) und physischem Speicherzugriff.

</details>

<details open>
<summary><b>02 · Anti-Cheat-Forschung & Pre-Boot-Systeme</b></summary>
<br>

- **UEFI, Firmware & Boot-Kette:** UEFI-Treiberentwicklung mit `EDK II`, Analyse der Boot-Kette (`bootmgfw.efi` → `winload.efi`) und der EFI Runtime Services; Bewertung von DMA-Angriffsflächen sowie der Grenzen von Secure Boot und TPM.
- **Hooking über mehrere Ebenen:** Inline-, IAT/EAT- und VMT-Hooking im Usermode, Syscall-Interception im Kernel (SSDT, ETW-basierte Konzepte) und EPT-Hooking auf Hypervisor-Ebene.
- **Code-Ausführung & Mapping:** Manual Mapping von PE-Images, Reflective DLL Injection, Thread- und APC-basierte Ausführung sowie Missbrauch signierter Komponenten und Kernel-Callbacks. Jede Technik wird zusammen mit ihren Erkennungsmerkmalen analysiert.
- **Erkennungsmechanismen & Kernel-Artefakte:** Wie Anti-Cheats prüfen (`ObRegisterCallbacks`, Handle-Stripping, Stack-Walking, DPC-/NMI-Checks) und welche Spuren zurückbleiben (`PiDDBCacheTable`, `MmUnloadedDrivers`, Pool-Tags, BigPool); dazu die Grenzen von PatchGuard.

</details>

<details open>
<summary><b>03 · Reverse Engineering & Binäranalyse</b></summary>
<br>

- **Vulnerability Research:** Statische und dynamische Analyse nativer Binaries, Deobfuskation, Prüfung von Speichersicherheit und Kontrollfluss-Schutz.
- **Client- & Speicheranalyse:** Rekonstruktion von Datenstrukturen und Objektbeziehungen (Pointer-Chains, Entity-Listen, Bone-Matrizen), automatisiert über Signatur-Scans und Offset-Dumping, die auch Client-Updates überstehen.

</details>

<details open>
<summary><b>04 · Malware-Analyse, Forensik & Tooling</b></summary>
<br>

- **Forensische Korrelation:** Speicherabbilder sowie Host- und Netzwerk-Telemetrie zusammenführen; präzise YARA-Regeln für ungewöhnliche Boot-, Treiber- und Prozesszustände.
- **Eigene Tools:** Analyse-, Dumping- und Instrumentierungswerkzeuge, mit denen sich Untersuchungen reproduzierbar wiederholen lassen.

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
| **Forensik & Detection** | `Volatility` · `YARA` · `Sysmon` · `Wireshark` · `Autopsy` |
| **Engineering & Infrastruktur** | `Git` · `Docker` · `PostgreSQL` · `TypeScript` · `PowerShell` · `Bash` |

---

## Projekte & Forschung

| Projekt | Beschreibung | Status |
| :--- | :--- | :---: |
| **[4am Knowledge](#)** | Technische Wissensbasis mit ausführlichen Writeups zu Reverse Engineering, Malware-Analyse, Forensik und praktischer Sicherheitsforschung, mit nachvollziehbaren Analysewegen statt reiner Ergebnisse. | ![](https://img.shields.io/badge/-Im%20Aufbau-orange?style=flat-square) |
| **[Evading AI](#)** | Experimente mit LLM-gestützten Sicherheitsabläufen: automatisierte Recherche, Triage von Artefakten und Unterstützung bei der Analyse. | ![](https://img.shields.io/badge/-Aktiv-brightgreen?style=flat-square) |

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
