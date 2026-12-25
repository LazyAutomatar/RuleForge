<img src="assets/app.png" alt="RuleForge" width="80">

# RuleForge · Firewall Policy Studio

Compile bulk firewall policy spreadsheets or existing configurations into dependency-ordered **FortiOS CLI** (`.conf`) or **Palo Alto Networks PAN-OS** (`.set`) scripts completely offline. Validate addresses, services, NAT translations, and shadowed rules before deployment, then export candidate configurations and audit reports for peer review.

[![Version](https://img.shields.io/badge/version-1.2.0-0078D4.svg)](CHANGELOG.md)
[![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-555555.svg)](#download)
[![Runtime](https://img.shields.io/badge/.NET-8.0-512BD4.svg)](https://dotnet.microsoft.com/)
[![License](https://img.shields.io/badge/license-Freeware%20EULA-brightgreen.svg)](LICENSE.md)
[![Developer](https://img.shields.io/badge/developer-Yash%20Nalawde-blue.svg)](#support-and-license)

---

[Download](#download) · [Quickstart](#desktop-walkthrough) · [CSV Contracts](#csv-data-contracts) · [CLI Output](#read-the-output) · [Command-Line Tool](#command-line-interface-cli) · [Updates](#updates) · [Changelog](CHANGELOG.md) · [Support](#support-and-license)

<a id="screenshots"></a>

![RuleForge Inputs with the Policies editor open, a sample CSV loaded, and the target zone fields above the editor](docs/screenshots/workspace.png)

*RuleForge Inputs workspace with synthetic sample policies loaded. Choose **Load sample CSVs** to explore a populated workspace, or import your own tables across Policies, Addresses, Services, and Virtual IPs.*

<details>
<summary>Dark and light theme gallery</summary>

| View | Dark | Light |
| :--- | :--- | :--- |
| **Inputs** | ![Inputs workspace in dark theme](assets/screenshots/main-dark.png) | ![Inputs workspace in light theme](assets/screenshots/main-light.png) |
| **Review** | ![Compilation review in dark theme](assets/screenshots/review-dark.png) | ![Compilation review in light theme](assets/screenshots/review-light.png) |
| **Settings** | ![Settings with theme and scale options in dark theme](assets/screenshots/settings-dark.png) | ![Settings with theme and scale options in light theme](assets/screenshots/settings-light.png) |
| **About** | ![About page with the updater card in dark theme](assets/screenshots/about-dark.png) | ![About page with the updater card in light theme](assets/screenshots/about-light.png) |

</details>

<a id="changelog"></a>

> [!NOTE]
> **What's New in v1.2.0**
> - **Tidier window:** the menu button sits in the title bar, and the Palo Alto fields stay together on one row at the default window size.
> - **Linux without root:** `./install.sh` installs for your own user, updates that copy later and never touches your settings. If 1.1.0 is installed with `sudo`, see [Install on Linux](#install-on-linux) first.
> - **Secrets in comments:** config import now also masks forms such as `passphrase=...`, `pre-shared-key: ...` and `api_key=...`, which 1.1.0 left readable.
>
> **v1.1.0**
> - **No silent wrong rules:** an imported FortiOS deny stays deny, PAN-OS output only references objects that exist, and source NAT uses the interface you set (new **SNAT interface** field).
> - **Stricter checks:** redefined built-ins (`all`, `HTTPS`), negative ports and undefined names with spaces are errors; host bits, inherited protocols and shadowing by any rules are flagged.
> - **Command-line parity:** every table option is read, and a failed compile never leaves a stale output file.
> - **Safer updates:** size and hash checked again before the installer runs, and downloads can be cancelled.
>
> **v1.0.1**
> - **Safer output:** `ICMP 8`, `GRE 47`, a blank Action and bad ports inside service groups are now errors. They used to compile to the wrong rule.
> - **Better config import:** every port range is kept, named PAN-OS port forwards keep their port, and a multi-line comment no longer cuts a policy short.
> - **Steadier layout:** About and Reference fill the window like the other pages.
>
> **v0.4.0**
> - **More spreadsheet styles:** Excel "Unicode Text", semicolon and tab files, and cells pasted straight from Excel. Header names ignore case and spacing, and unknown columns get a "did you mean" hint.
> - **Zones your way:** Several zones per rule, an **Other zones** mapping (`DMZ=port3; GUEST=port4`) and IPv6 policies on FortiOS.
> - **No more silent mistakes:** Empty IDs, duplicate names, shifted rows and mixed IPv4/IPv6 are errors that name the row, column and value. Double-click one in **Review** to jump to it.
> - **Smoother workflow:** Drag and drop files, a prompt before replacing your tables, remembered settings, and notes on anything a config backup could not import.
> - **New home:** The repository is now [LazyAutomatar/RuleForge](https://github.com/LazyAutomatar/RuleForge).
> - [View complete changes in the Changelog](CHANGELOG.md)

---

## Feature guide

| If you want to… | Open this part of the app | What to look for |
| :--- | :--- | :--- |
| Compile policies, objects, services, or VIPs | **Inputs** | [CSV data contracts](#csv-data-contracts), **Workspace…** template exports, and drag and drop of CSV or `.conf`/`.set` files anywhere on the window |
| Reverse-import an existing firewall script | **Toolbar → Import CLI…** | Converts FortiOS `.conf` or PAN-OS `.set` files into editable CSV tables; passwords, pre-shared keys and tokens found in comments are masked as `[REDACTED]` |
| Resolve errors and inspect compiled objects | **Review** | Diagnostics, **Edit source** row jump, **Export audit CSV…**, and **Compiled objects and VIPs** |
| Inspect, search, and save generated CLI | **CLI output** | <kbd>Ctrl</kbd>+<kbd>F</kbd> search, **Copy CLI**, and **Export .conf…** / **Export .set…** |
| Configure bare ports, reverse IDs, theme, or scale | **Settings** | Bare-port protocol strategy, `_REV` numeric allocation, 3-way theme, and DPI scale |
| Check CSV column rules and syntax examples | **Reference** | Required/optional column matrix, encodings and separators, IPv6, and severity rules |
| Verify version, changelog, and updates | **About** | Inline updater, release history, logs folder, and support links |

---

<a id="download"></a>

## Download

Choose the package for your workstation. Every package bundles the .NET 8 runtime, so nothing else needs to be installed.

| Platform | Architecture | Package | How to Start |
| :--- | :--- | :--- | :--- |
| **Windows** | x64 (Installer) | [`RuleForge_Setup.exe`](https://github.com/LazyAutomatar/RuleForge/releases/latest/download/RuleForge_Setup.exe) | Run the setup wizard; launches from Start menu or Desktop shortcut. |
| **Windows** | x64 (Portable) | [`RuleForge-win-x64.zip`](https://github.com/LazyAutomatar/RuleForge/releases/latest/download/RuleForge-win-x64.zip) | Extract the complete ZIP to a folder and run `RuleForge.exe` (CLI included as `RuleForge.Cli.exe`). |
| **macOS** | Apple Silicon (M1 and later) | [`RuleForge-osx-arm64.zip`](https://github.com/LazyAutomatar/RuleForge/releases/latest/download/RuleForge-osx-arm64.zip) | Drag `RuleForge.app` into Applications, then follow *How to install on macOS.txt* in the ZIP (the app is not notarised, so the first launch needs one Terminal command). |
| **macOS** | Intel | [`RuleForge-osx-x64.zip`](https://github.com/LazyAutomatar/RuleForge/releases/latest/download/RuleForge-osx-x64.zip) | Same as Apple Silicon. |
| **Linux** | x64 | [`RuleForge-linux-x64.tar.gz`](https://github.com/LazyAutomatar/RuleForge/releases/latest/download/RuleForge-linux-x64.tar.gz) | Extract, then run `./RuleForge` in place, or `./install.sh` (no `sudo`) for a menu entry plus the `ruleforge` and `ruleforge-cli` commands. |
| **Linux** | ARM64 | [`RuleForge-linux-arm64.tar.gz`](https://github.com/LazyAutomatar/RuleForge/releases/latest/download/RuleForge-linux-arm64.tar.gz) | Same as Linux x64. |

By downloading or using RuleForge you agree to its [terms](EULA.txt).

[View all available release packages and checksums](https://github.com/LazyAutomatar/RuleForge/releases)

### Install on Linux

1. Download `RuleForge-linux-x64.tar.gz` from the releases page (`RuleForge-linux-arm64.tar.gz` on ARM64, and use that name below).
2. Extract the archive and run the installer (no `sudo` required):
   ```bash
   tar -xzf RuleForge-linux-x64.tar.gz
   cd RuleForge
   ./install.sh
   ```
3. Start the desktop app with `ruleforge` (or `~/.local/bin/ruleforge` if `~/.local/bin` is not in your `PATH`), or from your applications menu. The CLI tool is installed as `ruleforge-cli`.
4. To update, extract the newer archive and run `./install.sh` again; your saved settings remain untouched.
5. To uninstall without removing your saved data, run `~/.local/share/ruleforge-app/uninstall.sh` (or `./uninstall.sh` from the extracted folder).

To install for every user, run `sudo ./install.sh`, and `sudo ./uninstall.sh` to remove it. Version 1.1.0 and older were always installed this way: update that copy with `sudo ./install.sh`, or remove it with `sudo ./uninstall.sh` before installing for your own user.

### System requirements

| Requirement | Minimum |
| :--- | :--- |
| Operating system | Windows 10 (1809) or Windows 11, x64. macOS 10.15 or later (Apple Silicon or Intel). A 64-bit Linux desktop (x64 or ARM64) with X11 or XWayland |
| Runtime | None. The .NET 8 runtime is bundled in every package |
| Memory and disk | 4 GB RAM, about 200 MB free disk space |
| Display | 1366 × 768 or larger. The layout adapts to smaller windows and high-DPI screens automatically |
| Network | Not required to compile. Internet access to `github.com` is used only for the optional update check |
| Privileges | Standard user. Setup installs per-user by default and offers an all-users option |

> [!TIP]
> - **Appearance & High-DPI Scaling:** Switch between Dark, Light, and System Default themes from the title bar or **Settings → Theme**. Use <kbd>Ctrl</kbd>+<kbd>+</kbd> / <kbd>-</kbd> / <kbd>0</kbd> or the title-bar zoom pill to scale the interface.
> - **Checksum Verification:** Verify any downloaded installer against the `sha256` field in [`update_manifest.json`](https://github.com/LazyAutomatar/RuleForge/releases/latest/download/update_manifest.json) using `Get-FileHash .\RuleForge_Setup.exe -Algorithm SHA256`. Every package is also listed in [`checksums.sha256`](https://github.com/LazyAutomatar/RuleForge/releases/latest/download/checksums.sha256); on macOS or Linux run `shasum -a 256 <file>` or `sha256sum <file>`.
> - **Offline Guarantee:** RuleForge never connects to live firewall devices and transmits zero rule or address data.

---

<a id="workspace-tour"></a>
<a id="compile-your-first-five-policies"></a>

## Desktop walkthrough

```text
  ┌─────────────────────────┐      ┌─────────────────────────┐      ┌─────────────────────────┐
  │ 1. Ingest CSVs / CLI    │ ───► │ 2. Validate & Resolve   │ ───► │ 3. Export Candidate     │
  │ Policies, Addr, Svc, VIP│      │ De-dup, Cycles, Shadow  │      │ .conf / .set & Audit CSV│
  └─────────────────────────┘      └─────────────────────────┘      └─────────────────────────┘
```

Use **Load sample CSVs** in a fresh workspace to follow this walkthrough using synthetic firewall data.

### 1. Choose the target and check the policy

In **Inputs**, select **Fortinet FortiOS**. Set **LAN zone** (`IT LAN`) and **WAN zone** (`WAN Zone`) to match the target device interfaces. In **Policies**, locate row `10` (`Standard_Outbound`):

```csv
10,Standard_Outbound,LAN,WAN,10.0.0.0/8,0.0.0.0/0,"TCP_80, TCP_443, UDP_53",accept,Standard internet access,,,,,enable
```

Use **Export template…** in any editor (or **Workspace…** in the toolbar) to generate example or header-only CSV files.

### 2. Supply addresses, services, and virtual IPs

Each input tab is optional—compile standalone address objects, address groups, custom services, VIPs, or full suites independently.

<details>
<summary><b>View Addresses, Services, and Virtual IPs editors</b></summary>

- **Addresses:** Defines named address groups (`Grp_Internal_Servers`) or explicit address objects; the CSV header determines the schema automatically.
![Addresses editor showing the three sample groups and their member lists](docs/screenshots/input-addresses.png)

- **Services:** Defines custom TCP/UDP ports (`App_Admin_8443`, `Voice_RTP`) or service groups (`SG_Web_Standard`).
![Services editor showing the names, protocols and ports of four custom services](docs/screenshots/input-services.png)

- **Virtual IPs:** Defines static 1:1 NAT (`VIP_Mail_Gateway`) or port-forwarding mappings (`VIP_Public_Web`: `203.0.113.10:443` → `10.1.1.10:8443`).
![Virtual IPs editor showing the web port-forward and the static mail gateway mapping](docs/screenshots/input-vips.png)

</details>

### 3. Confirm compiler parameters

Open **Settings** to review bare-port protocol expansion (`Both TCP and UDP`, `TCP only`, `UDP only`, or `Reject`), `_REV` numeric ID allocation, theme mode, and display scaling.

<details>
<summary><b>View Settings parameters screen</b></summary>

![Settings showing both TCP and UDP selected for bare ports and numeric reverse ID assignment enabled](docs/screenshots/parameters.png)

</details>

### 4. Compile and resolve row errors

Press <kbd>Ctrl</kbd>+<kbd>Enter</kbd> or click **Compile configuration** to open **Review**. If a row contains an invalid port, octet, CIDR prefix, or cyclic group reference, the **Errors** filter pinpoints the exact CSV row and **Edit source** jumps directly back to the offending line.

<details>
<summary><b>View error filtering and Edit source row selection</b></summary>

![Review filtered to Errors, showing the invalid TCP_99999 service at Policies row 2](docs/screenshots/review-error.png)

![Policies editor with the Standard_Outbound source row selected after following the diagnostic](docs/screenshots/edit-error-row.png)

</details>

### 5. Inspect diagnostics, compiled policies, and objects

In **Review**, inspect pre-flight diagnostics (including duplicate, shadowed, permissive-rule, and external-reference warnings), switch to **Compiled policies**, or filter **Compiled objects and VIPs** by name or IP. The desktop sample produces **5 policies, 21 addresses, 3 address groups, 12 services, 0 service groups, and 2 VIPs**.

<details>
<summary><b>View Diagnostics, Compiled Policies Table, and Compiled Objects &amp; VIPs</b></summary>

![Successful sample review with object counts and the remaining target-review warning](docs/screenshots/diagnostics.png)

![Compiled policies table showing Standard_Outbound and UTM_Strict with their zones, services and NAT or profile settings](docs/screenshots/compiled-policies.png)

![Objects inspector filtered to VIP_Public_Web and showing its TCP port-forward translation](docs/screenshots/compiled-vip.png)

</details>

### 6. Search CLI output and export deliverables

Click **View CLI output →** (or **CLI output** in the navigation pane), press <kbd>Ctrl</kbd>+<kbd>F</kbd> to locate any rule or object, and export the candidate configuration or peer-review diagnostics.

<details>
<summary><b>View FortiOS and PAN-OS Panorama CLI output</b></summary>

![CLI output with Standard_Outbound selected and the Copy CLI and Export .conf controls visible](docs/screenshots/find-policy.png)

![PAN-OS CLI output with Branch_HQ selected and a device-group pre-rulebase command found](docs/screenshots/panorama-output.png)

</details>

| Deliverable | Where to generate it | Contents |
| :--- | :--- | :--- |
| **FortiOS Candidate** | **CLI output → Export .conf…** | `firewall_rules_compiled.conf` in dependency order (`address` → `address6` → `addrgrp` → `vip` → `service custom` → `service group` → `policy`). |
| **PAN-OS Candidate** | Select **Palo Alto Networks**, compile, **Export .set…** | `paloalto_rules_compiled.set` scoped standalone, `shared`, or to a named **Panorama DG**. |
| **Diagnostics Audit CSV** | **Review → Export audit CSV…** | `ruleforge_diagnostics_audit.csv` containing all error and warning findings for change-control review. |

---

## CSV data contracts

RuleForge decodes UTF-8 (with or without BOM), UTF-16 (Excel "Unicode Text") and Windows-1252 files, detects comma, semicolon or tab separators from the header row, and accepts cells pasted straight from Excel. Header names ignore letter case, spaces and underscores. Inside a cell, several values can be separated by commas, semicolons, ampersands or line breaks (quote the cell), and repeated entries are deduplicated. `Source_Zone` and `Destination_Zone` accept several zones; `LAN` and `WAN` map to the **LAN Zone** and **WAN Zone** boxes, and any other name can be mapped in **Other zones**.

| Input | Desktop editor | CSV columns |
| :--- | :--- | :--- |
| **Security policies** | Policies | `Policy_ID,Name,Source_Zone,Destination_Zone,Source_IP,Destination_IP,Service,Action,Description` *(optional: `Web_Filter,IPS_Sensor,App_Control,SSL_Inspection,SNAT`)* |
| **Address objects** | Addresses | `Name,Value,Description` |
| **Address groups** | Addresses | `Group_Name,Members,Description` |
| **Custom services** | Services | `Service_Name,Protocol,Port,Description` |
| **Service groups** | Services | `Group_Name,Members,Description` |
| **Virtual IPs / DNAT** | Virtual IPs | `VIP_Name,External_IP,Mapped_IP,Protocol,External_Port,Mapped_Port,Interface,Description` |

### Address and group naming conventions

| Source value | Generated name or reference |
| :--- | :--- |
| `10.1.1.1` or `10.1.1.1/32` | `10.1.1.1_H` |
| `10.1.1.0/24` | `10.1.1.0_N24` |
| `10.1.1.1-45` | `Range_10.1.1.1-10.1.1.45` |
| `s1-eu.example.com` | `FQDN_s1-eu.example.com` |
| `*.example.com` | `FQDN_*.example.com` (wildcard retained) |
| `2001:db8::1` / `2001:db8::/48` | `2001:db8::1_H6` / `2001:db8::_N48` (`config firewall address6` on FortiOS) |
| `Grp_Internal_Servers`, `SG_Web` | Preserved as object/group reference |

<details>
<summary><b>View in-app Reference schema screen</b></summary>

![Reference page showing CSV ingestion rules and the policy schema with column requirements](docs/screenshots/rules.png)

</details>

---

## Read the output

For **Standard_Outbound**, RuleForge emits objects before the rules that reference them:

```text
    edit 10
        set name "Standard_Outbound"
        set srcintf "IT LAN"
        set dstintf "WAN Zone"
        set srcaddr "10.0.0.0_N8"
        set dstaddr "0.0.0.0_N0"
        set action accept
        set nat enable
        set schedule "always"
        set service "TCP_80" "TCP_443" "UDP_53"
        set logtraffic all
        set comments "Standard internet access"
    next
```

For **Palo Alto Networks**, the equivalent standalone output maps `0.0.0.0/0` to `any` and synthesizes a matching NAT rule when SNAT is enabled:

```text
set rulebase security rules "Standard_Outbound" from [ "IT LAN" ]
set rulebase security rules "Standard_Outbound" to [ "WAN Zone" ]
set rulebase security rules "Standard_Outbound" source [ "10.0.0.0_N8" ]
set rulebase security rules "Standard_Outbound" destination [ any ]
set rulebase security rules "Standard_Outbound" service [ "TCP_80" "TCP_443" "UDP_53" ]
```

---

## Command-line interface (CLI)

The portable ZIP and installer include `RuleForge.Cli.exe` for automated validation, batch compilation, template generation, and CLI reverse import:

```powershell
# Validate sample CSVs and save diagnostics
RuleForge.Cli.exe validate examples\policies.csv --groups examples\address-groups.csv --report audit.csv

# Compile for FortiOS
RuleForge.Cli.exe compile examples\policies.csv sample.conf --groups examples\address-groups.csv

# Compile for a Panorama device group
RuleForge.Cli.exe compile examples\policies.csv sample.set --groups examples\address-groups.csv --platform PaloAlto --device-group Branch_HQ

# Reverse-import an existing firewall script into CSV tables
RuleForge.Cli.exe import-cli sample.conf imported

# Export all CSV starter templates
RuleForge.Cli.exe templates starter-csv
```

| Option | Accepted value or default |
| :--- | :--- |
| `--platform`, `-p` | `FortiOS` (default) or `PaloAlto` |
| `--device-group`, `-dg` | Device-group name, `shared`, or empty for standalone |
| `--snat-interface` | PAN-OS egress interface for source NAT rules, for example `ethernet1/1` |
| `--groups`, `--services`, `--vips` | Paths to optional CSV inputs |
| `--policies` | Policy CSV when positional input is another table |
| `--lan`, `--wan` | Zone aliases (default `IT LAN` and `WAN Zone`) |
| `--zone-map` | Other zone names, for example `"DMZ=port3;GUEST=port4"` |
| `--bare-ports` | `Both` (default), `Tcp`, `Udp`, or `Reject` |
| `--reverse-ids` | `assign` (default) or `reject` |
| `--report` | Destination path for diagnostics audit CSV |

Exit codes: `0` on success (including warnings), `1` on validation or file error, `2` on invalid command syntax.

---

<a id="updates"></a>

## Review changes before upgrading

Open **About → Release history** to read installed release notes offline. RuleForge also checks for a newer release a few seconds after startup; when one exists, an **Update** pill appears in the title bar. Select it, or choose **Check for updates** on the About page, to read the release notes first. **Review update** opens a confirmation step, and **Download and install update** downloads the installer from the official GitHub release, verifies its SHA-256 digest and Windows executable header, then closes RuleForge and upgrades it silently before relaunching. Nothing is downloaded or installed until you confirm, and **Cancel download** stops a download in progress. On macOS and Linux the app shows the same notice and release notes, and you download the new package from the release page.

The check uses a single small manifest file, so it works behind most proxies and never sends your CSVs, configuration, or diagnostics anywhere. On an air-gapped workstation the check fails quietly and the app keeps working.

---

<a id="target-review--safety-notice"></a>
<a id="support-and-license"></a>

## Target review, support, and license

> [!IMPORTANT]
> Always compare generated IDs, object names, NAT translations, and rule order against your live firewall or Panorama configuration before deploying. When reusing an existing FortiOS policy ID, blank SNAT or security-profile cells omit those commands, so existing settings on that policy ID can persist on the appliance.

**RuleForge** is closed-source freeware created and maintained by **Yash Nalawde**. Personal and commercial use and unmodified binary redistribution are permitted under the [License](LICENSE.md) and [EULA](EULA.txt).

- **Bug Reports & Feature Requests:** Include the RuleForge version, OS, target platform, sanitized CSV row, diagnostic message, and expected CLI snippet on [GitHub Issues](https://github.com/LazyAutomatar/RuleForge/issues).
- **Repository:** [LazyAutomatar/RuleForge](https://github.com/LazyAutomatar/RuleForge)
- **Support the Project:** [Buy Me a Coffee](https://buymeacoffee.com/yashn0303)

> [!TIP]
> **Want to contribute or access the source code?** Connect with Yash on [LinkedIn](https://www.linkedin.com/in/yash-nalawde) to request repository access or collaborator authorization.

[License agreement](EULA.txt) · [License summary](LICENSE.md) · [Third-party notices](THIRD-PARTY-NOTICES.txt) · [Changelog](CHANGELOG.md) · [LinkedIn](https://www.linkedin.com/in/yash-nalawde) · [Buy Me a Coffee](https://buymeacoffee.com/yashn0303)

*FortiGate and FortiOS are trademarks of Fortinet, Inc. Palo Alto Networks and PAN-OS are trademarks of Palo Alto Networks, Inc. RuleForge is an independent project.*
