<div align="center">

# DevLabStudy

**Homelab • Narzędzia sieciowe • Aplikacje Windows / Android / Garmin • Poradniki**

[![Website](https://img.shields.io/badge/Strona-devlabstudy.ovh-0078D4?style=for-the-badge&logo=googlechrome&logoColor=white)](https://www.devlabstudy.ovh)
[![DevLab Networks](https://img.shields.io/badge/Networks-networks.devlabstudy.ovh-0284C7?style=for-the-badge&logo=cloudflare&logoColor=white)](https://networks.devlabstudy.ovh)
[![YouTube](https://img.shields.io/badge/YouTube-DevLabStudy-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.devlabstudy.ovh)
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
| **Homelab Control Center** | Windows x64 | [![Release](https://img.shields.io/github/v/release/DevLabStudy/HomelabControlCenter?style=flat-square&label=Pobierz)](https://github.com/DevLabStudy/HomelabControlCenter/releases/latest) | Instalator Inno Setup, monitoring ping/latencji, tray, SSH, Docker, HTTPS API + QR |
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
| **DevLab Networks** | [networks.devlabstudy.ovh](https://networks.devlabstudy.ovh) | Testy routerów i switchy, gotowe konfiguracje MikroTik/Cisco, binarny kalkulator IPv4/CIDR i ściągawka portów |

---

## Architektura referencyjna (Homelab)

Wszystkie nasze aplikacje, skrypty i poradniki sieciowe testujemy na żywej infrastrukturze **10" + 19"** pracującej na łączu światłowodowym **1000/100 Mb/s**.

```mermaid
graph TD
    ISP["Światłowód 1000/100 Mb/s"] --> Router["MikroTik hEX gr3 (RB750Gr3)"]
    Router --> Switch["Lanberg RSGE-24P-2GE-2S-250 (24x PoE+)"]

    Switch --> AP["TP-Link Archer C6 v4 (Access Point)"]
    Switch --> Cisco["Lab Cisco (Catalyst 2960C + Cisco 881)"]

    subgraph "Redundantny DNS i VPN (Szafa 10 cali)"
        DNS1["Fujitsu Futro S520 #1 (Pi-hole + Unbound + Twingate)"]
        DNS2["Fujitsu Futro S520 #2 (Pi-hole + Unbound + Twingate)"]
    end

    Switch --> DNS1
    Switch --> DNS2

    subgraph "Klaster Proxmox VE 9.1.1"
        PVE["pve (Intel NUC i5-5250U, 16GB)"]
        LEN["lenovo (ThinkCentre)"]
        DELL["dell (Dell Vostro SFF, Jellyfin)"]
        HP["HP (Węzeł serwisowy)"]
        QD["Fujitsu Futro (Proxmox QDevice)"]
    end

    Switch --> PVE
    Switch --> LEN
    Switch --> DELL
    Switch --> HP
    Switch --> QD
