# Contributing to Licorice Plugins

Each plugin is its own repository. Report problems and send changes to that
repository; this one holds the organization profile and the shared issue and
pull request templates.

Everything here is written in English: code, comments, READMEs, commit
messages and issues. A plugin may translate its own interface.

## Adding a plugin

1. Create a public repository named after the Dart package, such as
   `licorice_<name>`, with the package at its root (`pubspec.yaml` at the top),
   so `denial-plugins add <repository URL>` works without `--path`. No
   repository, package or plugin name starts with "Denial"; the display name is
   "<Name> for Denial". See the
   [trademark policy](https://github.com/denialwm/denial/blob/main/TRADEMARKS.md).
2. Use the public Denial SDK only, commit SDK version constraints and never
   machine-local paths or `pubspec_overrides.yaml`. Ignore `.dart_tool/`,
   `build/` and `pubspec.lock`.
3. License it GPL-3.0-only (`LICENSE` with the plain license text).
4. Write a README with: what the plugin does, what it writes on the user's
   system and how to undo it, an **Install** section with the one-line
   `denial-plugins add … && denial-plugins apply`, known limits and the checks
   below.
5. Repository settings: a one-line description, the topics `denial`,
   `denialwm`, `denial-plugin`, `wayland`, `flutter`, `dart` plus a few about
   what it does, homepage `https://github.com/licorice-plugins`, Issues on,
   Wiki and Projects off.
6. Add a row to the **Plugins** table in `profile/README.md` here and pin the
   repository on the organization page.

## Checks

```sh
dart format --output=none --set-exit-if-changed lib test
dart analyze --fatal-infos lib test
dart test
```
