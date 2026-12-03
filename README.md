# CppTemplateGenerator

![C++ Template Generator demonstration](Resources/CPPGenerator.gif)

Unreal Engine editor plugin providing configurable parent-class shortcuts and plain C++ class creation through Unreal's standard wizard.

## Requirements and installation

This is an editor-only plugin for Unreal Engine 5. Compatibility is maintained in engine-specific branches as new engine versions are supported.

- `5.5`: available and validated on Windows x64.
- `5.8`: available; the Tools-Project editor build and selected headless tests have been verified on UE 5.8.4 / Windows x64.
- Other engine versions and platforms require separate verification.

This README accompanies the **5.8** branch. `main` is the development branch. Use the branch matching your project's Unreal Engine version. Precompiled packages must also match the engine version and platform. A compatible Visual Studio C++ toolchain with Windows SDK is required for source builds and class generation.

Close Unreal Editor, copy the complete `CppTemplateGenerator` folder into `<YourProject>/Plugins/`, then reopen the project and enable **C++ Template Generator** under Edit > Plugins. Restart when prompted. Keep only one installed copy of the plugin across the project and engine directories.

For a source checkout, regenerate project files and build the project's Editor target in Development configuration. A packaged Win64 plugin includes compiled editor modules for the matching engine version.

Build/test results for a source revision do not validate a packaged-plugin install
or all rendered wizard interactions.

## Supported behavior

The initial list contains Actor, ActorComponent, Pawn, Character, GameModeBase and HUD. Configure the list in Project Settings > Plugins > C++ Template Generator, or use Template Settings in the submenu. Native subclasses of Actor and ActorComponent are supported; final class eligibility is checked by Unreal's wizard.

Adding the first C++ class to a Blueprint-only project creates the project's source module. If Unreal asks you to close the editor and build from the IDE, close it, build `<YourProject>Editor` for Win64 Development, then reopen the project. The class becomes available after successful compilation.

## Usage

1. Enable CppTemplateGenerator and restart Unreal Editor.
2. Open **Tools → Programming → New C++ Template… → Template Settings…**.
3. Configure **Template Classes**. Native Actor and ActorComponent subclasses are supported; duplicates, deprecated/replaced classes and Blueprint-generated classes are rejected. An empty slot is allowed while editing settings.
4. Choose a class in **New C++ Template…**, then choose the new class name and module in Unreal's wizard.
5. Complete the wizard and compile the generated class using the project's normal C++ workflow.

The plugin selects a parent class or Unreal's EmptyCpp template; it does not supply arbitrary file templates or copy the selected class's implementation. A working C++ toolchain is required by Unreal's wizard. Unreal performs the final module/export and class-name checks.

## Plain C++ class (None)

The **New C++ Class...** entry inside **New C++ Template...** opens Unreal's
standard wizard with **None** as its only featured template. Choose **None**, click
**Next**, and select the class name, module and destination path. The engine creates
an ordinary `.h` / `.cpp` class with a constructor and destructor, without `UCLASS`,
`GENERATED_BODY` or a UObject parent. This entry is separate from the configured
**Template Classes** list and does not require adding an empty settings slot.

This is the plugin submenu entry, not the top-level **New C++ Class...** command.
The wizard still performs its normal name, module and path checks; this shortcut
does not skip the template-selection page or provide custom file generation.

## Verification

Run the `CppTemplateGenerator` Automation group. It covers settings sanitization, empty slots during editing, unsupported classes and menu registration/cleanup/re-registration.

Before release, in an interactive editor verify: create and compile one Actor subclass and one ActorComponent subclass, edit the configured list and reopen the submenu, open settings through the menu, cancel the wizard, then restart the editor and check settings persistence. Automated menu tests do not replace these interactive checks.

The existing automated settings and menu-lifecycle tests do not verify the new
plain-class action or its generated files. Plain-class creation was manually
reported working by the author; that is separate from automated coverage.

## Troubleshooting

- Missing menu: confirm that the plugin is enabled and the editor was restarted.
- Missing class entry: check that the configured class is native, supported and not deprecated or replaced.
- Compilation failure: inspect the UnrealBuildTool output and verify the C++ toolchain and selected module. Class generation and compilation are handled by Unreal.
- Diagnostic category: `LogCppTemplateGenerator` in Output Log.

## License

MIT; see the included [LICENSE](LICENSE).
