# Images

<img width="234" height="547" alt="image" src="https://github.com/user-attachments/assets/c44d235e-8875-4b35-8156-a664a796781f" />

An **Image** displays a static picture in a tab or a page: a player thumbnail, a game icon, an `rbxassetid` image, Lucent branding, etc.. It can be tinted, made transparent, cropped to part of the picture and scaled in several ways.

## Creating images

```lua
local Image = Tab:AddImage({
    Image = "http://www.roblox.com/asset/?id=91379394635182",
    Transparency = 0,
    TintColor = Color3.new(1, 1, 1),
    RectOffset = Vector2.zero,
    RectSize = Vector2.zero,
    ScaleType = Enum.ScaleType.Fit,
    Height = 200,
})

Image:SetImage(getcustomasset("LucentLib/assets/lucent_logo.png"))
Image:SetTransparency(0.1)
Image:SetTintColor(Color3.fromRGB(255, 200, 200))
```

| Where | What you get |
| ----- | ------------ |
| `tab:AddImage(config)` | An image in the tab's container. |
| `subTab:AddImage(config)` | An image on one sub-tab's page. |
| `box:AddImage(config)` | An image inside a [Dependency Box](Dependency-Boxes). |
| `Lucent.Image.new(parent, config)` | An image in **any** Instance you choose. |

An image is always as wide as its panel. `config` may also be just the image: `Lucent.Image.new(parent, "rbxassetid://123")`.

### Settings

| Setting | Default | Description |
| ------- | ------- | ----------- |
| `Image` | `""` | The picture: an asset id (`12345` or `"12345"`), an `rbxassetid://` or `http://www.roblox.com/asset/?id=` link, or the path `getcustomasset()` returned. An empty string displays nothing. A plain asset id is turned into an `rbxassetid://` link. |
| `Transparency` | `0` | Transparency of the picture, 0 to 1. |
| `BackgroundTransparency` | `0` | Transparency of the dark well behind the picture, 0 to 1. |
| `TintColor` | `Color3.new(1, 1, 1)` | Color the picture is multiplied with. White leaves it untouched. Alias: `Color` |
| `Height` | `200` | Height of the frame in pixels (1 to 2000). |
| `RectOffset` | `Vector2.zero` | Where in the picture the shown part starts, in pixels of the picture. |
| `RectSize` | `Vector2.zero` | Size of the shown part in pixels of the picture. `Vector2.zero` shows all of it. |
| `ScaleType` | `Enum.ScaleType.Fit` | How the picture is scaled inside the frame. An `Enum.ScaleType`, or its name as a string (`"Crop"`). |
| `Callback` | `function() end` | Called with the new image whenever `SetImage` changes it. |
| `Visible` | `true` | Whether the image starts shown. |
| `DependsOn` | `nil` | Shows the image only while a condition is met. See [Dependency Boxes](Dependency-Boxes). |

Wrong types (a text for `Height`, a number for `TintColor`, an unknown `ScaleType` name, etc) raise an error.

## Methods

Everything animates by default. Pass `false` as the last argument to snap instead.

| Method | Description |
| ------ | ----------- |
| `SetImage(image)` | Shows another picture. Runs `Callback` when it's really a different one. |
| `SetTransparency(transparency, animate)` | Sets the picture's transparency. |
| `SetBackgroundTransparency(transparency, animate)` | Sets the transparency of the well behind it. |
| `SetTintColor(color, animate)` | Applies a color tint. Alias: `SetColor`. |
| `SetHeight(height, animate)` | Changes the height. The elements below follow. |
| `SetRectOffset(offset)` | Changes where the shown part starts. |
| `SetRectSize(size)` | Changes the size of the shown part. |
| `SetScaleType(scaleType)` | Changes the scaling. |
| `SetVisible(visible, animate)` | Fades the image out and **gives its space back**, or brings it back. |
| `Destroy()` | Removes the image from the UI. |

The current values are in `image.Image`, `.Transparency`, `.BackgroundTransparency`, `.TintColor`, `.Height`, `.RectOffset`, `.RectSize`, `.ScaleType`, and `.Visible`. `image.Root` is the frame in the panel and `image.Instance` the `ImageLabel`.
