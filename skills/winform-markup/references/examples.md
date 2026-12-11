# Examples

## Code-only form

Apply the attribute to the class, not the constructor. It instructs the IDE to treat the view as code; runtime UI construction and localization remain unchanged.

```csharp
using System.ComponentModel;
using System.Windows.Forms;
using WinFormMarkup.Extensions;

[DesignerCategory("Code")]
public class MainWindow : Form
{
    public MainWindow()
    {
        this
            .Text("Main Window")
            .Controls(
                new Button()
                    .Text("Save")
                    .Dock(DockStyle.Bottom));
    }
}
```

The same attribute applies to a code-only UserControl. For partial classes, declare it only once on the primary class declaration.

If Visual Studio still uses a conflicting project-level designer subtype, an SDK-style project with implicit compile items can override that file's metadata:

```xml
<ItemGroup>
    <Compile Update="MainWindow.cs">
        <SubType>Code</SubType>
    </Compile>
</ItemGroup>
```

For projects with explicit compile items, change the existing item's subtype instead. Do not change unrelated designer-managed views or remove hand-authored localization resources.

## Table layout

`TableLocation` takes column, row, then control; its spanning overload takes column span and row span before the control.

```csharp
new TableLayoutPanel()
    .TableLayout(2, 2, autoSize: false)
    .ColumnStyles("*|100%")
    .RowStyles("*|100%")
    .TableControls(
        new TableLocation(0, 0,
            new Label()
                .Text("Name")),
        new TableLocation(1, 0,
            new TextBox()
                .Dock(DockStyle.Fill)),
        new TableLocation(0, 1, 2, 1,
            new FlowLayoutPanel()
                .AutoSize(true)));
```

## Binding

The overloads take the source, source expression, then optional target expression.

```csharp
new TextBox()
    .Binding(viewModel, vm => vm.Name);
new CheckBox()
    .Binding(viewModel, vm => vm.Enabled, box => box.Checked);
```

## Events

Some event helpers receive only the typed sender; others also receive event data.

```csharp
new Button()
    .Text("Save")
    .OnClick(button => Save());

new TextBox()
    .OnKeyDown((textBox, args) => HandleKey(args.KeyCode));
```

## Required style: counterexamples

Do not generate this compact construction:

```csharp
// Incorrect
new Button().Text("Save").AutoSize(true);
```

Use one fluent call per line, including short chains:

```csharp
new Button()
    .Text("Save")
    .AutoSize(true);
```

Do not hide supported operations in `Also`:

```csharp
// Incorrect
new Button()
    .Also(button =>
    {
        button.Text = "Save";
        button.AutoSize = true;
        button.OnClick(_ => Save());
    });
```

Use the available extensions directly:

```csharp
new Button()
    .Text("Save")
    .AutoSize(true)
    .OnClick(_ => Save());
```

An unsupported event subscription may remain in `Also`. In the current library, the following uses the typed `ToolStripItem.Clicked` extension directly, while preserving the unsupported `TextChanged` subscription:

```csharp
new ToolStripStatusLabel("Ready")
    .Also(label => label.TextChanged += HandleTextChanged)
    .Clicked(label => HandleClick(label));
```
