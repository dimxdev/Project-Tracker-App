**English** | [Bahasa Indonesia](README.id.md)

# Project Tracker

Project Tracker is an Android app that works as a quick inbox for feature ideas and bugs, grouped by project. Each project holds a list of tasks, which are free-form notes with only two states, active or done. The goal is to write an idea down the moment it appears, so it is not forgotten before it can be worked on.

It is a personal utility app built with Flutter. All data is stored on the device in SQLite, so it needs no account and no internet connection.

## Screenshots

<p align="center">
  <img src="docs/screenshots/project-tracker-1.webp" width="100%" alt="Project Tracker" />
</p>
<p align="center">
  <img src="docs/screenshots/project-tracker-2.webp" width="49%" alt="Project Tracker" />
</p>

## Features

- Dashboard with one expandable card per project and a badge showing the number of active tasks.
- Add, edit, delete, and complete tasks. Every delete or complete action asks for confirmation.
- Global quick-add form ("Tambah List Tugas") with a dropdown to pick the project.
- History page listing completed tasks, grouped per project, with the option to delete them.
- Rename and delete projects from the overflow menu.
- Project names are converted to Title Case automatically.
- Minimal dark theme with a teal accent.
- Settings page with a delete-all-data action and a support page that shows a QRIS code, which can be saved to the gallery.

## Tech stack

- Flutter (Dart SDK ^3.12.2)
- SQLite through [`sqflite`](https://pub.dev/packages/sqflite)
- [`gal`](https://pub.dev/packages/gal) to save the QRIS image to the gallery
- [`flutter_launcher_icons`](https://pub.dev/packages/flutter_launcher_icons) to generate the app icon
- State is handled with plain `setState`, on purpose, to keep the app simple

## How it works

The app has two bottom-navigation tabs, Dashboard and History. Settings opens as a separate screen from the dashboard. `DatabaseHelper` opens a local SQLite database (schema version 1) with foreign keys enabled, so deleting a project also deletes its tasks.

Database schema:

| Table | Columns |
|---|---|
| `projects` | `id` (integer, primary key), `name`, `created_at` |
| `tasks` | `id` (integer, primary key), `project_id` (foreign key to `projects`, `ON DELETE CASCADE`), `content`, `is_done` (0 = active, 1 = done), `created_at`, `completed_at` (nullable) |

## Project structure

```
lib/
├── main.dart          # entry point, theme and system UI setup
├── db/                # SQLite helper (DatabaseHelper)
├── models/            # Project and Task models
├── screens/           # main shell (bottom navigation), dashboard, history, settings
├── theme/             # color palette and ThemeData
├── utils/             # Title Case helper
└── widgets/           # project card, task item, add-task sheet, input dialog
```

## Getting started

Prerequisite: the [Flutter SDK](https://docs.flutter.dev/get-started/install), plus an Android emulator or a physical device.

```bash
git clone https://github.com/dimxdev/Project-Tracker-App.git
cd Project-Tracker-App
flutter pub get
flutter run
```

Build a release APK:

```bash
flutter build apk --release
```

The APK is written to `build/app/outputs/flutter-apk/app-release.apk`.

Optional: to regenerate the launcher icon, place a 1024x1024 image at `assets/icon/app_icon.png` and run `dart run flutter_launcher_icons`. The support page loads its QR image from `assets/images/qris.png`, so add your own image at that path if you want the QRIS feature to work.

## Context

Personal project, built to solve a real problem: keeping track of feature ideas and bugs across several deployed projects.

## License

MIT. See [LICENSE](LICENSE).
