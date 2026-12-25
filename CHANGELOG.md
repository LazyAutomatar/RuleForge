# Changelog

All notable changes to **RuleForge · Firewall Policy Studio** are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [1.2.0] - 2026-12-25

Installing this update means you agree to the new terms: https://github.com/LazyAutomatar/RuleForge/blob/main/EULA.txt

A tidier window and a simpler Linux install. The same tables compile to the same output as in 1.1.0.

### Fixed

- Config import: secrets in comments written as `pre-shared-key: ...`, `passphrase=...`, `api_key=...` or `db_password=...` stayed readable in the tables and the output. They are now masked as `[REDACTED]`, like the other forms.

### Changed

- New logo in the program, the menu entry and the installer.
- The menu button moved into the title bar. Pages no longer leave an empty strip beside it, also in a small window.
- With **Palo Alto Networks** selected, **Panorama DG** and **SNAT interface** stay on one row at the default window size.
- Linux: `./install.sh` installs for your own user under `~/.local` and no longer needs `sudo`. Run it from a newer package to update. `sudo ./install.sh` still installs for every user.
- Linux: `./uninstall.sh` removes the app and keeps your settings.

### Upgrade note

- Linux: a copy that 1.1.0 or older installed with `sudo` stays in `/opt/ruleforge`. Either update it with `sudo ./install.sh`, or remove it with `sudo ./uninstall.sh` from the new package before you install for your own user.

---

## [1.1.0] - 2026-12-15

A review release: config import, PAN-OS output and the command-line tool no longer produce wrong rules without a word.

### Fixed

- Config import: a FortiOS deny policy without a `set action` line (FortiOS leaves the default out of backups) was imported as accept. It is now deny.
- Config import: a FortiOS service that limits source ports, a PAN-OS rule with several applications, and a PAN-OS source NAT rule that matches no security rule by name are now noted instead of silently narrowed or dropped. A PAN-OS service with several ports is imported as a service group.
- PAN-OS: HTTP and HTTPS compile to `service-http` and `service-https`; SSH and DNS become custom services. PING compiles to the `ping` application. Output never references a FortiOS-only service name.
- PAN-OS: a policy that targets a VIP gets an address object for the VIP's public IP, so the rule commits.
- PAN-OS: source NAT uses the interface you set (new **SNAT interface** field, or `--snat-interface`). Without one it warns and writes an obvious placeholder instead of the invalid `interface any`.
- PAN-OS: names longer than 63 characters or with characters PAN-OS rejects are errors (your names) or are shortened consistently (generated names). Wildcard FQDN objects are errors. The `any` zone is written as the keyword.
- A Source or Destination list that includes any (`10.0.0.6, 0.0.0.0/0`) compiles to any, with a warning naming the redundant entries.
- Objects named like firewall built-ins (`all`, `HTTPS`, `SSH`...) with a non-standard value are errors, because they would redefine the firewall's own object.
- Service-group members resolve to named custom services (`App-8080`) instead of being read as ports.
- A name with spaces (`Web Server`) is matched as written; an undefined name with spaces is an error instead of a silent reference.
- An address and a VIP with the same name, a groups row without a name, and a negative port (`TCP_-5`) are errors.
- New warnings: host bits in a subnet (`10.0.0.5/24`), a bare port that inherits the protocol before it (`UDP_53, 443`), a trailing `/` read as a host, and names that differ only by letter case.
- Shadowed-rule checks cover any zones, any addresses and ALL, and ignore the order zones are listed in.
- A service-group CSV dropped on the window or given to the CLI is recognised as services, not address groups.
- CLI: `--groups`, `--services` and `--vips` were ignored when the main input was not a policies CSV, and the run still exited 0. Every option is now read, and two files for one table is a usage error.
- CLI: a failed compile no longer leaves you guessing about the output file; output is written only on success. `import-cli` removes CSVs left by an earlier import, `samples` writes all four tables, `--device-group " shared"` targets the shared scope, and diagnostics stay readable when redirected.
- Updater: the download must match the manifest's size, the installer is re-checked just before it runs, encoded paths are rejected, stable installs are not offered prereleases, and a download can be cancelled.
- Every page is usable down to the minimum window size; the CSV editor and the diagnostics list no longer collapse.
- Release scripts: `publish-all.ps1` no longer lists packages from an earlier build in `checksums.sha256`, and `prepare-release.ps1` updates every version field.

### Changed

- Buttons and menus use sentence case (**Compile configuration**), text uses one type scale, and About shows the version once.
- Settings and About no longer claim releases are signed or the app is fully air-gapped: it checks GitHub for updates, which are verified by SHA-256.

---

## [1.0.1] - 2026-12-14

The first 1.x release. It was published for a short time as v0.4.1; the contents are the same.

### Added

- macOS (Apple Silicon and Intel) and Linux (x64 and ARM64) packages. macOS gets a `RuleForge.app` with the command-line tool inside it. Linux gets a tarball with `install.sh`, which adds a menu entry and the `ruleforge` and `ruleforge-cli` commands. `checksums.sha256` lists every package.

### Fixed

- `ICMP 8`, `GRE 47`, `ESP-50` and similar service cells are now errors. They used to compile to TCP and UDP ports with the same number.
- Service group members get the same checks as a policy's Service cell. A bad port such as `TCP_70000` in a group is now an error.
- A blank Action cell or a missing Action column is an error. It used to become accept.
- Config import: a comment that spans lines no longer ends the policy early. This could turn an imported deny into accept.
- Config import: a FortiOS service with several port ranges, or with both TCP and UDP, keeps all of them. It is imported as a service group of the same name.
- Config import: a PAN-OS destination NAT rule that uses a named service keeps its port. A rule whose port can't be resolved is left out with a note, instead of being imported as a VIP that forwards every port.
- PAN-OS: a VIP named like a generated source NAT rule (`NAT_<policy>`) is an error, so the two rules are not merged.
- PAN-OS: a Panorama device group containing a quote, backslash or line break is rejected.
- CLI: `--report` can no longer overwrite an input CSV or the output file.
- CLI: its own input errors print one line and exit 1, instead of crashing with a stack trace.
- CLI: an unknown numeric `--platform` value is rejected.
- `publish-all.ps1` refuses prerelease versions and targets it can't build, and fails when Inno Setup fails. It only writes an update manifest for an installer built in the same run.
- About and Reference fill the page width like the other pages. On a maximised window they used to float in the middle, so switching pages looked like the whole layout jumping.

---

## [0.4.0] - 2026-12-14

### Added
- **More spreadsheet styles:** Reads Excel "Unicode Text" (UTF-16), semicolon-separated files from European Excel, tab-separated files and cells pasted straight from Excel. The separator is detected from the header row. Header names ignore letter case, spaces and underscores (`source ip` = `Source_IP`), and an unrecognised column is reported with the closest valid name.
- **Several zones per rule:** `Source_Zone` and `Destination_Zone` accept several zones separated by `;` or `,`, compiled as several interfaces on FortiOS and as `from`/`to` lists (security and NAT rules) on PAN-OS.
- **Other zones mapping:** Map any other CSV zone name to a firewall zone or interface with `CSV_NAME=FIREWALL_NAME` pairs, in the **Other zones** box on **Inputs** or with `--zone-map "DMZ=port3;GUEST=port4"` in the CLI. Zone names match in any letter case.
- **IPv6 policies on FortiOS:** IPv6 sources and destinations compile to `srcaddr6`/`dstaddr6`, and IPv6-only address groups to `config firewall addrgrp6`. CLI import reads them back.
- **Drag and drop:** Drop CSV/TSV tables or `.conf`/`.set` backups anywhere on the window. RuleForge asks before replacing tables that already have content.
- **Import notes:** CLI import lists what a backup could not bring over: skipped sections, disabled rules, schedules, negated addresses, user groups, internet services and unsupported address types. Notes appear in the status bar and as `NOTE` lines in the CLI.
- **Remembered settings:** Platform, LAN/WAN zones, Other zones, Panorama device group, bare-port strategy and reverse-ID handling are kept between sessions.
- **Review grid:** Diagnostics show **Source**, **Row** and **Column**; double-click one to open the exact line in its editor. The audit CSV gains `Source`, `Row`, `Column` and `Value` columns.

### Changed
- **Mistakes that produced wrong CLI silently are now errors:** an empty `Policy_ID` on FortiOS (PAN-OS numbers it automatically), duplicate policy names, a row with more cells than the header (usually an unquoted multi-value cell), missing required columns, IPv4 and IPv6 mixed in one rule or group, and on PAN-OS, ICMP combined with other services in one rule.
- **Deny rules** leave out SNAT and security profiles, with a warning.
- **Clearer messages:** errors quote the offending value and name the column; length errors state the length and the limit; a warning repeated on three or more rows is shown once with the row list.
- **Shadowed-rule audit** warns when it was skipped (more than 2,500 policies) or limited to the first 128 earlier rules.
- **Interface polish:** centred About page with a separate support strip, theme-aware error and warning badges, severity dots in **Review**, one type scale, sentence-case labels, and fixes for overlapping controls in narrow windows.
- **Repository renamed** to [LazyAutomatar/RuleForge](https://github.com/LazyAutomatar/RuleForge). Old links redirect, and v0.3.0 installs keep receiving updates.

### Fixed
- VIPs with nested `config realservers` blocks are no longer dropped during CLI import.

---

## [0.3.0] - 2026-12-06

### Added
- **Multi-Vendor PAN-OS & Panorama Compiler:** Added Palo Alto Networks PAN-OS `set` command compilation with Panorama device group (`set device-group`, `set shared`) and standalone rulebase output, static address groups, custom services, security policies, and SNAT translation rules.
- **Custom Services, Service Groups & VIP / DNAT Support:** Added dedicated **Services** and **Virtual IPs** CSV ingestion, standalone compilation, and policy cross-referencing for FortiOS (`config firewall vip`, `config firewall service group`) and PAN-OS destination NAT.
- **IPv6 & Superset Shadowing Audit:** Added IPv6 host/subnet parsing (`config firewall address6` on FortiOS) and pre-flight superset shadowing diagnostics when a broader earlier rule covers a subsequent rule.
- **Reverse CLI Import:** Added **Import CLI…** in the desktop toolbar and `import-cli` in the CLI tool to convert existing FortiOS `.conf` or PAN-OS `.set` scripts back into editable RuleForge CSV tables.
- **Template Export Center & Audit CSV:** Added one-click export for example and header-only CSV templates across all schemas, plus **Export Audit CSV…** (`ruleforge_diagnostics_audit.csv`) for change-board peer review.
- **Startup Auto-Update Check & Title-Bar Pill:** Added non-blocking startup release checks against the official LazyAutomatar/Firewall-Configuration-Tool releases with a clickable title-bar `Update` pill, release-notes preview, mandatory SHA-256 verification, PE header validation, and silent installer upgrade flow.
- **3-Way Theme Sync & Auto-DPI Scaling:** Added synchronized Dark, Light, and System Default theme switching across the title bar, Settings, and OS theme, paired with automatic high-DPI scaling, title-bar zoom controls, and <kbd>Ctrl</kbd>+<kbd>+</kbd>/<kbd>-</kbd>/<kbd>0</kbd> shortcuts.
- **Credential Masking on CLI Import:** Passwords, pre-shared keys, API tokens and private keys found in imported object or policy comments are replaced with `[REDACTED]` before they reach the CSV tables, UI or exports.
- **Buy Me a Coffee & Licensing:** Added **Buy Me a Coffee** creator support button in **About**, `EULA.txt`, and `LICENSE.md`.

### Changed
- **Modular Input Compilation:** Eliminated mandatory policy CSV constraints—compile standalone address objects, address groups, custom services, VIPs, or full combined workspaces independently.
- **Fluent Desktop Design:** Compact title bar that leaves room for the window buttons, theme-aware dialogs and tables, and **Edit source →** navigation back to flagged CSV rows.
- **Settings:** Zone aliases are now edited in one place, above the editor on **Inputs**; Settings explains where to find them.

---

## [0.2.0] - 2026-10-25

### Added
- **Reverse ID Assignment:** Configurable handling for descending or `_REV`-suffixed policy IDs with unused numeric ID allocation above the highest supplied ID.
- **Unspecified Bare Port Resolution:** Configurable strategy (`Both TCP and UDP`, `TCP Only`, `UDP Only`, or `Reject`) when protocols are omitted on numeric ports.
- **UTM Security Profile Attachment:** Automatic detection of `Web_Filter`, `IPS_Sensor`, `App_Control`, and `SSL_Inspection` columns in policy CSVs.
- **Dynamic Zone Mapping:** Runtime configuration of `LAN Zone` and `WAN Zone` aliases.

---

## [0.1.0] - 2026-10-23

### Added
- **Initial Production Release:** Deterministic offline FortiOS policy compiler enforcing dependency order (`address` -> `addrgrp` -> `service custom` -> `policy`), delimiter/whitespace normalization, UTF-8/CP1252 decoding, and standalone CLI runner.
