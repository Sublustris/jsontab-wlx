# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

jsontab is a **Total Commander lister plugin (.WLX)** for viewing JSON files. It is a Windows DLL written in C using the Win32 API. The plugin displays JSON content through three synchronized views: a tree panel, a data grid, and a formatted text view with syntax highlighting.

**Current version:** 1.0.7

## Build

There is no build system (no Makefile, CMakeLists.txt, or project files) in the repository. The project compiles with MinGW/GCC targeting a 32-bit Windows DLL:

```
gcc -shared -o jsontab.wlx main.c parson.c -lgdi32 -lcomctl32 -luxtheme -lshlwapi -mwindows
```

The output is `jsontab.wlx` (a renamed DLL) that Total Commander loads as a lister plugin. There are no tests or linting tools configured.

## Source Files

- **main.c** (~2460 lines) - Entire plugin implementation: DLL entry point, TC plugin interface, window procedures, JSON-to-UI logic, utilities
- **parson.c** / **parson.h** - Embedded [Parson](https://github.com/kgabis/parson) JSON parser library (v1.4.0, MIT license). This is a vendored dependency; avoid modifying it directly.

## Architecture

### Plugin Interface (Total Commander API)

The DLL exports standard TC lister plugin functions defined by the `ListPlugin` interface:
- `DllMain` - Reads settings from `jsontab.ini` (same directory as the DLL)
- `ListLoadW` / `ListLoadA` - Entry point when TC opens a JSON file; creates the UI window hierarchy
- `ListCloseWindow` - Cleanup and resource deallocation
- `ListSearchTextW` / `ListSearchText` - Find-in-file support
- `ListGetDetectString` - Returns the file detection pattern (default: `MULTIMEDIA & ext="JSON"`)
- `ListSetDefaultParams` - Receives plugin path for INI file location

### Window Hierarchy

```
Main Window (IDC_MAIN, cbNewMain)
├── TreeView (IDC_TREE) ─── left panel, JSON structure navigation
├── Splitter ─────────────── 5px draggable divider
├── Tab Control (IDC_TAB, cbNewTab)
│   ├── Grid View (IDC_GRID) ─── ListView in report mode for arrays/objects
│   │   └── Header with filter edits (IDC_HEADER_EDIT, cbNewFilterEdit)
│   └── Text View (IDC_TEXT, cbNewText) ─── RichEdit with syntax highlighting
└── Status Bar (IDC_STATUSBAR)
```

### State Management

Per-window state is stored via Win32 `SetProp`/`GetProp` on the main window handle. Key properties include:
- `JSON` - Parsed `JSON_Value*` from parson
- `CACHE` - 2D `TCHAR**` array of stringified cell values
- `RESULTSET` - `int*` array of visible row indices (after filtering)
- `ROWCOUNT`, `COLCOUNT` - Grid dimensions
- `CURRENTROWNO`, `CURRENTCOLNO` - Selected cell position

### Custom Window Messages

All defined as `WM_USER + N` (lines 20-35 of main.c). Key messages:
- `WMU_UPDATE_GRID` - Rebuilds grid columns and rows from the selected JSON node
- `WMU_UPDATE_RESULTSET` - Reapplies column filters to compute visible rows
- `WMU_SET_HEADER_FILTERS` - Creates/repositions filter edit controls above grid columns
- `WMU_UPDATE_TEXT` - Serializes selected JSON node to formatted text
- `WMU_UPDATE_HIGHLIGHT` - Applies syntax highlighting colors to the text view
- `WMU_SET_THEME` - Toggles light/dark theme across all controls
- `WMU_SORT_COLUMN` - Performs merge sort on the grid by a column
- `WMU_RESET_CACHE` - Frees and rebuilds the cell value cache

### Configuration

Settings are stored in `jsontab.ini` alongside the DLL, accessed via `getStoredString`/`getStoredValue`/`setStoredValue` utility functions. Configurable items include:
- `max-file-size` (default 1MB), `parse-mode`, `detect-string`
- Font family/size, all color values (text, background, JSON syntax colors)
- `column-delimiter` for copy operations

### Encoding Support

Files are auto-detected as UTF-8, UTF-16 LE, UTF-16 BE, or ANSI via `detectCodePage()` with BOM detection. Conversion between UTF-8 and UTF-16 uses `utf16to8()`/`utf8to16()`.

### Key Algorithms

- **Filtering:** Each column header has an edit control; typing applies substring filters across all columns simultaneously via `WMU_UPDATE_RESULTSET`
- **Sorting:** Custom merge sort implementation (`mergeSort`/`mergeSortJoiner`) that sorts the `RESULTSET` indices, preserving the underlying data order
- **Syntax highlighting:** `highlightBlock()` applies colors to JSON tokens (keys, strings, numbers, booleans, null) in the RichEdit text view
