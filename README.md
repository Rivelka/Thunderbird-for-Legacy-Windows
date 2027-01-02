# Thunderbird for Legacy Windows (Windows XP / Server 2003 / Vista / 7 / 8 / 8.1)

Mozilla Thunderbird officially dropped support for Windows XP and Server 2003 after version 52.9.1 ESR, for Windows Vista after version 52.9.1 ESR, and for Windows 7 / 8 / 8.1 after version 115.18.0 ESR. Unlike Firefox, Thunderbird did not receive official extended ESR support for legacy platforms.

This project backports modern and intermediate milestone versions of **Mozilla Thunderbird (17.0.11, 38.8.0 & 52.9.1 Earlybird, 78 ESR, 88 Beta, 89 Nightly Proton UI, 90 Beta, 91 Nightly, 116 Beta, 117 Nightly, 128+ ESR, 132 Release, 133+ Daily Nebula UI, 140+ ESR Eclipse UI, and 153+ ESR Meadow UI)** to legacy Windows operating systems (NT 5.1 through NT 6.3) without requiring an Extended Kernel (including One-Core-API).

![Thunderbird 153.7.0 on Windows XP SP2](https://github.com/Rivelka/Thunderbird-for-Legacy-Windows/blob/main/Thunderbird%20153.7.0%20-%20Windows%20XP%20SP2%20v1%20CENSORED.png)

---

## 📌 Compatibility Matrix

| OS Version | Architecture | Supported / Tested Branches | Status |
| :--- | :--- | :--- | :--- |
| **Windows 8.1** (NT 6.3) | x64 / x86 | **153.7.0 ESR (x64 / x86)**, **140.17.0 ESR (x86)**, 133.0a1, 132.0.1, 128.14.0 ESR, 117.0a1, 116.0b7, 91.0a1, 90.0b3, 89.0a1, 88.0b3, 78.14.0 | ✅ Fully Supported |
| **Windows 8** (NT 6.2) | x64 / x86 | **153.7.0 ESR (x64 / x86)**, **140.17.0 ESR (x86)**, 133.0a1, 132.0.1, 128.14.0 ESR, 117.0a1, 116.0b7, 91.0a1, 90.0b3, 89.0a1, 88.0b3, 78.14.0 | ✅ Fully Supported |
| **Windows 7 SP1** (NT 6.1) | x64 / x86 | **153.7.0 ESR (x64 / x86)**, **140.17.0 ESR (x86)**, **128.14.0 ESR (x64 / x86)**, 117.0a1, 116.0b7, 78.14.0 | ✅ Supported (v78 / v116 / v117 / **v128 ESR** / **v140 x86** / **v153 ESR**) |
| **Windows Vista SP2** (NT 6.0) | x64 / x86 | **153.7.0 ESR (x64 / x86)**, **140.17.0 ESR (x86)**, **128.14.0 ESR (x64 / x86)**, **89.0a1 (2021-03-29)**, **88.0b3**, **78.14.0**<br>*(90.0b3, 91.0a1 & 89.0a1 2021-04-07: executable with font glitch)* | ✅ Supported (Working Fonts: v78 / v88 / v89 / **v128 ESR** / **v140 x86** / **v153 ESR**)<br>⚠️ Experimental (Broken Font: v90 / v91) |
| **Windows Server 2003 SP1 / SP2** (NT 5.2) | x86 | **153.9.0 ESR (x86 - v1, experimental)**, **153.7.0 ESR (x86 - v2)** | ✅ Supported (**v153.7.0 x86**)<br>⚠️ Experimental (**v153.9.0 x86**) |
| **Windows Server 2003 RTM** (NT 5.2) | x86 | **52.9.1 (Earlybird, x86 - v1)**, **38.8.0 (Earlybird, x86)**, **17.0.11 (Earlybird, x86)**<br>*(login/TLS untested)* | ✅ Tested (**v17.0.11 / v38.8.0 / v52.9.1 Earlybird x86**)<br>⚠️ Pre-release (Login/TLS Untested) |
| **Windows XP Professional x64 SP1 / SP2** (NT 5.2) | x86 (WOW64) | **153.7.0 ESR (x86 - v2)** | ✅ Supported (**v153.7.0 x86**) |
| **Windows XP SP2 / SP3** (NT 5.1) | x86 | **153.9.0 ESR (x86 - v1, experimental)**, **153.7.0 ESR (x86 - v2)** | ✅ Supported (**v153.7.0 x86**)<br>⚠️ Experimental (**v153.9.0 x86**) |
| **Windows XP SP1** (NT 5.1) | x86 | **52.9.1 (Earlybird, x86 - v1)**, **38.8.0 (Earlybird, x86)**, **17.0.11 (Earlybird, x86)**<br>*(clean launch verified; login/TLS untested)* | ✅ Tested (**v17.0.11 / v38.8.0 / v52.9.1 Earlybird x86**)<br>⚠️ Pre-release (Login/TLS Untested) |

---

## ⚙️ Changes & Modifications

- **Subsystem Version Patching:** PE headers patched from modern Windows versions down to NT 5.1 (XP), NT 5.2 (Server 2003 / XP x64), NT 6.0 (Vista), NT 6.1 (Win 7), and NT 6.2 (Win 8).
- **Multi-Architecture Builds & Installers:** Packages provided as standalone archives in both **32-bit (x86)** and **64-bit (x64)** architectures depending on OS and release, plus setup installers (`*_Setup.exe`) introduced with `153.9.0-v1` for Windows XP SP2+ / Server 2003 SP1+.
- **Source-Level Backports & Engine Patches:** Custom-compiled trees (`comm-esr128`, `comm-esr140`, `comm-esr153`) removing hardcoded modern Windows dependencies, resolving post-2021 DirectWrite font rendering glitches, and adapting the Gecko runtime directly for Windows XP SP2/SP3, Windows Server 2003 SP1/SP2, Windows XP x64 SP1/SP2, Windows Vista SP2, and Windows 7 SP1.
- **API Redirection & Shims (No Extended Kernel / No One-Core-API):**
  - Redirected thread affinity calls (`GetThreadGroupAffinity` / `SetThreadGroupAffinity`).
  - Stubbed missing Windows Error Reporting calls (`WerRegisterRuntimeExceptionModule`, `WerUnregisterRuntimeExceptionModule` $\to$ `WerRegisterFile` / `WerUnregisterFile`).
  - Redirected missing kernel, shell, user, and DWM calls (`TryAcquireSRWLockExclusive`, `K32*` functions, `SetGestureConfig`, `DwmInvalidateIconicBitmaps`, etc.).
- **Proton, Nebula, Eclipse & Meadow UI Implementations:** Modern interface backports (up to Thunderbird 153 ESR Meadow UI on XP/Server 2003/Vista/7/8/8.1) running smoothly on legacy Windows desktop compositors.
- **Legacy XP SP1 & Server 2003 RTM Milestone Coverage:** Released **Earlybird 17.0.11 (x86, `en-US`, ~65 MB RAM on XP SP1)**, **Earlybird 38.8.0 (x86, `en-US`, ~107 MB RAM on XP SP1)**, and **Earlybird 52.9.1 (x86, `en-US`, ~164 MB RAM on XP SP1)** — all running natively on Windows XP Professional SP1 and Windows Server 2003 RTM without an Extended Kernel or One-Core-API.
- **Auto-Update Lock:** Enterprise distribution policies (`distribution/policies.json`) bundled by default on newer ESR branches (128+ / 140+ / 153+) to prevent binaries from being overwritten by Mozilla update servers. Older branches (such as `17.0.11`, `38.8.0`, and `52.9.1`) generally do not support this policy lock and should be kept offline or used without running the built-in updater.
- **Language Availability:** Packages available in Polish (`pl-PL`) and English (`en-US`) depending on branch release.

---

## 🛟 Releases

- **[Thunderbird / Earlybird 52.9.1 (Windows XP SP1 & Server 2003 RTM - 32-bit)](https://github.com/Rivelka/Thunderbird-for-Legacy-Windows/releases/tag/52.9.1-v1)** — *January 2, 2027* *(Pre-release / experimental)*  
  Added **32-bit (x86)** release of **Earlybird 52.9.1** — the final official major branch to support Windows XP and Server 2003 (typically requiring XP SP2+ / Server 2003 SP1+) — running natively on **Windows XP SP1 (NT 5.1)** and **Windows Server 2003 RTM (NT 5.2)** without an Extended Kernel or One-Core-API:
  - Verified clean startup on Microsoft Windows XP Professional SP1 (`en-US`) to the `Home` view (`Earlybird Mail - Local Folders` with `Trash` and `Outbox`), full `Accounts` section, active `Write`, `Chat`, and `Address Book` toolbar buttons, and a clean `Done` status bar.
  - Also confirmed working on **Windows Server 2003 RTM (NT 5.2, x86)**.
  - Single-process runtime (`thunderbird.exe`, ~164 MB RAM / `167,988 K` observed on a 1.00 GB RAM Windows XP SP1 test VM, commit charge `228M / 2462M`, 22 processes).
  - Available in **English (`en-US`)** (`Earlybird` branding). Email login and modern TLS / OAuth2 support have not been tested yet.
- **[Thunderbird / Earlybird 17.0.11 & 38.8.0 (Windows XP SP1 & Server 2003 RTM - 32-bit)](https://github.com/Rivelka/Thunderbird-for-Legacy-Windows/releases/tag/17.0.11-38.8.0)** — *December 31, 2026* *(Year-End Pre-release)*  
  Year-end bonus release bringing two classic **32-bit (x86)** builds running natively on **Windows XP SP1 (NT 5.1)** and **Windows Server 2003 RTM (NT 5.2)** without an Extended Kernel or One-Core-API ([Screenshot: Earlybird 38.8.0 on Windows XP SP1](https://github.com/Rivelka/Thunderbird-for-Legacy-Windows/blob/main/Thunderbird%2038.8.0%20-%20Windows%20XP%20SP1%20v3.png)):
  - **Earlybird 38.8.0 (x86, `en-US`):** Clean startup verified on Microsoft Windows XP Professional SP1 to the main window (status `Done`, unconfigured profile); single-process runtime (~107 MB RAM / `109,496 K` observed on a 1.00 GB RAM test VM). Also confirmed working on **Windows Server 2003 RTM (NT 5.2, x86)**.
  - **Earlybird 17.0.11 (x86, `en-US`):** Clean startup verified on Microsoft Windows XP Professional SP1 (`default` update channel) to the `Accounts` screen (`Create a new account`, status `Done`); single-process runtime (~65 MB RAM / `66,420 K` observed on a 1.00 GB RAM test VM). Also confirmed working on **Windows Server 2003 RTM (NT 5.2, x86)**.
  - Both builds retain **Earlybird** branding and an **English (`en-US`)** interface. Email login and modern TLS / OAuth2 support have not been tested yet — treat these builds as experimental / archival XP SP1 & Server 2003 RTM milestones rather than daily-driver clients.
- **[Thunderbird 153.9.0 v1 (Windows XP SP2+ & Server 2003 SP1+ - 32-bit, Experimental)](https://github.com/Rivelka/Thunderbird-for-Legacy-Windows/releases/tag/153.9.0-v1)** — *December 29, 2026*  
  Introduced experimental **32-bit (x86)** support for **Thunderbird 153.9.0 ESR (Meadow UI)** targeting **Windows XP (at least SP2)** and **Windows Server 2003 (at least SP1)**:
  - Built directly from modified `comm-esr153` sources without requiring One-Core-API or any other Extended Kernel (101 major versions ahead of the last official Windows XP / Server 2003 release, 52.9.1 ESR).
  - Distributed as setup installers: `Thunderbird_153.9.0esr_XP_x86_en-US_Setup.exe` (**English, `en-US`**) and `Thunderbird_153.9.0esr_XP_x86_pl_Setup.exe` (**Polish, `pl-PL`**), alongside source code archives (`zip` and `tar.gz`).
  - Demonstrated working Meadow UI dark mode, Gmail OAuth2 sign-in, IMAP synchronization, calendar/Events panel, and test mail handling on Windows XP Professional SP2 (x86).
- **[Thunderbird 153.7.0 v2 (Windows XP SP2/SP3, XP x64 SP1/SP2 & Server 2003 SP1/SP2 - 32-bit)](https://github.com/Rivelka/Thunderbird-for-Legacy-Windows/releases/tag/153.7.0-v2)** — *December 22, 2026*  
  Added standalone **32-bit (x86)** release of **Thunderbird 153.7.0 ESR (Meadow UI)** natively backported to **Windows XP SP2 / SP3 (x86)**, **Windows XP Professional x64 Edition SP1 / SP2** (via WOW64), and **Windows Server 2003 SP1 / SP2 (x86)** via source code modifications:
  - Built directly from modified `comm-esr153` sources without requiring One-Core-API or any other Extended Kernel (101 major versions ahead of the last official Windows XP / Server 2003 release, 52.9.1 ESR).
  - Fully working text and UI font rendering, Meadow UI, dark mode, Today Pane calendar/events, extensions, OAuth2 account login, and complete IMAP/POP3/SMTP mail support.
  - Available in **Polish (`pl-PL`)** and **English (`en-US`)**.
- **[Thunderbird 153.7.0 (Windows Vista SP2 & Newer - 32-bit & 64-bit)](https://github.com/Rivelka/Thunderbird-for-Legacy-Windows/releases/tag/153.7.0-v1)** — *November 13, 2026* *(Updated November 17, 2026 with native 64-bit build)*<br>
  Added standalone **32-bit (x86)** and **64-bit (x64)** releases of **Thunderbird 153.7.0 ESR (Meadow UI)** natively backported to **Windows Vista SP2** (and compatible with Windows 7, 8, and 8.1) via source code modifications:
  - Built directly from modified `comm-esr153` sources without requiring an Extended Kernel (101 major versions ahead of the last official Vista release, 52.9.0 ESR).
  - Full 32-bit and 64-bit memory addressing, working text and UI font rendering, native Aero Glass frame integration, Meadow UI, dark mode, Today Pane calendar/events, extensions, OAuth2 account login, and complete IMAP/POP3/SMTP mail support.
  - Available in **Polish (`pl-PL`)** and **English (`en-US`)**.
- **[Thunderbird 140.17.0 (Windows Vista SP2 & Newer - 32-bit)](https://github.com/Rivelka/Thunderbird-for-Legacy-Windows/releases/tag/140.17.0-v1)** — *November 7, 2026*  
  Added standalone **32-bit (x86)** release of **Thunderbird 140.17.0 ESR (Eclipse UI)** natively backported to **Windows Vista SP2** (and compatible with Windows 7, 8, and 8.1) via source code modifications:
  - Built directly from modified `comm-esr140` sources without requiring an Extended Kernel (88 major versions ahead of the last official Vista release, 52.9.0 ESR).
  - Fully working text and UI font rendering, native Aero Glass frame integration, dark mode, extensions, account login, and complete IMAP/POP3/SMTP mail support.
  - Available in **Polish (`pl-PL`)** and **English (`en-US`)**.
- **[Thunderbird 128.14.0 (Windows Vista SP2 - 64-bit)](https://github.com/Rivelka/Thunderbird-for-Legacy-Windows/releases/tag/128.14.0-v4)** — *October 16, 2026*  
  Added native standalone **64-bit (x64)** release of **Thunderbird 128.14.0 ESR (Nebula UI)** for **Windows Vista SP2** built from source:
  - Compiled directly from modified `comm-esr128` sources without requiring an Extended Kernel (surpassing the 115 ESR Extended Kernel ceiling).
  - Full 64-bit memory addressing, working text and UI font rendering, native Aero Glass frame integration, dark mode, extensions, account login, and complete IMAP/POP3/SMTP mail support.
  - Available in **Polish (`pl-PL`)** and **English (`en-US`)**.
- **[Thunderbird 128.14.0 (Windows Vista SP2 - 32-bit)](https://github.com/Rivelka/Thunderbird-for-Legacy-Windows/releases/tag/128.14.0-v4)** — *October 14, 2026*  
  Added standalone **32-bit (x86)** release of **Thunderbird 128.14.0 ESR (Nebula UI)** natively backported to **Windows Vista SP2** via source code modifications:
  - Built directly from modified `comm-esr128` sources without requiring an Extended Kernel (surpassing the 115 ESR Extended Kernel ceiling).
  - Fully working text and UI font rendering, native Aero Glass frame integration, dark mode, extensions, account login, and complete IMAP/POP3/SMTP mail support.
  - Available in **Polish (`pl-PL`)** and **English (`en-US`)**.
- **[Thunderbird 128.14.0 (Windows 7 SP1 - 64-bit)](https://github.com/Rivelka/Thunderbird-for-Legacy-Windows/releases/tag/128.14.0-v3)** — *October 2, 2026* *(Minor update on October 3, 2026 - 64-bit only - Disabled updates)*<br>
  Added native standalone **64-bit (x64)** release of **Thunderbird 128.14.0 ESR (Nebula UI)** for **Windows 7 SP1** built from source:
  - Compiled directly from modified `comm-esr128` sources with no Extended Kernel required.
  - Full 64-bit memory addressing, native Aero Glass frame integration, and complete IMAP/POP3/HTML mail rendering.
  - Available in **Polish (`pl-PL`)** and **English (`en-US`)**.
- **[Thunderbird 128.14.0 (Windows 7 SP1 - 32-bit)](https://github.com/Rivelka/Thunderbird-for-Legacy-Windows/releases/tag/128.14.0-v2)** — *October 1, 2026*  
  Added standalone **32-bit (x86)** release of **Thunderbird 128.14.0 ESR (Nebula UI)** natively backported to **Windows 7 SP1** via source code modifications:
  - Built directly from modified `comm-esr128` sources without requiring an Extended Kernel.
  - Native Aero Glass frame and full IMAP/POP3/HTML mail rendering support.
  - Available in **Polish (`pl-PL`)** and **English (`en-US`)**.
- **[Thunderbird Daily 133.0a1 (Windows 8 / 8.1)](https://github.com/Rivelka/Thunderbird-for-Legacy-Windows/releases/tag/132.0.1-1)** — *September 28, 2026*  
  Added standalone release of **Thunderbird Daily 133.0a1 (2024-10-02 Build)** featuring **Nebula UI** for **Windows 8** and **Windows 8.1**:
  - Full support for both **32-bit (x86)** and **64-bit (x64)** architectures.
  - Available in **English (`en-US`)**.
- **[Thunderbird 132.0.1 (Windows 8 / 8.1)](https://github.com/Rivelka/Thunderbird-for-Legacy-Windows/releases/tag/132.0.1-1)** — *September 28, 2026*  
  Added official standalone release of **Thunderbird 132.0.1 (Nebula UI)** for **Windows 8** and **Windows 8.1**:
  - Full support for both **32-bit (x86)** and **64-bit (x64)** architectures.
  - Available in **Polish (`pl-PL`)** and **English (`en-US`)**.
- **[Thunderbird 128.14.0 v1 (32-bit)](https://github.com/Rivelka/Thunderbird-for-Legacy-Windows/releases/tag/128.14.0-v1)** — *September 25, 2026*  
  Added official **32-bit (x86)** standalone release of **Thunderbird 128.14.0 ESR (Nebula UI)** for **Windows 8** and **Windows 8.1** (PL & EN).
- **[Thunderbird 78.14.0, 88.0b3, 89.0a1, 90.0b3 & 91.0a1 (Windows Vista)](https://github.com/Rivelka/Thunderbird-for-Legacy-Windows/releases/tag/78.14.0-88.0b3-89.0a1)** — *Updated August 31, 2026*  
  - **Thunderbird 88.0b3:** Fully working text and UI font rendering (32-bit & 64-bit, PL & EN).
  - **Thunderbird 89.0a1 (2021-03-29 Build):** Fully working text and Proton UI font rendering (32-bit & 64-bit, EN).
  - **Thunderbird 78.14.0 ESR:** Stable release (32-bit & 64-bit, PL & EN).
  - **Experimental Builds (Font Rendering Glitch / Broken Font):**
    - *Thunderbird 89.0a1 (2021-04-07 Build)* — 32-bit (EN).
    - *Thunderbird 90.0b3* — 64-bit (PL & EN).
    - *Thunderbird 91.0a1 (2021-06-14 Build)* — 64-bit (EN).
- **[Thunderbird 116.0b7 & 117.0a1](https://github.com/Rivelka/Thunderbird-for-Legacy-Windows/releases/tag/116.0b7-117.0a1)** — *August 29, 2026*  
  Added support for **Windows 7 SP1** (both 32-bit and 64-bit releases in PL and EN).
- **[Thunderbird 128.14.0 v1 (64-bit)](https://github.com/Rivelka/Thunderbird-for-Legacy-Windows/releases/tag/128.14.0-1)** — *August 23, 2026*  
  Initial **128 ESR (Nebula UI)** release for Windows 8 / 8.1 (64-bit).

---

## 🚀 Installation & Usage

1. Download the archive or setup installer (`*_Setup.exe`) matching your OS, architecture, and language from the [Releases](https://github.com/Rivelka/Thunderbird-for-Legacy-Windows/releases) tab.
2. **For `*_Setup.exe` installers (e.g., `153.9.0-v1`):** Run the installer and follow the setup wizard.  
   **For archives:** Extract the archive using 7-Zip or WinRAR to your application directory (e.g., `C:\Program Files\Thunderbird`) and run `thunderbird.exe`.  
   *(For older builds such as `17.0.11`, `38.8.0`, and `52.9.1`, keep the client offline or avoid running the built-in updater, as enterprise update locks generally do not apply.)*

---

## 🗺️ Roadmap

- [x] Initial release of Thunderbird 128 ESR for Windows 8 / 8.1 (64-bit).
- [x] Release of Thunderbird 128 ESR for Windows 8 / 8.1 (32-bit).
- [x] Backport Thunderbird 128.14.0 ESR (32-bit) to Windows 7 SP1 via source-level modifications (`comm-esr128`, PL & EN).
- [x] Backport Thunderbird 128.14.0 ESR (64-bit) to Windows 7 SP1 via source-level modifications (`comm-esr128`, PL & EN).
- [x] Backport Thunderbird 128.14.0 ESR (32-bit) to Windows Vista SP2 via source-level modifications (`comm-esr128`, PL & EN) with working font rendering.
- [x] Backport Thunderbird 128.14.0 ESR (64-bit) to Windows Vista SP2 via source-level modifications (`comm-esr128`, PL & EN) with working font rendering.
- [x] Backport Thunderbird 140.17.0 ESR (32-bit, Eclipse UI) to Windows Vista SP2 (and newer) via source-level modifications (`comm-esr140`, PL & EN).
- [x] Backport Thunderbird 153.7.0 ESR (32-bit & 64-bit, Meadow UI) to Windows Vista SP2 (and newer) via source-level modifications (`comm-esr153`, PL & EN).
- [x] Backport Thunderbird 153.7.0 ESR (32-bit, Meadow UI) to Windows XP SP2/SP3, Windows XP Professional x64 SP1/SP2 (WOW64), and Windows Server 2003 SP1/SP2 via source-level modifications (`comm-esr153`, PL & EN, no One-Core-API).
- [x] Release experimental Thunderbird 153.9.0 ESR (32-bit, Meadow UI) setup installers (`en-US` & `pl-PL`) for Windows XP SP2+ and Windows Server 2003 SP1+ (no One-Core-API).
- [x] Year-end pre-release of Thunderbird / Earlybird 17.0.11 & 38.8.0 (32-bit, `en-US`) for Windows XP SP1 and Windows Server 2003 RTM (no One-Core-API).
- [x] Release of Thunderbird / Earlybird 52.9.1 (32-bit, `en-US`, v1) for Windows XP SP1 and Windows Server 2003 RTM (no One-Core-API).
- [x] Release of Thunderbird 132.0.1 for Windows 8 / 8.1 (32-bit and 64-bit, PL & EN).
- [x] Release of Thunderbird Daily 133.0a1 (2024-10-02) for Windows 8 / 8.1 (32-bit and 64-bit, EN).
- [x] Release of Thunderbird 116.0b7 & 117.0a1 for Windows 7 (32-bit and 64-bit).
- [x] Full release of Thunderbird 78.14.0 for Windows Vista SP2 (32-bit & 64-bit, PL & EN).
- [x] Full release of Thunderbird 88.0b3 for Windows Vista SP2 (32-bit & 64-bit, PL & EN).
- [x] Functional Proton UI release: Thunderbird 89.0a1 (2021-03-29) for Windows Vista SP2 (32-bit & 64-bit).
- [x] Bootstrapped execution of Thunderbird 90.0b3 and 91.0a1 on Windows Vista SP2.
- [ ] Complete runtime verification and stabilize Thunderbird 153.9.0 ESR (32-bit) across Windows XP SP2/SP3, XP x64 SP1/SP2, and Windows Server 2003 SP1/SP2.
- [ ] Test email account login / TLS connectivity in Earlybird 17.0.11, 38.8.0, and 52.9.1 on Windows XP SP1 and Windows Server 2003 RTM.
- [ ] Test and evaluate Thunderbird 128 & 140 ESR (32-bit) viability on Windows XP SP2/SP3 and Windows Server 2003 SP1/SP2.
- [ ] Native DWM/Aero frame and classic UI cleanup (`userChrome.css`).

---

## 📜 Disclaimer
This is an independent open-source community modification and is not affiliated with or endorsed by the Mozilla Foundation.
