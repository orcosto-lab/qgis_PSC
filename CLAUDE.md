# CLAUDE.md

Read `AGENTS.md` first (and `qgis_mcp_plugin/AGENTS.md` for the plugin side). This file only holds the additions of the `psc` branch.

## PyQGIS Reference Documentation

Look up every class, method and enum signature in the API docs instead of relying on memory. The plugin supports QGIS 3.28-4.x, so check a new call against both ends of that range. As of 2026-10-29: `master` = 4.x development, stable = 4.2, LTR = 3.44.

| Source | URL | Use |
|---|---|---|
| PyQGIS API 3.44 (LTR) | https://qgis.org/pyqgis/3.44/ | Baseline for signatures |
| PyQGIS API 4.2 (stable) | https://qgis.org/pyqgis/4.2/ | Verify 4.x compatibility |
| PyQGIS API master | https://qgis.org/pyqgis/master/ (builder index: https://qgis.github.io/pyqgis-api-docs-builder/master/) | 4.x development only - never the reference for the LTR |
| Older API versions | `https://github.com/qgis/pyqgis-api-docs-builder/releases/download/3.28/pyqgis-docs-3.28.zip` (any version 3.0-4.0) | Check that a method exists in the minimum supported 3.28 |
| API changes | https://api.qgis.org/api/master/api_break.html | Backwards-incompatible changes between releases; read before adding an enum to `compat.py` |
| C++ API | https://qgis.org/api/3.44/ | PyQGIS is nearly identical to it |
| PyQGIS Cookbook | https://docs.qgis.org/3.44/en/docs/pyqgis_developer_cookbook/ (use `4.2` instead of `3.44` for the stable release) | Usage patterns; does not replace the API signature |

Cookbook chapters by plugin area (by title): project - 2 Loading Projects; layers - 3 Loading Layers, 5 Raster, 6 Vector; features and expression filters - 6, 11 Expressions; canvas - 9 Using the Map Canvas; layout and rendering - 10 Map Rendering and Printing; `transform_coordinates` - 8 Projections Support; settings - 12; long-running work - 15 Tasks.

- The 3.44 cookbook describes the bindings on PyQt5/SIP. Do not copy its snippets into code that also runs on 4.x without checking `api_break` and `compat.py` first.
- Not yet verified: whether the API class pages state the version a method was added in, and what `api_break` lists for 3.x to 4.x. Only the index pages were read.
- Real plugin code at https://plugins.qgis.org is a good source of working examples. Shared notes live in the wiki page `qgis-mcp`.
