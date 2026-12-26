# C++ Template Generator

<img src="Resources/CPPGenerator.gif" alt="C++ Template Generator demonstration" width="100%">

Free, open-source Unreal Editor plugin that makes creating native Unreal Engine classes and plain C++ classes faster through configurable shortcuts to Unreal's standard C++ class wizard.

## Download

**Latest release: 1.0.0** — Windows x64, Unreal Engine 5.5.4 and 5.8.4.

| Unreal Engine | Release | Source branch |
| --- | --- | --- |
| 5.8.4 | [Download 1.0.0 for UE 5.8 (Latest)](https://github.com/HexForgeDeveloper/CppTemplateGenerator/releases/tag/v1.0.0-ue5.8) | [5.8](https://github.com/HexForgeDeveloper/CppTemplateGenerator/tree/5.8) |
| 5.5.4 | [Download 1.0.0 for UE 5.5](https://github.com/HexForgeDeveloper/CppTemplateGenerator/releases/tag/v1.0.0-ue5.5) | [5.5](https://github.com/HexForgeDeveloper/CppTemplateGenerator/tree/5.5) |

Each release includes a precompiled **Win64** archive, a **Source** archive with the development automation-test module, and `SHA256SUMS.txt`. `main` follows the primary UE 5.8 development line; use the engine-specific branch or release matching your project. Other engine versions and operating systems have not been independently validated.

## Features

- Create native C++ Actor and ActorComponent subclasses from configurable parent-class shortcuts. The default list includes Actor, ActorComponent, Pawn, Character, GameModeBase and HUD.
- Create ordinary C++ classes using Unreal's **None** template, without `UCLASS`, `GENERATED_BODY` or a UObject parent.
- Open template settings directly from the Tools menu and customize the list in Project Settings.
- Reject unsupported, duplicate, deprecated, replaced and Blueprint-generated template classes; allow an empty slot during settings editing.
- Keep Unreal's native class wizard, including its module, class-name, destination and validity checks. The submenu follows the standard New C++ Class command regardless of editor language.

This plugin selects a parent class or Unreal's EmptyCpp template. It does not copy an existing class implementation, generate arbitrary file templates or bypass the engine's wizard.

## Installation

### Precompiled Win64 package

1. Download the matching Win64 ZIP from the release table above.
2. Close Unreal Editor and extract the `CppTemplateGenerator` folder into `<YourProject>/Plugins/`, so the descriptor is at `<YourProject>/Plugins/CppTemplateGenerator/CppTemplateGenerator.uplugin`.
3. Reopen the project and enable **C++ Template Generator** in Edit > Plugins if needed. Restart when prompted.
4. Open **Tools → Programming → New C++ Template...**.

Keep only one installed copy of the plugin across the project and engine directories. Precompiled editor binaries must match your engine version and platform. A compatible Visual Studio C++ toolchain and Windows SDK are still required to generate and compile C++ classes via Unreal's wizard, even when using a precompiled plugin.

### Source package

Download the corresponding Source ZIP or use the matching Git branch, copy the complete plugin folder into `<YourProject>/Plugins/`, regenerate project files, and build the project's Editor target in Development configuration with the appropriate C++ toolchain. The source distribution includes the development test module; the Win64 distribution contains only the production editor module.

## Usage

### Native Unreal classes

1. Open **Tools → Programming → New C++ Template... → Template Settings...** (also available under Project Settings > Plugins > C++ Template Generator).
2. Configure **Template Classes** using native Actor or ActorComponent subclasses.
3. Open **New C++ Template...** again and select a parent class.
4. Choose the new class name, module and destination in Unreal's wizard, then complete the wizard and compile via the project's normal C++ workflow.

### Plain C++ classes (None)

Inside the **New C++ Template...** submenu, select **New C++ Class...**. The standard wizard opens with **None** as its only featured template. Choose None, click Next, and select the name, module and destination. This creates a normal `.h` / `.cpp` class without a UObject parent. The shortcut is independent of the configured Template Classes list.

Adding the first C++ class to a Blueprint-only project may create its source module. If Unreal prompts you to close the editor and build from your IDE, build `<YourProject>Editor` for Win64 Development and reopen the project.

## Verification

- Release 1.0.0: BuildPlugin succeeded independently on UE 5.5.4 and UE 5.8.4, Windows x64, Development Editor. Archive contents and published SHA-256 checksums were verified.
- Prior Tools-Project builds and headless automation validate the underlying source. Run the `CppTemplateGenerator` automation group from the full source distribution to check settings sanitization, empty slots, unsupported classes and menu registration/cleanup/re-registration.
- The current release was not tested by installing its archives into a fresh content-only project; the existing automated settings and menu-lifecycle tests do not verify every rendered wizard interaction or generated C++ file. Plain-class creation was manually reported working by the author; that is separate from automated coverage.

For interactive validation, create and compile an Actor subclass, an ActorComponent subclass and a plain C++ class; edit the settings, reopen the submenu, cancel the wizard and restart the editor to check persistence.

## Troubleshooting

- Missing menu: confirm the plugin is enabled and Unreal Editor was restarted.
- Missing class entry: confirm the configured class is a supported native class and is not deprecated or replaced.
- Compilation failure: inspect UnrealBuildTool output and verify the installed C++ toolchain, engine version and selected module. Class generation and compilation are handled by Unreal Engine.
- Diagnostic category: `LogCppTemplateGenerator` in Output Log.

## License

MIT; see [LICENSE](LICENSE).
