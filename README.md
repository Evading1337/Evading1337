# Evading

**Security Research · Windows Internals · Reverse Engineering · Game Security**
Vulnerability Research · Malware-Analyse · Digitale Forensik · Kernel-Entwicklung

> *Analysieren · Verstehen · Entwickeln · Dokumentieren*

Ich untersuche Software, Spiele und Betriebssysteme dort, wo Abstraktionen enden: an der Grenze zwischen Firmware, Kernel und Usermode. Mich interessiert, wie Schutzmechanismen aufgebaut sind, wo ihre architektonischen Grenzen liegen und wie sich das Zusammenspiel von Angriff und Erkennung nachvollziehbar analysieren und dokumentieren lässt.

Mein Fokus liegt auf systemnaher Windows-Entwicklung, Binäranalyse, Anti-Cheat- und Pre-Boot-Forschung sowie forensischer Artefaktauswertung. Offensive Techniken untersuche ich **ausschließlich in eigenen Projekten und autorisierten Testumgebungen**, immer mit Blick darauf, welche Spuren sie hinterlassen und wie man sie erkennt.

---

## Schwerpunkte

### 1. Windows-Internals, Kernel & Speicherverwaltung
- **Treiberarchitektur:** Entwicklung und Analyse von WDM-/KMDF-Treibern unter Einhaltung der IRQL- und Synchronisationsregeln.
- **Speicherverwaltung & Adressierung:** MDL-basierte Speicheroperationen, Übersetzung virtueller in physische Adressen über `CR3` und Page Tables, Unterschiede zwischen prozessübergreifendem (`MmCopyVirtualMemory`) und physischem Speicherzugriff.

### 2. Anti-Cheat-Forschung & Pre-Boot-Systeme
*(ausschließlich in eigenen Projekten und autorisierten Testumgebungen)*
- **UEFI, Firmware & Boot-Kette:** UEFI-Treiberentwicklung mit `EDK II`, Analyse der Boot-Kette (`bootmgfw.efi` → `winload.efi`) und der EFI Runtime Services; Bewertung von DMA-Angriffsflächen sowie der Grenzen von Secure Boot und TPM.
- **Hooking über mehrere Ebenen:** Inline-, IAT/EAT- und VMT-Hooking im Usermode, Syscall-Interception im Kernel (SSDT, ETW-basierte Konzepte) und EPT-Hooking auf Hypervisor-Ebene.
- **Code-Ausführung & Mapping:** Manual Mapping von PE-Images, Reflective DLL Injection, Thread- und APC-basierte Ausführung sowie der Missbrauch signierter Komponenten und Kernel-Callbacks. Jede Technik wird zusammen mit ihren Erkennungsmerkmalen analysiert.
- **Erkennungsmechanismen & Kernel-Artefakte:** Wie Anti-Cheats prüfen, z. B. über `ObRegisterCallbacks`, Handle-Stripping, Stack-Walking und DPC-/NMI-basierte Checks; welche Spuren zurückbleiben, z. B. in `PiDDBCacheTable`, `MmUnloadedDrivers`, Pool-Tags und BigPool; dazu die Grenzen von PatchGuard.

### 3. Reverse Engineering & Binäranalyse
- **Vulnerability Research:** Statische und dynamische Analyse nativer Binaries, Deobfuskation, Prüfung von Speichersicherheit und Kontrollfluss-Schutz.
- **Client- & Speicheranalyse:** Rekonstruktion von Datenstrukturen und Objektbeziehungen (Pointer-Chains, Entity-Listen, Bone-Matrizen), automatisiert über Signatur-Scans und Offset-Dumping, die auch Client-Updates überstehen.

### 4. Malware-Analyse, Forensik & Tooling
- **Forensische Korrelation:** Speicherabbilder sowie Host- und Netzwerk-Telemetrie zusammenführen; präzise YARA-Regeln für ungewöhnliche Boot-, Treiber- und Prozesszustände.
- **Eigene Tools:** Analyse-, Dumping- und Instrumentierungswerkzeuge, mit denen sich Untersuchungen reproduzierbar wiederholen lassen.

---

## Tech Stack & Werkzeuge

| Bereich | Werkzeuge / Sprachen |
| :--- | :--- |
| **Sprachen** | `C` · `C++` · `Rust` · `Go` · `Python` · `x86/x64 Assembly` |
| **Low-Level & Plattformen** | `Windows Kernel (WDM/KMDF)` · `EDK II (UEFI)` · `Linux` · `QEMU/KVM` |
| **Reverse Engineering & Debugging** | `IDA Pro` · `Ghidra` · `WinDbg` · `x64dbg` · `GDB` · `ReClass.NET` · `Cheat Engine` |
| **Forensik & Detection** | `Volatility` · `YARA` · `Sysmon` · `Wireshark` · `Autopsy` |
| **Engineering & Infrastruktur** | `Git` · `Docker` · `PostgreSQL` · `TypeScript` · `PowerShell` · `Bash` |

---

## Projekte & Forschung

| Projekt | Beschreibung | Status |
| :--- | :--- | :--- |
| **4am Knowledge** | Technische Wissensbasis mit ausführlichen Writeups zu Reverse Engineering, Malware-Analyse, Forensik und praktischer Sicherheitsforschung, mit nachvollziehbaren Analysewegen statt reiner Ergebnisse. | Im Aufbau |
| **Evading AI** | Experimente mit LLM-gestützten Sicherheitsabläufen: automatisierte Recherche, Triage von Artefakten und Unterstützung bei der Analyse. | Aktiv |

---

## Praxis & Labs

- **Berufspraxis:** 1 Jahr in einem privaten IT-Unternehmen mit Schwerpunkt Systembetrieb und Sicherheit.
- **Offensive & Defensive Labs:** Regelmäßige Arbeit auf TryHackMe und in CTFs: Web Application Security, Enumeration, Privilege Escalation (Linux/Windows) und OSINT.
- **Ausgewählte Challenges:** *Mr. Robot CTF* · *Anonymous* · *Internal* · *Iron Corp* · *Uranium CTF*

---

## Arbeitsweise

> **Reproduzierbarkeit vor Tempo.**

- **Saubere Testumgebungen:** isolierte VMs, Snapshots und kontrollierte Ausgangszustände.
- **Klare Hypothesen:** Jede Analyse beginnt mit einer Frage und endet mit einem belegten Ergebnis.
- **Dokumentierte Artefakte:** Notizen, Dumps und Writeups, die auch Dritte nachvollziehen können.
- **Werkzeuge statt Wiederholung:** Was ich zweimal manuell mache, wird automatisiert.

<!-- Kontakt · PGP · Blog -->
