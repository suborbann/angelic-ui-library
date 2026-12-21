# angeli.cc UI Library

A single-file UI library based on Dollarware (by topit).

## Loading

```lua
local ui = loadstring(readfile('angeli.cc.lua'))({ rounding = true, menuKey = Enum.KeyCode.RightShift })
```

| Option | Description |
|---|---|
| `rounding` | Rounded corners |
| `smoothDragging` | Smooth window dragging |
| `theme` | `cherry`, `orange`, `lemon`, `lime`, `raspberry`, `blueberry`, `grape`, `watermelon` |
| `accentColor` | Accent color (`Color3`), white by default |
| `menuKey` | Key that shows or hides the menu |

## Structure

```lua
local window  = ui.newWindow({ text = 'Title', resize = true, size = Vector2.new(500, 350) })
local menu    = window:addMenu({ text = 'Main' })
local section = menu:addSection({ text = 'Name', side = 'left', showMinButton = true })
```

`newWindow` also accepts `position`, `icon` and `showAppearanceSettings` (set it to `false` to remove the Settings tab).
`side` can be `left`, `right` or `auto`.

Window methods: `setTitle`, `setIcon`, `setPosition`, `setSize`, `setVisible`, `minimize`, `destroy`.

## Elements

| Method | Main settings | Value |
|---|---|---|
| `addToggle` | `state` | boolean |
| `addButton` | `style = 'small' / 'large'` | none |
| `addLabel` | `center`, `dim` | none |
| `addSlider` | `min`, `max`, `step`, `value` | number |
| `addDropdown` | `options`, `default`, `placeholder` | string |
| `addMultiDropdown` | `options`, `default`, `placeholder` | list of strings |
| `addColorPicker` | `color` | Color3 |
| `addTextbox` | `onSubmit` | string |
| `addHotkey` | `bind`, `control` | KeyCode |

Every element accepts `text` and `flag`. Interactive elements also accept `tooltip`.

A callback can be passed as the second argument or as `callback` in the settings (hotkeys have no callback).

For textboxes, `callback` runs on every text change, while `onSubmit` runs when the textbox loses focus.

## Element methods

- `get()` and `set(value)`: read or change the value.
- `setVisible(bool)`: show or hide the element.
- `remove()`: delete the element.
- Dropdowns: `addOption`, `removeOption`, `setOptions`, `open`, `close`.
- Toggles: `enable`, `disable`, `toggle`.

## Library functions

| Function | Description |
|---|---|
| `ui.getFlag(name)` | Returns the value of a flagged element |
| `ui.setFlag(name, value)` | Sets the value of a flagged element |
| `ui.saveConfig(name)` | Saves all flags, returns `ok, err` |
| `ui.loadConfig(name)` | Loads a saved config, returns `ok, err` |
| `ui.notify(settings)` | Shows a notification |
| `ui.toast(title, message, duration)` | Short form of `notify` |
| `ui.connect(signal, fn)` | Connection that is disconnected on unload |
| `ui.onUnload(fn)` | Runs `fn` when the UI is destroyed |
| `ui.destroy()` | Unloads the UI |
| `ui.setVisible(bool)` | Shows or hides all windows |
| `ui.setMenuKey(keyCode)` | Changes the menu key |
| `ui.setAccentColor(color)` | Changes the accent color |

Configs require the executor's file functions (`writefile`, `readfile`, `isfile`, `makefolder`, `isfolder`).

## Notifications

```lua
ui.notify({ title = 'Title', message = 'Text', duration = 3 })
```

## Limitations

- Sliders and the color picker are built for a mouse and do not support touch.
- Named themes do not keep their own accent color. Use `accentColor` instead.
