The repository contains **`Lucent.d.luau`**, a definitions file for the [**Luau Language Server**](https://github.com/JohnnyMorganz/luau-lsp). With it, your editor gives you autocomplete, signature help, and type checking for the whole Lucent API.

## Setup (VS Code)

Add the path of the file to your `settings.json`, then reload the language server (Ctrl+Shift+P -> Luau: Reload Language Server):

```json
{
	"luau-lsp.types.definitionFiles": {
		"lucent-ui-library": "C:/path/to/lucent/Lucent.d.luau"
	}
}
```

Every type is a **global type prefixed with `Lucent`**, so nothing collides with Roblox's own types (e.g. Roblox already has a global `Animation` class).

## Using the types

`loadstring` returns `any` for the library and a nullable function, so assert the loader and annotate the result **once**. Everything reached from it is then typed:

```lua
local loader, loadError = loadstring(source, "=Lucent")
assert(loader, loadError)

local Lucent: Lucent = (loader :: any)()
local window = Lucent:CreateNavigation({ Title = "Lucent" }) -- LucentWindow
local tab = window:CreateTab({ Name = "Combat" })            -- LucentTab
```

The definitions use only `export type` aliases, so the file is also valid if your editor analyzes it as a normal module.

## Main types

| Type | Describes |
| ---- | --------- |
| `Lucent` | The library table |
| `LucentNavigationOptions` | Options for `CreateNavigation` |
| `LucentLoaderOptions` | The optional table passed to the loadstring call |
| `LucentWindow` | The core window |
| `LucentTabOptions`, `LucentTab` | Tab creation options and tabs |
| `LucentSubTabOptions`, `LucentSubTab` | Sub-tab creation options and sub-tabs |
| `LucentTabButton`, `LucentTabPanel` | A tab's row and panel |
| `LucentLabel`, `LucentLabelClass` | Labels and the `Lucent.Label` class |
| `LucentDropdown`, `LucentDropdownConfig`, `LucentDropdownClass`, `LucentDropdownDivider` | Dropdowns and the `Lucent.Dropdown` class |
| `LucentDependencyBox`, `LucentDependencyBoxConfig`, `LucentDependency`, `LucentDependsOn`, `LucentDependencyCondition` | Dependency boxes and the `DependsOn` setting |
| `LucentKeyPicker`, `LucentKeyPickerConfig`, `LucentKeyPickerMode`, `LucentKeyPickerClass`, `LucentKeybindMenu` | Keybinds, the `Lucent.KeyPicker` class, and the Keybind Menu |
| `LucentColorpicker`, `LucentColorpickerConfig`, `LucentColorpickerHSV`, `LucentColorpickerSetOptions`, `LucentColorpickerClass` | Colorpickers and the `Lucent.Colorpicker` class |
| `LucentSlider`, `LucentSliderConfig`, `LucentSliderClass` | Sliders and the `Lucent.Slider` class |
| `LucentInput`, `LucentInputConfig`, `LucentInputClass` | Inputs and the `Lucent.Input` class |
| `LucentToggle`, `LucentToggleConfig`, `LucentToggleClass` | Toggles and the `Lucent.Toggle` class |
| `LucentButton`, `LucentButtonConfig`, `LucentButtonClass` | Buttons and the `Lucent.Button` class |
| `LucentDivider`, `LucentDividerClass` | Dividers and the `Lucent.Divider` class |
| `LucentImage`, `LucentImageConfig`, `LucentImageClass` | Images and the `Lucent.Image` class |
| `LucentSearch`, `LucentSearchConfig`, `LucentSearchResult`, `LucentSearchPosition` | The global search bar (`window.Search`) and its `Search` option of `CreateNavigation` |
| `LucentQuality` | `"High"` or `"Low"`, for `Lucent:SetQuality` and the `Quality` option |
| `LucentNotification`, `LucentNotificationConfig`, `LucentNotificationClass`, `LucentNotifier`, `LucentNotifySide`, `LucentNotifyPriorities`, `LucentNotifyCloseMethod`, `LucentNotificationsOptions` | Notifications, `Lucent:Notify`, and the `Lucent.Notifier` manager |
| `LucentDialog`, `LucentDialogConfig`, `LucentDialogButtonConfig`, `LucentDialogButtonVariant`, `LucentDialogCloseReason` | Dialogs and `window:AddDialog` |
| `LucentSettings`, `LucentSettingsConfig` | Settings and `element:AddSettings` |
| `LucentTheme`, `LucentThemeKey`, `LucentThemeOverrides`, `LucentLayout` | Theme API, valid keys, overrides table and layout metrics |
| `LucentAnimation`, `LucentAnimationPreset` | Animation helpers and preset names |
| `LucentGlass`, `LucentGlassHandle`, `LucentGlassOptions`, `LucentChipOptions` | Glass helpers |
| `LucentIcons`, `LucentIcon`, `LucentIconSource`, `LucentIconSpec`, `LucentIconProperties` | Icon system |
| `LucentEffects`, `LucentNativeBlur`, `LucentParticles`, `LucentDepthKind`, and their options | [Effects](Effects) |
| `LucentBlur`, `LucentChevron` | Blur controller and chevron |
| `LucentSignal<T...>`, `LucentConnection` | Events |
| `LucentToggleKey` | `Enum.KeyCode`, `string` or `false` |

## Benefits worth knowing

- **Theme keys are typed**: `Theme.Set("Acent", ...)` is flagged in your editor even though Lucent itself accepts any key at runtime.
- **Icon sources are typed** as a string, number or `LucentIconSpec`.
- **Signals are generic**: the callback parameters of `window.VisibleChanged:Connect(...)` are inferred.

## Tips

- The path in `settings.json` must point at the file on **your** machine.
- Reload the editor window after changing the setting.
- Keep your copy of `Lucent.d.luau` in step with the library version you load, so the types match the API.
