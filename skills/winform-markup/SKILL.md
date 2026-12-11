---
name: winform-markup
description: Build or update fluent WinForms interfaces with NKChinh.WinFormMarkup, including `.Controls(...)`, layouts, events, bindings, and hand-authored localization. Use when consuming NKChinh.WinFormMarkup or replacing `InitializeComponent` and Designer.cs construction with markup syntax.
metadata:
  author: nkchinh
  version: "0.2.3"
  repository: https://github.com/nkchinh/WinFormMarkup
  source: https://github.com/nkchinh/WinFormMarkup/tree/main/skills/winform-markup
---

# WinFormMarkup

Use WinFormMarkup to express ordinary WinForms construction as nested fluent chains. The NuGet package is `NKChinh.WinFormMarkup`; the extension namespace remains `WinFormMarkup.Extensions`.

## Establish the available API

Check the consuming project's package reference, target framework, and C# language version before choosing syntax or overloads. Read `TargetFrameworks` from the library project or installed package; .NET Framework may default to an older C# version, so avoid newer syntax unless `LangVersion` permits it. `NKChinh.WinFormMarkup` adds APIs beyond the original package, and older versions may differ.

When working in the library repository, inspect `projects/WinFormMarkup/Extensions/` for signatures and `samples/BasicApp/MainWindow.cs` for composition. In another repository, use the installed package's XML documentation or source. Verify unfamiliar methods rather than inventing fluent equivalents for every WinForms property.

## Code-only forms and controls

- MUST apply `[DesignerCategory("Code")]` (from `System.ComponentModel`) to every new or fully migrated code-only Form or UserControl built with WinFormMarkup. For a partial class, put the attribute on the primary class declaration, once only.
- This marks the view as code-only so Visual Studio can prefer the code editor over the WinForms Designer. It is an IDE hint, not an absolute lock across IDEs or versions.
- Build the interface in the constructor or a hand-authored method such as `Build()`. Do not generate designer-managed `.Designer.cs` files or designer-generated `InitializeComponent()` methods for code-only views.
- During an explicitly requested migration, preserve all initialization, event wiring, disposal, and resources before removing obsolete designer-managed UI code. Keep hand-authored `.resx` files, including culture variants, and their embedding metadata.
- If existing project metadata still marks a code-only source file as `Form` or `UserControl`, change only that file's `Compile` item `SubType` to `Code`. For SDK-style projects with implicit compile items, use `Compile Update`; for explicit compile items, edit the existing item instead of adding a duplicate. Only add metadata when needed.
- Do not disable the designer for unrelated or partially designer-managed views.

See the [code-only view example](references/examples.md#code-only-form) for the attribute and optional project metadata.

## Required markup style

These rules are mandatory for new or modified UI construction, including short chains and nested controls.

- Start each control constructor or root receiver on its own line, then put every fluent configuration, event, binding, localization, and composition call on a separate indented line. Never put a fluent call on the constructor line or combine multiple calls in one chain on one line, even if they fit.
- Indent continuation calls by four spaces relative to their receiver and nested child expressions by another four spaces relative to the composition call. For wrappers such as `TableLocation`, put a child with fluent calls on its own indented line.
- Keep ordinary arguments, member accesses, and single calls in non-construction code (such as an event handler updating text) compact where appropriate. Do not split qualified type names or enum members.
- Use the available fluent API for every operation it can express on the actual receiver and installed package version. Check the method signature, generic constraints, and semantics; do not assume that a method for `Control` also applies to `ToolStripItem`.

### Also() is an escape hatch

- Before using `.Also(...)`, verify that no suitable fluent extension exists for each operation in the callback. Use direct fluent calls whenever possible; never move available configuration or event extensions into an `Also` callback.
- For unsupported simple construction-time property assignments, use an object initializer when it preserves the required execution order and behavior. Use `Also` only when an unsupported operation genuinely needs an inline callback, such as event subscription, collection mutation, or configuration that must run after a preceding fluent call.
- Check that `Also` exists for the receiver type. Keep the callback minimal and group only unsupported operations that belong together. Do not use it to retain control references, compose children, or bypass an available extension.
- Do not add new library extensions merely to avoid `Also` when consuming the package. Do not remove necessary callbacks or reorder localization, events, or dependent assignments just to satisfy style.

For example, when a button has an unsupported construction-time property, initialize that property directly and use the fluent API for the rest:

```csharp
new Button
{
    DialogResult = DialogResult.OK
}
    .Text("Save")
    .AutoSize(true)
    .Dock(DockStyle.Bottom);
```

For the current library, `ToolStripItem` has `Clicked` but no fluent `TextChanged` subscription. Keep the unsupported subscription in `Also` and the supported click handler in the chain:

```csharp
new ToolStripStatusLabel("Ready")
    .Also(label => label.TextChanged += HandleTextChanged)
    .Clicked(label => HandleClick(label));
```

See [examples](references/examples.md) for additional correct and incorrect patterns.

## Compose the interface

- Import `WinFormMarkup.Extensions`. Extensions generally mutate the receiver and return that same instance, preserving its concrete type.
- Construct child controls inline and attach them with `.Controls(...)`. Keep fields or locals only for controls referenced elsewhere.
- Set a control's properties before composing its children. Set properties that reference child controls, such as a form's `AcceptButton` and `CancelButton`, after those controls are assigned in the control tree.
- Keep view initialization in fluent chains and follow the required markup style above.
- When another call needs a child reference, declare the variable before the root chain and assign it at the child's construction site. Consume the reference after that assignment. Do not move child markup into separate statements or an `Also` callback merely to retain the reference.
- Child order affects WinForms z-order and docking. The current `.Controls(...)` implementation adds children in argument order and then brings every `DockStyle.Fill` child to the front; verify the installed version before relying on that behavior. Check the relative order of edge-docked controls, and avoid multiple overlapping `Fill` controls unless that overlap is intentional.
- Use `.MainMenuStrip(...)` and `.StatusStrip(...)` on a form with `ToolStripItem` arguments. These helpers create and attach the corresponding strips. Compose menus with `.DropDownItems(...)` and shortcuts with `.Keys(...)`.
- Use `.Panel1(...)` / `.Panel2(...)` for split containers and `.Nodes(...)` for tree composition when the installed API supports them.
- Event helper names and callback arguments vary by receiver. Verify whether the callback receives a control, node, or event data.
- Preserve the application's startup and display lifecycle. Do not add `.Show()` simply because a sample uses it.

For a container with edge-docked and fill controls, pass all children through the same `.Controls(...)` call. The helper brings the fill control to the front so it occupies the remaining area:

```csharp
new Panel()
    .Controls(
        new Panel()
            .Height(40)
            .Dock(DockStyle.Top),
        new Panel()
            .Height(32)
            .Dock(DockStyle.Bottom),
        new Panel()
            .Dock(DockStyle.Fill));
```

For tables, `.TableLayout(columns, rows, autoSize: true)` sets dimensions and `AutoSize`, which defaults to `true`; pass `autoSize: false` when the layout requires it. `.TableControls(new TableLocation(column, row, control), ...)` places children. The spanning constructor is `TableLocation(column, row, columnSpan, rowSpan, control)`. `.ColumnStyles("*|100%")` and `.RowStyles("*|100%")` append styles: `*` means AutoSize, a percentage means Percent, and a number means Absolute. Do not treat `*` as proportional star sizing or repeated calls as replacement.

For example, declare button references before the form chain, construct them inside the layout, then set the form's dialog properties after `.Controls(...)`:

```csharp
Button save;
Button cancel;

this
    .Text("Database connection")
    .StartPosition(FormStartPosition.CenterParent)
    .Localize(out var resources)
    .Controls(
        new FlowLayoutPanel()
            .AutoSize(true)
            .FlowDirection(FlowDirection.RightToLeft)
            .Controls(
                cancel = new Button
                {
                    DialogResult = DialogResult.Cancel
                }
                    .AutoSize(true)
                    .Text("Cancel")
                    .Localize(resources, "cancelButton"),
                save = new Button
                {
                    DialogResult = DialogResult.OK
                }
                    .AutoSize(true)
                    .Text("Save")
                    .Localize(resources, "saveButton")))
    .AcceptButton(save)
    .CancelButton(cancel);
```

For data binding, `.Binding(viewModel, vm => vm.Property)` targets `Text`; the target-expression overload supports another property and optional converters. Do not shadow local names in lambda parameters because C# 7.3 rejects it. The target expression must be a direct member access such as `box => box.Checked` because the implementation casts its body to `MemberExpression`. Bindings use `DataSourceUpdateMode.OnPropertyChanged` without formatting and do not add source notifications.

Many event helpers use the `On...` prefix; some use other names, such as `Clicked` on `ToolStripItem`. Verify their callback signature. `.Controls(...)` and `.TableControls(...)` suspend and resume only while adding their children. Use normal WinForms layout, ownership, disposal, event-lifetime, and UI-thread rules elsewhere.

When implementing tables, bindings, or event handlers, read [examples](references/examples.md) for verified call shapes.

## Localize hand-authored UI

Resources are authored in `.resx` files; fluent construction does not generate them. For a `MainWindow` form, provide `MainWindow.resx` and culture variants such as `MainWindow.fr.resx`, embedded under the resource name corresponding to the form's namespace and type. The same approach applies to a `UserControl` or custom control that owns its own resources.

Create one manager for the owning instance and share it with its components:

```csharp
using System.ComponentModel;
using WinFormMarkup.Extensions;

[DesignerCategory("Code")]
public class MainWindow : Form
{
    public MainWindow()
    {
        this
            .Text("Main Window")
            .Localize(out var resources)
            .Controls(
                new Button()
                    .Text("Save")
                    .Localize(resources, "saveButton")
                    .Dock(DockStyle.Bottom));
    }
}
```

- `this.Localize(out var resources)` creates a `ComponentResourceManager` using `this.GetType()` and applies the fixed key `"$this"`. Use it on the owning Form or UserControl, or a custom control with resources for its runtime type.
- `this.Localize("customKey", out var resources)` creates the manager and applies an explicit key.
- `component.Localize(resources, "saveButton")` reuses the manager and applies resources to a `Component`, including controls and `ToolStripItem` instances. Do not create another manager for each child.
- Resource entries identify properties: `$this.Text`, `saveButton.Text`, `fileMenu.Text`. The explicit key does not depend on `Control.Name`; do not assign `Name` merely to make localization work.
- Apply fallback text before `.Localize(...)`. Calls after localization override the corresponding resource values; use that order only for deliberate overrides.
- These methods apply resources immediately. They neither traverse children nor subscribe to culture changes. To change language at runtime, explicitly reapply resources to the relevant components or recreate the view according to the application's design.
- A Designer `Localizable` flag is not required for these calls. What matters is that matching embedded resources exist for the manager's runtime type.

## Verify the result

Before completing the task, review every new or modified markup chain, including nested controls and wrappers:

- Verify that every new or fully migrated code-only Form or UserControl has `[DesignerCategory("Code")]`, no obsolete designer-managed UI construction, and intact hand-authored resources. Check project metadata for conflicting designer subtypes when relevant.
- Check that every fluent call starts on its own indented line, including the first call after a constructor.
- Inspect every `Also` invocation and verify that each operation has no suitable fluent equivalent for that receiver and version. Move available extensions into the chain; replace unnecessary callbacks with object initializers when behavior is unchanged.
- Verify that child composition, event registration, localization order, and retained references remain correct. Recheck formatting after any automated formatter runs.

Passing a build does not replace this style review. Correct violations before reporting completion.

Build for the intended target framework. When Windows UI is available, inspect docking, resizing, localization, and resource lookup. Otherwise, try a compile-only build with `EnableWindowsTargeting=true`, review resource names and control order statically, and report that the UI was not run. Do not migrate unrelated Designer views or add MVVM as part of ordinary markup usage.
