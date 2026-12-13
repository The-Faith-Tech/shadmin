# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Shadmin is a Flutter package of admin dashboard widgets. The repo root is the library; `example/shadmin_ui` is a separate web app that depends on it by path and serves as the showcase.

## Commands

```bash
# Library (repo root)
flutter pub get
flutter analyze lib          # plain `flutter analyze` also covers the example app
flutter test                 # no tests exist yet; test/ is empty and untracked
flutter test test/foo_test.dart --plain-name "name"

# Example app
cd example/shadmin_ui
flutter pub get
flutter run -d chrome
```

Known issues:
- The example's `pub get` fails: it pins `dotted_border: ^2.1.0` while the library requires `^3.1.0`. Until that is fixed, the example reports hundreds of unresolved-import errors in the analyzer.
- Recent Flutter versions report a `material.dart` deprecation info on nearly every library file, and Flutter commands may add an `exclude: build/**` block to the root `analysis_options.yaml`.

## Library architecture

`lib/shadmin.dart` is the only public entry point. It re-exports one barrel per folder under `lib/src`: `shared/shared.dart`, `components/widgets.dart`, `widgets/widgets.dart`, `utils/utils.dart`, `extension/extension.dart`. A new file is not public until it is added to its folder's barrel.

- `components/`: individual controls. **Most files directly in this folder are empty placeholders** (named after shadcn components) that are already exported. Check that a file has content before relying on it. Real form fields are in `formFields/` and buttons in `buttons/`, so for example `formFields/checkBox.dart` is implemented and `checkbox.dart` is empty.
- `widgets/`: page layout pieces (header, footer, sidebar, containers). Its barrel also exports `components/text.dart` (`MyText`).
- `components/dialog/dialog.dart` (`SHDialog`) and `components/readMoreText.dart` are implemented but not exported. `SHDialog` defaults to `assets/lottie/*.json`, which this package does not ship.

### Sizing tokens

Sizes come from `lib/src/shared`, built on `flutter_screenutil`:

| Prefix | Meaning |
|---|---|
| `ks*` | raw constants (`scale.dart`) |
| `khs*` / `kvs*` | horizontal (`.w`) / vertical (`.h`) doubles |
| `khsb*` / `kvsb*` | `SizedBox` spacers of those sizes |
| `khsTiny`…`khsLarge`, `kvsTiny`…`kvsLarge` | also `SizedBox` widgets, not doubles |
| `kr*` | radius (`.r`) |
| `kf*` | font size (`.spMin`) |

- The number is a scale step, not pixels, and two digits can mean a half step: `ks4` = 16, `ks45` = 18 (step 4.5). Whole steps that would collide take a leading zero in `scale.dart`: `ks15` = 6 but `ks015` = 64 (likewise `ks025`, `ks035`, `ks045`).
- The scaled tokens are top-level variables, so each is computed once on first use and does not update when the window is resized. `ScreenUtil.init` must run before any of them is read; the example does this in `MyApp.build` with a 1920x1080 design size. Use `ks4.w` etc. inline where a value must respond to resizing.

### Conventions

- File names are camelCase (the `file_names` lint is disabled); imports within the library are relative.
- Class prefixes are mixed. Commit 56ec4ae renamed the text and button widgets from `SH*` to `My*` (`MyText`, `MyIconBtn`, `MyTextBtn`, `MySegmentedBtn`); everything else is still `SH*`, plus `PrimaryButton`. Misspelled names such as `SHSiderBarItem` and `SHSiderbarTile` are public API.
- Read theme and device values through the `BuildContext` extensions in `lib/src/extension` (`context.isDark`, `context.primaryColor`, `context.isPhone`).
- The library has no state management dependency. GetX is used only in the example, so widgets take callbacks and values (e.g. `SHSideBar` takes `selectedRoute` and `onHover`).

## Example app architecture

It uses GetX with two levels of navigation:

1. The root `GetMaterialApp` uses `AppPages.routes` (`routes/appPages.dart`). Auth pages open here, full screen, via `Get.toNamed`.
2. `NavView` (route `/`) is the dashboard shell with header, sidebar and footer. Its content area is `DashNavigator`, a nested `Navigator` (GetX nested key 0) whose routes are resolved by `AppRouter.commonRouter` in `routes/appRouter.dart`. Navigate inside the shell with `NavController.changeRoute`, which also updates the sidebar selection.

To add a dashboard page: add the constant in `routes/appRoutes.dart`, a case in `AppRouter.commonRouter`, a `GetPage` in `AppPages.routes`, and an item in `widgets/sidebar.dart` with `route` set so it highlights when selected.

`/dashboard` currently shows `TableView` instead of `HomeView` (marked `TODO: Revert`).
