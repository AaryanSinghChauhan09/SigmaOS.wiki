# Consolidation and Component Federation Architecture

> **Engineering Mandate**: Avoid repository fragmentation, maximize functional cohesion, and minimize coupling by consolidating single-utility and overlapping repositories into 13 high-cohesion, contract-driven domain suites.
>
> **Migration status (2026-11-08)**: This is the target architecture, not a claim that every repository has been migrated. The read-only [`consolidation registry audit`](Consolidation-Registry-Audit.md) currently finds 100 constituent names absent from `COMPONENTS.toml` and 8 without local checkouts. Resolve these mappings before treating the suites as complete.

---

## 1. Executive Summary & Principles

As the SigmaOS ecosystem scaled across Linux Mint, Omarchy, Debian, and Arch architectures, individual tools originally created as standalone micro-repositories (such as 18 separate APT CLI wrappers, 20 distinct Craft toolkits, and parallel Office implementations) introduced repository fragmentation.

SigmaOS adopts a **Consolidated Component Federation** pattern governed by core software engineering principles:

```mermaid
flowchart TD
    subgraph Fragmentation["Fragmented Micro-Tools (Legacy Pattern)"]
        F1["apt-get, apt-cache, apt-mark..."]
        F2["betteroffice-*, genoffice-*, openoffice-*"]
        F3["craft-ani, craft-sound, craft-photo..."]
        F4["timeshift, mintbackup, mintupdate..."]
    end

    subgraph Federation["13 Consolidated Domain Suites (Target Architecture)"]
        S1["SigmaOS-daemon-apt<br/>(APT & Debian Packaging)"]
        S2["SigmaOS-office<br/>(Office & Productivity Suite)"]
        S3["SigmaOS-craft-core<br/>(Craft Creative Workstation)"]
        S4["SigmaOS-update<br/>(System Updates & Snapshots)"]
    end

    subgraph Integration["Consolidation Authority"]
        U["SigmaOS (Root Umbrella Repo)<br/>CONSOLIDATION.toml & COMPONENTS.toml"]
    end

    Fragmentation --> Federation
    Federation --> Integration
```

### Governing Principles Applied
- **Avoid Fragmentation**: Prevents sprawl of single-file or single-command repositories.
- **Maximise Cohesion**: Groups closely related functions (e.g. document layout, formulas, and slide decks) within unified suite modules.
- **Minimise Coupling**: Cross-suite communication is strictly gated through typed IPC and `COMPONENT.toml` contracts.
- **Separation of Concerns & Mechanism/Policy**: The kernel and core libraries supply mechanism; consolidated suites supply policy and user experience.
- **Gall's Law**: Suites are grown from working components rather than monolithic redesigns.
- **Booch Method**: Object-oriented decomposition of functional subsystems into domain classes and interfaces.

---

## 2. The 13 Consolidated Functional Suites

| Suite # | Consolidated Domain Suite | Canonical Repository | Constituent Count | Primary Scope & Responsibilities |
|:---:|:---|:---|:---:|:---|
| **1** | **Office & Productivity** | `SigmaOS-office` | 33 repos | Word processing, spreadsheets, presentations, vector draw, MathML, databases, and ODF/OOXML interop. |
| **2** | **Craft Creative Suite** | `SigmaOS-craft-core` | 22 repos | Procedural animation, color science, raster/vector graphics, typography, audio synthesis, and CAD. |
| **3** | **Debian & APT Subsystem** | `SigmaOS-daemon-apt` | 19 repos | APT transaction daemon, dpkg parser, package cache evaluator, and Deb packaging utilities. |
| **4** | **Arch Linux & ALPM Subsystem** | `SigmaOS-packages` | 10 repos | ALPM runtime engine, pacman bridge, package signing, and repository synchronization. |
| **5** | **Desktop Environment & Shell** | `SigmaOS-desktop-environment` | 18 repos | Cinnamon desktop shell, compositor, display manager, session lifecycle, and control center. |
| **6** | **Theming & Design Tokens** | `SigmaOS-theming-native` | 12 repos | Cohesive dark/light tokens, GTK4/Qt palettes, icon caches, and cursor themes. |
| **7** | **System Update & Snapshots** | `SigmaOS-update` | 7 repos | Safety-tiered rolling updates, Btrfs/ZFS snapshots, atomic rollback, and backup archives. |
| **8** | **File Management & Sharing** | `SigmaOS-file-manager-system` | 8 repos | Dual-pane file manager, bulk regex renamer, note writer, and encrypted LAN file sharing. |
| **9** | **Screen & Capture Utilities** | `SigmaOS-screen-recorder` | 3 repos | Wayland-native screen recording, interactive area screenshotting, and session locking. |
| **10** | **Audio & Multimedia Stack** | `SigmaOS-player` | 8 repos | Universal media playback, low-latency audio routing, internet radio streaming, and tray controls. |
| **11** | **Database & RDBMS Suite** | `SigmaOS-database` | 7 repos | Universal connectors for PostgreSQL, DuckDB, Apache Arrow Flight, and BI metadata. |
| **12** | **Developer & AI Platform** | `SigmaOS-dev-tools` | 12 repos | Command REPL, autonomous coding assistants (DeepSeek, Hermes), and text editor bridges. |
| **13** | **Documentation & Guidance** | `SigmaOS-guide-docs` | 5 repos | Developer handbooks, installation guides, translation catalogs, and troubleshooting runbooks. |

---

## 3. Comprehensive Constituent Mapping Matrix

### 3.1. Office & Productivity Suite (`SigmaOS-office`)
Consolidates the fragmented sub-offices (`GenOffice`, `BetterOffice`, `OpenOffice`, `LibreOffice`, `OnlyOffice`):
- `SigmaOS-genoffice`, `SigmaOS-genoffice-docs`, `SigmaOS-genoffice-html`, `SigmaOS-genoffice-markdown`, `SigmaOS-genoffice-pdf`, `SigmaOS-genoffice-sheet`, `SigmaOS-genoffice-slides`, `SigmaOS-genoffice-tests`
- `SigmaOS-betteroffice-diagrams`, `SigmaOS-betteroffice-documents`, `SigmaOS-betteroffice-slides`, `SigmaOS-betteroffice-spreadsheets`
- `SigmaOS-openoffice-base`, `SigmaOS-openoffice-calc`, `SigmaOS-openoffice-draw`, `SigmaOS-openoffice-impress`, `SigmaOS-openoffice-math`, `SigmaOS-openoffice-writer`
- `SigmaOS-office-core`, `SigmaOS-office-diagrams`, `SigmaOS-office-documents`, `SigmaOS-office-html`, `SigmaOS-office-integration`, `SigmaOS-office-interop`, `SigmaOS-office-markdown`, `SigmaOS-office-packaging`, `SigmaOS-office-pdf`, `SigmaOS-office-slides`, `SigmaOS-office-spreadsheets`, `SigmaOS-office-tests`, `SigmaOS-office-web`
- `SigmaOS-onlyoffice`, `SigmaOS-spreadsheet`, `SigmaOS-diagram`, `SigmaOS-presentation`

### 3.2. Craft Creative Suite (`SigmaOS-craft-core`)
Consolidates all 22 Craft components:
- `SigmaOS-craft-3d`, `SigmaOS-craft-ani`, `SigmaOS-craft-animation`, `SigmaOS-craft-art`, `SigmaOS-craft-cad`
- `SigmaOS-craft-craftlibs`, `SigmaOS-craft-libs`, `SigmaOS-craft-deck`, `SigmaOS-craft-design`, `SigmaOS-craft-effect`
- `SigmaOS-craft-fig`, `SigmaOS-craft-film`, `SigmaOS-craft-font`, `SigmaOS-craft-grid`, `SigmaOS-craft-light`
- `SigmaOS-craft-pdf`, `SigmaOS-craft-photo`, `SigmaOS-craft-print`, `SigmaOS-craft-sound`, `SigmaOS-craft-vector`
- `SigmaOS-craft-voice`, `SigmaOS-craft-word`

### 3.3. Debian & APT Subsystem (`SigmaOS-daemon-apt`)
Consolidates 19 APT and Debian utilities:
- `SigmaOS-apt-cache`, `SigmaOS-apt-cdrom`, `SigmaOS-apt-config`, `SigmaOS-apt-extracttemplates`, `SigmaOS-apt-file`
- `SigmaOS-apt-ftparchive`, `SigmaOS-apt-get`, `SigmaOS-apt-key`, `SigmaOS-apt-listbugs`, `SigmaOS-apt-listchanges`
- `SigmaOS-apt-mark`, `SigmaOS-apt-show-source`, `SigmaOS-apt-show-versions`, `SigmaOS-apt-sortpkgs`, `SigmaOS-apt-transport-https`
- `SigmaOS-apt-transport-tor`, `SigmaOS-apt-utils`, `SigmaOS-apturl`, `SigmaOS-dpkg`, `SigmaOS-gdebi`

### 3.4. Arch & ALPM Subsystem (`SigmaOS-packages`)
Consolidates 10 Arch/ALPM tools:
- `SigmaOS-alpm-go`, `SigmaOS-alpm-hooks`, `SigmaOS-alpm-python`, `SigmaOS-alpm-rust`
- `SigmaOS-pacman`, `SigmaOS-linux-arch`, `SigmaOS-packages-kit`, `SigmaOS-packages-tools`, `SigmaOS-package-manager`, `SigmaOS-package-signing`

### 3.5. Desktop Environment (`SigmaOS-desktop-environment`)
Consolidates 18 desktop and Cinnamon components:
- `SigmaOS-cinnamon`, `SigmaOS-cinnamon-control-center`, `SigmaOS-cinnamon-desktop`, `SigmaOS-cinnamon-menus`
- `SigmaOS-cinnamon-screensaver`, `SigmaOS-cinnamon-session`, `SigmaOS-cinnamon-settings-daemon`, `SigmaOS-cinnamon-themes`
- `SigmaOS-desktop`, `SigmaOS-desktop-app-platform`, `SigmaOS-desktop-configuration`, `SigmaOS-desktop-library`
- `SigmaOS-desktop-portal`, `SigmaOS-desktop-session`, `SigmaOS-display-manager`, `SigmaOS-greeter`, `SigmaOS-session-manager`, `SigmaOS-session-manager2`

### 3.6. Theming & Aesthetics (`SigmaOS-theming-native`)
Consolidates 12 theming and asset packages:
- `SigmaOS-theme-color`, `SigmaOS-theme-cursor`, `SigmaOS-theme-desktop-environment`, `SigmaOS-theme-engine`
- `SigmaOS-theme-gtk3`, `SigmaOS-theme-icon`, `SigmaOS-theme-marketplace`, `SigmaOS-theme-mdm`
- `SigmaOS-theme-registry`, `SigmaOS-theme-support`, `SigmaOS-theme-sync`, `SigmaOS-theme-y`

### 3.7. System Updates & Recovery (`SigmaOS-update`)
Consolidates 7 update and backup tools:
- `SigmaOS-backup-tool`, `SigmaOS-mintbackup`, `SigmaOS-mintupdate`, `SigmaOS-timeshift`
- `SigmaOS-upgrade`, `SigmaOS-upgrade-info`, `SigmaOS-upgrade-legacy`

### 3.8. File Management & Networking (`SigmaOS-file-manager-system`)
Consolidates 8 file manipulation tools:
- `SigmaOS-file-manager`, `SigmaOS-file-associations`, `SigmaOS-file-writer`, `SigmaOS-nemo`
- `SigmaOS-renamer-bulk`, `SigmaOS-renamer-file`, `SigmaOS-thingy`, `SigmaOS-LAN-fileshare`

### 3.9. Screen Utilities (`SigmaOS-screen-recorder`)
Consolidates 3 screen tools:
- `SigmaOS-screen-saver`, `SigmaOS-screen-shot`, `SigmaOS-screen-recorder`

### 3.10. Multimedia & Audio (`SigmaOS-player`)
Consolidates 8 media subsystems:
- `SigmaOS-audio`, `SigmaOS-audio-tuner`, `SigmaOS-indicator-sound`, `SigmaOS-indicator-sound2`
- `SigmaOS-player-library`, `SigmaOS-radio-stream`, `SigmaOS-reel`, `SigmaOS-stream`

### 3.11. Database & Analytics (`SigmaOS-database`)
Consolidates 7 RDBMS connectors:
- `SigmaOS-rdbms-apache`, `SigmaOS-rdbms-dbearer`, `SigmaOS-rdbms-dbeaver`, `SigmaOS-rdbms-duckdb`
- `SigmaOS-rdbms-metabase`, `SigmaOS-rdbms-postgresql`, `SigmaOS-rdbms-superset`

### 3.12. Developer & AI Tooling (`SigmaOS-dev-tools`)
Consolidates 12 developer automation tools:
- `SigmaOS-tools-command-code`, `SigmaOS-tools-commandcode`, `SigmaOS-tools-deepseek-coder`, `SigmaOS-tools-deepseekcoder`
- `SigmaOS-tools-hermes-agent`, `SigmaOS-tools-hermesagent`, `SigmaOS-tools-notepadpp`, `SigmaOS-tools-notepadplusplus`
- `SigmaOS-ai-assistant`, `SigmaOS-ai-governance`, `SigmaOS-ai-models`, `SigmaOS-tools`

### 3.13. Documentation & Guides (`SigmaOS-guide-docs`)
Consolidates 5 documentation repositories:
- `SigmaOS-guide-developer`, `SigmaOS-guide-installation`, `SigmaOS-guide-translations`
- `SigmaOS-guide-troubleshooting`, `SigmaOS-guide-user`

---

## 4. Alias & Backward Compatibility Strategy

For duplicate/pluralized repository pairs (e.g., `SigmaOS-tools-deepseek-coder` and `SigmaOS-tools-deepseekcoder`):
1. **Canonical Designation**: The hyphenated, standard form is designated canonical (`canonical = true` in `COMPONENT.toml`).
2. **Contract Aliasing**: The alternative repository is flagged as an alias (`consolidated_into = "<canonical>"`), maintaining identical contract interfaces and passing unit tests.
3. **Automated Synchronization**: Code changes committed to canonical suites automatically flow to alias repositories via CI sync workflows.

---

## 5. Verification & Architectural Governance

- **Contract Integrity**: Every consolidated suite validates its sub-contracts via `make test-all` and AAA unit testing.
- **Repository Cleanliness**: Code repositories maintain zero `.md` or `.txt` files on their `main` branch.
- **Single Branch Standard**: Every repository retains strictly one branch (`main`).
