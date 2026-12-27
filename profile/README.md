<div align="center">

# DevLabStudy

**Homelab • Narzędzia sieciowe • Aplikacje Windows / Android / Garmin • Poradniki**

[![Website](https://img.shields.io/badge/Strona-devlabstudy.ovh-0078D4?style=for-the-badge&logo=googlechrome&logoColor=white)](https://www.devlabstudy.ovh)
[![DevLab Networks](https://img.shields.io/badge/Networks-networks.devlabstudy.ovh-0284C7?style=for-the-badge&logo=cloudflare&logoColor=white)](https://networks.devlabstudy.ovh)
[![YouTube](https://img.shields.io/badge/YouTube-DevLabStudy-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@DevLabStudy)
[![GitHub Org](https://img.shields.io/badge/GitHub-DevLabStudy-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/DevLabStudy)

</div>

---

## O DevLabStudy

Tworzymy praktyczne narzędzia dla środowisk **homelab**, administracji siecią oraz codziennej pracy na desktopie i urządzeniach mobilnych. Oprócz otwartego oprogramowania publikujemy materiały techniczne, testy sprzętu, gotowe konfiguracje i poradniki sieciowe — wszystko weryfikowane bezpośrednio na naszym własnym, wieloszafowym środowisku laboratoryjnym.

- **Aplikacje desktopowe i mobilne** — monitoring homelabu, diagnostyka sieci, sterowanie kontenerami Docker, Wake-on-LAN i parowanie QR przez lokalne HTTPS API z weryfikacją fingerprintu TLS.
- **Sieci i infrastruktura** — narzędzia i gotowe konfiguracje pod Linuxa, Proxmox VE, MikroTik RouterOS, Cisco IOS i OpenWrt.
- **Dodatki Garmin** — autorskie tarcze i aplikacje na zegarki.
- **Poradniki i testy** — dokumentacja wdrożeń, testy obciążeniowe PC, benchmarki routerów i artykuły na [www.devlabstudy.ovh](https://www.devlabstudy.ovh) oraz [networks.devlabstudy.ovh](https://networks.devlabstudy.ovh).

---

## Najnowsze wydania (Pobierz)

| Aplikacja | Platforma | Najnowsza wersja | Opis |
| :--- | :---: | :---: | :--- |
| **Homelab Control Center** | Windows x64 | [![Release](https://img.shields.io/github/v/release/DevLabStudy/HomelabControlCenter?style=flat-square&label=Pobierz)]([https://github.com/DevLabStudy/HomelabControlCenter/releases/latest](https://github.com/DevLabStudy/HomelabControlCenter/releases/latest)) | Instalator Inno Setup, monitoring ping/latencji, tray, SSH, Docker, HTTPS API + QR |
| **HCC Mobile** | Android (APK) | [![Release](https://img.shields.io/github/v/release/DevLabStudy/HomelabControlCenterMobile?include_prereleases&style=flat-square&label=Pobierz)](https://github.com/DevLabStudy/HomelabControlCenterMobile/releases/latest) | Klient mobilny z parowaniem QR, weryfikacją TLS i podglądem hostów/usług |
| **DevLab Network Toolkit** | Android (APK) | [![Release](https://img.shields.io/github/v/release/DevLabStudy/DevLabNetworkToolkit?style=flat-square&label=Pobierz)](https://github.com/DevLabStudy/DevLabNetworkToolkit/releases/latest) | Zestaw narzędzi do szybkiej diagnostyki sieciowej (skaner LAN, traceroute, HTTP) |

---

## Główne projekty

| Projekt | Kategoria | Opis |
| :--- | :--- | :--- |
| [**HomelabControlCenter**](https://github.com/DevLabStudy/HomelabControlCenter) | Windows / .NET | Centrum zarządzania i monitoringu homelabu z lokalnym API i instalatorem x64 |
| [**HomelabControlCenterMobile**](https://github.com/DevLabStudy/HomelabControlCenterMobile) | Android / Kotlin | Aplikacja mobilna połączona z HCC (TLS fingerprint, EncryptedSharedPreferences, auto-refresh) |
| [**DevLabNetworkToolkit**](https://github.com/DevLabStudy/DevLabNetworkToolkit) | Android / Sieci | Praktyczny zestaw narzędzi diagnostycznych dla sieci lokalnych |
| [**orbit**](https://github.com/DevLabStudy/orbit) | Infrastruktura | Projekt narzędziowy rozwijany w ramach ekosystemu DevLabStudy |
| [**DevLabOS Vanguard**](https://github.com/DevLabStudy/devlabos-vanguard) | Systemy | Dystrybucja laboratoryjna oparta na Debianie 12 |
| [**dinstall CLI**](https://github.com/DevLabStudy/dinstall-cli) | Linux / CLI | Wielodystrybucyjny instalator pakietów i środowisk |
| [**DiskScript**](https://github.com/DevLabStudy/DiskScript) | Narzędzia | Narzędzie do pracy i automatyzacji operacji na dyskach |
| [**pulse-lang**](https://github.com/DevLabStudy/pulse-lang) | Język / DSL | Własny język dziedzinowy do sortowania i porządkowania plików |

---

## Ekosystem WWW

| Serwis | Adres | Zawartość |
| :--- | :--- | :--- |
| **DevLabStudy** | [www.devlabstudy.ovh](https://www.devlabstudy.ovh) | Główny portal, interaktywna galeria szaf homelab, raporty z testów PC i baza wiedzy |
| **DevLab Networks** | [networks.devlabstudy.ovh](https://networks.devlabstudy.ovh) | Baza routerów i switchy, pełna topologia sieci, kalkulatory IPv4/VLSM/PoE, konfigi MikroTik/Cisco oraz kompendium i quiz INF.02 |

---

## Architektura referencyjna (Homelab)

Wszystkie nasze aplikacje, skrypty i poradniki sieciowe testujemy na żywej infrastrukturze **10" + 19"** pracującej na łączu światłowodowym **1000/100 Mb/s**.

```mermaid
flowchart TD
    ISP["Router ISP / Wejście sieci"] --> SW_MAIN["Switch główny"]

    %% Gałąź brata
    SW_MAIN --> BRAT["Router brata<br/>TP-Link Archer C6 v4"]

    %% Gałąź główna - hEX gr3
    SW_MAIN --> GR3["MikroTik hEX gr3 (RB750Gr3)"]
    GR3 --> LAN_BIG["Duży switch Lanberg"]
    GR3 --> LS1005G["TP-Link LS1005G"]
    GR3 --> SW8_WALL["Switch 8-port (szafka wisząca)"]

    %% Wpięte do switcha w szafce wiszącej
    SW8_WALL --> S520_1["Fujitsu Futro S520 #1"]
    SW8_WALL --> S520_2["Fujitsu Futro S520 #2"]
    SW8_WALL --> AX20["TP-Link Archer AX20"]

    %% Gałąź 1: Switch 8-port z dużego Lanberga
    LAN_BIG --> SW8_1["Switch 8-port"]
    SW8_1 --> NUC["Intel NUC (pve)"]
    SW8_1 --> TC["Lenovo ThinkCentre"]

    %% Urządzenia bezpośrednio w dużym Lanbergu
    LAN_BIG --> HP["HP (serwis)"]
    LAN_BIG --> S720["Fujitsu Futro S720"]
    LAN_BIG --> DELL["Dell Vostro SFF"]
    LAN_BIG --> PRINTER["Drukarka"]
    LAN_BIG --> LAN_PC["Lanberg przy PC"]
    LAN_PC --> PC["Mój PC"]

    %% Gałąź 2: Lab sieciowy (951G-2HnD wpięty w główny switch)
    SW_MAIN --> RB951["MikroTik RB951G-2HnD"]
    RB951 --> DES1["D-Link DES-1210-28 #1"]
    RB951 --> DES2["D-Link DES-1210-28 #2"]
    RB951 -.->|"kabel pociągnięty (nie wpięty)"| PC

    DES1 <-->|"Link między switchami"| DES2

    DES1 -->|"1GbE"| C2960["Cisco Catalyst 2960"]
    DES2 -->|"1GbE"| C2960

    DES1 -->|"Port 1GbE"| DGS["D-Link DGS-1100-16"]

    C2960 --> HAP1["MikroTik hAP lite #1"]
    C2960 --> HAP2["MikroTik hAP lite #2"]
    C2960 --> C882["Cisco 882 Advanced"]
