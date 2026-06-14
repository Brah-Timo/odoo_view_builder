# Advanced Odoo View Builder — Flutter

A professional desktop application (Windows / macOS / Linux) for visually designing and generating **Odoo XML view definitions** and **Python model stubs**, built with Flutter and Riverpod.

---

## Features

| Feature | Description |
|---------|-------------|
| 🖼 **Form View Editor** | Drag-and-drop field palette → groups/notebooks canvas, live XML preview |
| 📋 **Tree View Editor** | Column-header chips, reorder by drag, fake-data row preview |
| 📌 **Kanban View Editor** | Card-layout builder with board preview, group-by picker |
| 🔍 **Search View Editor** | Filter/group-by field mapping for Odoo search views |
| 🧱 **Model Builder** | Define Odoo Python models; generates `models.py` and XML stubs via `odoo_model_generator` |
| 📦 **Template Library** | Built-in view templates (Sale Order, Invoice, Partner, HR, etc.) |
| 🔌 **API Connection** | Store Odoo base URL, database, and username for future live-sync |
| 📥 **Import XML** | Parse existing Odoo view XML into the editor |
| 📤 **Export** | Export current view as Odoo-compatible XML |
| 🌗 **Dark / Light theme** | Full dark-mode support with `AppColors` design system |
| ♻️ **Undo / Redo** | Full history stack (Ctrl+Z / Ctrl+Y) |

---




<img width="1579" height="878" alt="image" src="https://github.com/user-attachments/assets/6c1b7a84-4d7c-4d69-87b6-f2ac27864056" />


<img width="1581" height="889" alt="image" src="https://github.com/user-attachments/assets/e48fe41a-0dce-4bf2-acbd-fcf54ac2997c" />


<img width="1581" height="889" alt="image" src="https://github.com/user-attachments/assets/b1513f8f-0c24-4837-b581-2eeaecd37ba7" />



---

## Dependencies

| Package | Purpose |
|---------|---------|
| `flutter_riverpod` | State management (StateNotifier + Provider) |
| `sqflite` + `sqflite_common_ffi` | Local SQLite storage (FFI required on Windows) |
| `shared_preferences` | Lightweight key-value settings |
| `uuid` | Unique IDs for views / fields / groups |
| `equatable` | Value equality on model objects |
| `xml` | XML parsing and generation |
| `google_fonts` | Typography |
| `dotted_border` | Drag-drop UI chrome |
| `file_saver` | Export XML to disk |
| `share_plus` | Share exported XML |
| `freezed_annotation` + `json_annotation` | Code-gen annotations |
| `odoo_model_generator` *(local path)* | Generates Python model stubs |

---

## Getting Started

### Prerequisites

- Flutter SDK ≥ 3.19 (Dart ≥ 3.3)
- Windows 10/11 with MSVC Build Tools **or** macOS / Linux with standard toolchain

### Build & Run

```bash
# From the repo root (packages/)
cd advanced_odoo_view_builder_flutter

# Get dependencies
flutter pub get

# Run on Windows desktop
flutter run -d windows

# Release build for Windows
flutter build windows --release
```

The compiled executable is placed at:
```
build/windows/x64/runner/Release/odoo_view_builder_flutter.exe
```

### Run code generators (if needed)

```bash
dart run build_runner build --delete-conflicting-outputs
```

---

## Architecture

The app follows a clean **data → providers → screens/widgets** layering with Riverpod:

```
OdooView (immutable data class)
    │
    ▼
CurrentViewNotifier (StateNotifier<OdooView?>)
    │  updateField / removeField / updateViewMeta
    │  addTreeColumn / addKanbanField
    │  undo / redo  ← HistoryManager
    ▼
EditorScreen / TreeEditorScreen / KanbanEditorScreen / SearchEditorScreen
    │
    ├─ FieldPalette (drag source)
    ├─ Canvas widget (drop target + preview)
    ├─ PropertiesPanel (field / group / view properties)
    └─ XmlPreviewPanel (live generated XML)
```

Persistence is handled by `ViewListNotifier` → `ViewDao` → `sqflite_common_ffi`.

---

## Key Design Decisions

- **`OdooView?` nullable state** — `CurrentViewNotifier.state` is `OdooView?`. Toolbar widgets receive the nullable view and must use `view!` inside `if (view != null)` guards or ternary branches before passing to canvas widgets that require a non-nullable `OdooView`.
- **Alias methods** — `updateField()`, `removeField()`, `updateViewMeta()`, `addView()` are convenience aliases on the notifiers to keep screen code concise.
- **`odoo_model_generator` integration** — Uses `OdooModel(name, docstring: description)` + `PythonGenerator(model).generate()` (instance, not static). The local path dependency lives at `../odoo_model_generator_`.
- **Windows SQLite** — `sqflite_common_ffi` must be initialised in `main.dart` before `runApp()` on Windows/Linux.

---

## Route Map

| Constant | Path | Screen |
|----------|------|--------|
| `AppRoutes.home` | `/` | HomeScreen |
| `AppRoutes.editor` | `/editor` | EditorScreen |
| `AppRoutes.treeEditor` | `/tree-editor` | TreeEditorScreen |
| `AppRoutes.kanbanEditor` | `/kanban-editor` | KanbanEditorScreen |
| `AppRoutes.searchEditor` | `/search-editor` | SearchEditorScreen |
| `AppRoutes.modelBuilder` | `/model-builder` | ModelBuilderScreen |
| `AppRoutes.templateLibrary` | `/templates` | TemplateLibraryScreen |
| `AppRoutes.apiConnection` | `/api` | ApiConnectionScreen |
| `AppRoutes.importXml` | `/import` | ImportXmlScreen |
| `AppRoutes.exportView` | `/export` | ExportScreen |
| `AppRoutes.settings` | `/settings` | SettingsScreen |
| `AppRoutes.about` | `/about` | AboutScreen |

---

## License

This project is part of the `packages` monorepo. TIMSoftDZ See the root `LICENSE` file.
