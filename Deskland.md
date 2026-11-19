# SigmaOS Deskland — Web Browser-Based Desktop Environment

Deskland is the native in-browser desktop environment clone for SigmaOS, providing complete window management, desktop surface rendering, a status taskbar, and an integrated application launcher designed to run standalone or within any modern web browser or WebKit/Chromium container.

## Architectural Overview

Deskland operates on a clean, modular architecture:

```
┌──────────────────────────────────────────────────────────────┐
│                       Deskland Desktop                       │
├────────────────────────────────┬─────────────────────────────┤
│        Desktop Surface         │       Window Manager        │
│   (Wallpapers, Icon Grid,      │   (Focus Stack, Z-Index,    │
│    Catppuccin/Sovereign Themes)│    Snap Tiling, Min/Max)    │
├────────────────────────────────┴─────────────────────────────┤
│                     Taskbar & System Tray                    │
│      (Start Menu, Window Tabs, Clock, Status Indicators)     │
├──────────────────────────────────────────────────────────────┤
│                     App Launcher Catalog                     │
│  BetterOffice · Craft · DOS · GenOffice · LibreOffice · RDBMS │
└──────────────────────────────────────────────────────────────┘
```

## Integrated Web Application Suites

Deskland exposes unified web routes and window containers for all SigmaOS browser-based application suites:

### 1. BetterOffice Suite
- **BetterOffice Diagrams** (`/apps/betteroffice/diagrams`): Vector architecture and flow diagrams.
- **BetterOffice Documents** (`/apps/betteroffice/docs`): Rich text document authoring.
- **BetterOffice Sheets** (`/apps/betteroffice/sheets`): Reactive spreadsheet formulas and analytics.
- **BetterOffice Slides** (`/apps/betteroffice/slides`): Dynamic presentation deck creation.

### 2. Craft Creative Studio
- **Craft 3D** (`/apps/craft/3d`): Real-time WebGL/WebGPU 3D asset modeling.
- **Craft Art & Paint** (`/apps/craft/art`): Raster painting with brush physics and layer blending.
- **Craft CAD** (`/apps/craft/cad`): Parametric 2D/3D mechanical design.
- **Craft Photo** (`/apps/craft/photo`): High dynamic range image editing and filters.
- **Craft Vector** (`/apps/craft/vector`): SVG vector illustrations and bezier curve manipulation.

### 3. DOS Subsystems
- **FreeDOS** (`/apps/dos/free`): 16/32-bit DOS execution environment with interrupt vector dispatch.
- **MS-DOS** (`/apps/dos/ms`): MS-DOS API translation and MCB memory control blocks.
- **BASIC** (`/apps/dos/basic`): Interactive QBasic / GW-BASIC interpreter and token stream runner.
- **ReactOS** (`/apps/dos/reactos`): ReactOS Win32/DOS subsystem bridge.

### 4. GenOffice Flagship Suite
- **GenOffice Docs** (`/apps/genoffice/docs`): Fast Markdown and WYSIWYG editing.
- **GenOffice Sheets** (`/apps/genoffice/sheets`): Reactive spreadsheet calculations.
- **GenOffice PDF** (`/apps/genoffice/pdf`): Preflight PDF inspection, forms, and annotations.

### 5. LibreOffice & OnlyOffice Interop
- **LibreOffice Calc, Writer, Draw, Base, Impress, Math**: Full document conversions and formula rendering.
- **OnlyOffice Document, Spreadsheet, Presentation, Forms, PDF**: Real-time collaborative document editing models.

### 6. RDBMS & Analytics Web Consoles
- **DuckDB Studio** (`/apps/rdbms/duckdb`): In-memory analytical SQL queries.
- **PostgreSQL Web Console** (`/apps/rdbms/postgresql`): Relational schema exploration.
- **Apache Spark & Superset**: Distributed data analysis and interactive BI dashboards.

## Implementation Details

- **Language**: Rust 2021 Edition
- **Safety**: `#![forbid(unsafe_code)]` with 0 unsafe blocks
- **Tests**: 12 deterministic AAA-pattern unit and integration tests
- **Component Status**: `Implemented`
- **Repository**: `https://github.com/AaryanSinghChauhan09/SigmaOS-deskland`
