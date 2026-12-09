# Lured.lua

A Roblox UI library with movable panels, keybinds, themes and saved configs.
Icons are resolved through [Molto](https://molto.pages.dev/).

## Getting started

```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/viseamn/Lured.lua/main/Example.lua"))()
```

Or start with a window and add what you need:

```lua
local repo = "https://raw.githubusercontent.com/viseamn/Lured.lua/main/"
local Library = loadstring(game:HttpGet(repo .. "Library.lua"))()

local Window = Library:CreateWindow({
    Title = "Lured.lua",
    Size = Vector2.new(640, 460),
    Layout = "Left bar",
    MenuKey = Enum.KeyCode.RightShift,
})
```

## Files

```
Library.lua        the UI library
ThemeManager.lua   theme save / load / apply
SaveManager.lua    config save / load / autoload
Example.lua        full reference build
```

## Icons

Every icon name goes through Molto's registry (`lucide` provider by default).
`setIcon` fetches `{ Url, ImageRectSize, ImageRectOffset }` and applies it to the
`ImageLabel`. If Molto is unreachable it falls back to the bundled atlas, so the
UI still renders offline.

Names used in the demo: `house`, `binoculars`, `globe`, `settings`, `cpu`,
`shopping-bag`, `search`, `sliders-horizontal`, `layout-grid`, `info`, `palette`,
`check`, `chevron-down`, `bell`, `bell-off`, `keyboard`, `copy`, `arrow-left-right`.

Override the registry source with:

```lua
Library.MoltoSource = "https://molto.pages.dev/source.lua"
```

## License

See [LICENSE](LICENSE).
