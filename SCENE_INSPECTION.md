# Scene inspection integration

The interface now creates a unique named-pipe name on each Play and passes it in
`MG_INTERFACE_INSPECTION_PIPE`. The game-side bridge is the pipe server; the Rust
interface retries connecting and stores the latest snapshot in
`GameRunner::inspection_state()`. Stop, exit, and replay discard the old session.
The workspace sidebar displays the live entity tree and read-only properties.
Games without the bridge still run normally.

## Compilation gate

Inspection is compiled when `Configuration=Debug`, using the standard C#
`DEBUG` compilation symbol. The interface launches
`dotnet run --configuration Debug`; no additional MSBuild opt-in is required.
Rider's normal Debug solution configuration therefore includes editor sources
for navigation, code analysis, and debugging.

Debug builds include inspection. Release builds always omit it. Disabled builds exclude all
`**/*.editor.cs` sources, including the public debug-window
API and context, and preprocessor-strip scene bridge fields, the publishing
method, the renderer hook, and bridge cleanup. Scene/rendering APIs and general
entity metadata remain available across configurations.

Enabled builds still require `MG_INTERFACE_INSPECTION_PIPE` at runtime. Without
that environment variable, no transport starts. Thus normal standalone launches
of a Debug binary also create no connection. Build Release before packaging;
running an existing Debug binary with --no-build does not strip code.

## Adapting a game

These snippets are instructions; ChuzzleClone was not modified.

```csharp
using mgcore.Rendering;

private readonly RenderScene _scene = new();
```

After constructing the game's entities (for ChuzzleClone, after Grid.Initialize):

```csharp
_scene.AddWorld(_grid.GetGrid());
```

In Draw, after clearing the graphics device:

```csharp
_renderer.DrawScene(_scene);
```

Dispose the scene when the game is disposed:

```csharp
protected override void Dispose(bool disposing)
{
    if (disposing) _scene.Dispose();
    base.Dispose(disposing);
}
```

Use AddUI for screen-space roots. WorldTransform defaults to Matrix.Identity.
Only parentless nodes can be registered; a root cannot be added twice in a scene.
Remove a root from the scene before attaching it to another entity. Descendants
are discovered recursively, including nodes with no texture. Removing a root
removes its subtree from snapshots, without destroying game objects. Detached,
unregistered entities are outside the scene. Scene mutation, rendering,
and scene disposal should happen on the game thread. Assign DebugName for useful
labels. IDs are stable for an object's lifetime, and change across game runs.

The old DrawWorld/DrawUI APIs remain available. The bridge does not automatically
capture their arguments; DrawScene automatically publishes the registered scene.

## Protocol and lifecycle

Version 2 uses UTF-8 JSON followed by newline, with a maximum frame size of 8 MiB.
Each full sceneSnapshot includes sequence, ordered worldRoots/uiRoots, a 16-number
worldTransform (M11 through M44), and a flat ordered entity array. Each entity has
id, parentId, name, pass, children, position, worldPosition, color, sourceRectangle,
origin, scale, effects, layerDepth, tags, components (component key to its JSON
value; unserializable values are reported as a string), and nullable texture
metadata (name/dimensions).
Texture pixels and graphics resources are not serialized.

Publishing is throttled to 100 ms by default and skipped without a connection.
Snapshots are copied on the game thread. A bounded background queue drops older
pending snapshots when the receiver is slow. The pipe is restricted to the current
OS user. Disconnect clears the interface's snapshot; the server accepts another
connection. The duplex pipe carries scene snapshots and entity-selection commands.
GameHost.Run creates the bridge when inspection is enabled and the environment
variable is present. RenderScene borrows that bridge; the host closes it when Run
exits. Games calling game.Run directly retain the older scene-owned bridge,
created on the first DrawScene and closed on scene disposal. Outside the
interface, no transport starts. Use one active inspected
scene per run; dispose it before switching scenes. The Rust receiver is Windows-specific.

## Entity browser

Press Play to see the registered scene in the workspace sidebar. World and UI
roots appear in separate groups. Click an entity's name to select it; click its
arrow to expand or collapse children. Names come from DebugName, with a short ID
fallback. The total includes descendants and textureless containers.

The read-only inspector shows name, ID, parent, render pass, local/world position,
color, source rectangle, origin, scale, sprite effects, layer depth, texture
metadata, tags, and components. Selection and collapsed branches survive snapshot updates. Removed
entities lose selection; disconnect, Stop, and replay clear old state. The sidebar
contains only hierarchy in the top half and selected-entity properties in the
bottom half, separated by a divider. The bottom half stays blank until selection.
Both halves scroll independently; theme colors and typography apply live.

## Selection highlighting (development only)

Clicking an entity sends a UTF-8 newline-delimited command on the same pipe:

```json
{"version":2,"type":"selectEntity","entityId":"entity-guid"}
```

Use a null entityId to clear selection. Command frames are bounded to 4 KiB;
malformed or unsupported commands are ignored. Commands are sent off the UI thread,
with partial writes handled and the latest selection retained. The game receives
only the ID on its background thread and resolves it against the active scene on
the game thread. Each sceneSnapshot includes selectedEntityId as an acknowledgment
of the currently resolved selection. Unknown or removed IDs draw no outline.

After rendering the scene, mgcore draws a two-pixel red outline over the selected
sprite, using its scaled source size, composed world position, and scaled origin. World entities
use WorldTransform; UI entities use screen space. Textureless containers outline
their drawable descendants; empty containers show a small square at their pivot.
The outline follows moving and animated entities without more commands. Disconnect
clears game selection; Stop/replay discard the entire inspection session.

The command receiver, scene selection lookup, bounds helper, outline method, and
pixel texture are all guarded by DEBUG (or excluded editor
sources). They are absent from all Release builds. ChuzzleClone
needs no additional changes beyond the existing DrawScene integration.

For manual verification, select sprites and containers, change selections, and
check that outlines follow moving entities and disappear on disconnect or Stop.

## Debug windows

Launch through `mgcore.GameHost.Run(game)` to enable debug-window requests.
After Play, the interface automatically sends this command once per connection:

```json
{"version":2,"type":"loadDebugWindows"}
```

The host queues discovery on the game thread. It scans the game's assembly for
public, concrete `[DebugWindow("Title")]` classes implementing `IDebugWindow`
with public parameterless constructors. Each Build receives a fresh
DebugWindowBuilder and the session's DebugContext. GetGame<T>() returns the
existing game instance. All controls require IDs unique within their
window. Callbacks stay in C#.

The response is a newline-delimited JSON frame on the same duplex pipe:

```json
{"version":2,"type":"debugWindows","revision":1,"windows":[{"id":"ChuzzleClone.GameplayDebugWindow","title":"Gameplay","revision":1,"dynamic":false,"elements":[{"id":"game","type":"label","text":"Running: Chuzzle Clone"},{"id":"hello","type":"button","text":"Write test message"}]}],"errors":[]}
```

The interface stores the catalog and logs the count, titles, and individual
discovery errors. ChuzzleClone includes GameplayDebugWindow as an example.
Discovery runs once per game run, on the first load request during Update after
game initialization. Subsequent requests resend the same catalog without
constructing windows or calling Build again. Disconnect and Stop discard the
interface's catalog; reconnect requests the cached catalog. Replay creates fresh
window instances and context. The catalog has its own
bounded outgoing slot so scene snapshots cannot overwrite the response.

The right sidebar contains a window dropdown, followed by the
selected window's scrollable canvas. The first discovered window is selected
automatically. Stop or disconnect clears selection. Labels show their text as
captured when the catalog was built.
Discovery errors appear in both the sidebar and console.

Clicking a button sends:

```json
{"version":2,"type":"invokeDebugButton","revision":1,"windowId":"ChuzzleClone.GameplayDebugWindow","controlId":"hello"}
```

Button commands are bounded to 4 KiB, with at most 256 queued in the interface.
The game queues callbacks for its Update thread, rejects old catalog revisions
and unknown control IDs, and logs exceptions without stopping subsequent
commands. Button actions do not automatically rescan windows or update label
snapshots. Replay the game to rebuild them. Hot-reload edits do not trigger
discovery; restart the game to reliably update window definitions and helpers.

The builder also supports separators and checkboxes:

```csharp
ui.Separator("options");
ui.Checkbox("verbose", "Verbose logging", false,
    enabled => Console.WriteLine($"Verbose logging: {enabled}"));
```

A separator has type `separator`. A checkbox has type `checkbox` and a boolean
`value` in its schema. Changing a checkbox sends:

```json
{"version":2,"type":"setDebugCheckbox","revision":1,"windowId":"ChuzzleClone.GameplayDebugWindow","controlId":"verbose","value":true}
```

The callback runs on Update. On success, the cached control value changes and
the game sends the catalog again with the same revision. Build and discovery
do not run again. If the callback throws, the previous displayed value is
returned and the error is logged; game state is not rolled back automatically.

Checkboxes display the last confirmed value and wait for confirmation before
accepting another change. If the game does not respond within five seconds,
they become available again. Changes made elsewhere in the game are not polled
back into these controls. Replay rebuilds the initial values.

ChuzzleClone's Gameplay window includes a separator and **Verbose logging**
checkbox. Toggle it on/off and check the console for `True` / `False`, then
Stop and Play to confirm it resets to unchecked.

Test Play (expect `Debug windows loaded: 1 found (Gameplay)`), open the dropdown, and click
**Hello** (expect `[Gameplay debug] Button callback executed.` in
the console). Then check entity selection, Stop, and
Play again. The public authoring API, discovery, callbacks, and transport are
all Debug-only and absent from Release assemblies.

### Revisions and dynamic windows

Protocol version 2 gives each window its own `revision`. Button and checkbox
commands carry the revision of the window they came from, and the game rejects
a command whose window has been rebuilt since. Rebuilding one window therefore
never invalidates clicks in another. The catalog's top-level `revision` changes
only when windows are discovered; the interface logs "Debug windows loaded"
only then.

Mark a window `[DebugWindow("Title", Dynamic = true)]` to rebuild it while the
game runs. A dynamic window is rebuilt and resent right after one of its own
controls runs, and whenever game code calls `context.Refresh<T>()`:

```csharp
[DebugWindow("Status", Dynamic = true)]
public sealed class StatusWindow : IDebugWindow
{
    public void Build(DebugWindowBuilder ui, DebugContext context) =>
        ui.Label("scene", $"Active scene: {context.GetGame<Game1>().Scenes.Active?.Name}");
}

// Elsewhere, on any thread:
context.Refresh<StatusWindow>();
```

Refresh requests are combined and applied on Update, at most 20 times per second.
Calling `Refresh` for a window that is not dynamic throws; before the windows are
loaded or after the session ends it does nothing. The window instance is kept
for the whole run, so fields hold state between builds. If a rebuild throws, the
last good version stays visible and the error is shown in the sidebar and console
until a later rebuild succeeds. Non-dynamic windows behave as before: built once
per run, with checkbox values updated in place.

### Text, number and select controls

```csharp
ui.TextInput("name", "Name", _name, text => _name = text, placeholder: "Entity name", maxLength: 32);
ui.IntInput("tiles-x", "Tiles in X", _tilesX, value => _tilesX = value, min: 1, max: 64);
ui.NumberInput("speed", "Speed", _speed, value => _speed = value, min: 0, max: 5, step: 0.25);
ui.Select("texture", "Texture", textureNames, _selected, index => _selected = index);
```

- **TextInput** (`textInput`: `textValue`, `placeholder`, `maxLength`; at most
  512) sends its text when Enter is pressed or the field loses focus. Escape
  restores the confirmed text. The field never accepts more than `maxLength`.
- **NumberInput / IntInput** (`numberInput`: `number`, `min`, `max`, `step`,
  `integer`) shows a text field between - and + step buttons. Typed values are
  sent on Enter or focus loss; text that is not a number is reverted and logged.
- **Select** (`select`: `options`, `selected`, -1 for none) shows the current
  option; clicking opens the list.

The game validates every value before the callback runs: numbers are clamped to
min/max and rounded for IntInput, a select index must be in range, and text must
fit `maxLength`. Invalid values are rejected and logged. Like checkboxes, these
controls wait for the game's confirmation before taking another change. In a
dynamic window a change rebuilds the window; otherwise the cached value updates
in place. Commands mirror `setDebugCheckbox`, with a typed `value`:

```json
{"version":2,"type":"setDebugText","revision":4,"windowId":"Game.Window","controlId":"name","value":"Rock"}
{"version":2,"type":"setDebugNumber","revision":4,"windowId":"Game.Window","controlId":"speed","value":1.75}
{"version":2,"type":"setDebugSelect","revision":4,"windowId":"Game.Window","controlId":"texture","value":2}
```

### Text styling and layout

Labels, buttons, and checkboxes accept optional `fontSize` and `color` arguments.
Sizes use logical pixels; colors use `#RRGGBB`. Omitted options inherit the theme.
Checkboxes show only the check indicator and text, without a button background.

```csharp
ui.Label("title", "Gameplay tools", fontSize: 20, color: "#F4C95D");
ui.Label("subtitle", "Debug options", fontSize: 12, color: "#9AA4B2");
ui.Space("title-gap", 12);
ui.Row("actions", row =>
{
    row.Button("hello", "Hello", () => Console.WriteLine("Hello"));
    row.Button("status", "Status", () => Console.WriteLine("Status"), color: "#F4C95D");
}, gap: 8);
```

`Row` lays out its children horizontally, centers them vertically, and wraps at
the sidebar edge. Its `gap` defaults to 8. Rows may nest up to 16 levels, and IDs
remain unique throughout the whole window. Callbacks work inside nested rows.
Do not retain the row builder after its callback returns.

`Space(id, size)` adds an extra fixed spacer to the canvas or a row; the usual
canvas/row gap still applies around it. Its default size is 8. Font sizes must be
finite and between 1 and 128; gaps between 0 and 256; spacer sizes between 0 and
4096. Invalid values report a window build error.

The schema adds optional `fontSize`, `color`, `size`, `gap`, and `children` fields.
Rows have type `row` and an ordered children array; spacers have type `space`.
Checkbox acknowledgments update nested values without changing styles or layout.
Replay the game to see authored style/layout changes.

Name game debug-window files `*.editor.cs`, for example
`GameplayDebugWindow.editor.cs`. These files need no `#if` wrapper. Add this
rule to each game project's `.csproj` (ChuzzleClone already includes it):

```xml
<ItemGroup Condition="'$(Configuration)' != 'Debug'">
    <Compile Remove="**/*.editor.cs" />
</ItemGroup>
```

mgcore uses the same suffix rule for all entirely editor-only sources, including
those in its Inspection and Debugging folders. Folder names do not control
compilation. Files shared with production (GameHost.cs, Renderer.cs, and
RenderScene.cs) keep `#if DEBUG` around editor-specific sections.
Project-reference rules do not propagate to the referencing
game, so each game needs the rule too. Use the explicit `.editor.cs` suffix;
files merely ending in `Editor.cs` do not match it. Keep editor-only helper
classes in these files as well to exclude them from production assemblies.

For optional debug code inside otherwise production source files, use
`#if DEBUG` / `#endif`; the SDK defines DEBUG in standard Debug builds.
`GameHost.Run` remains available
in every configuration and simply runs the game when inspection is disabled.

