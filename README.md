# Atlanta UI

This standalone fork starts from the supplied `atlanta gg ui.txt` release, which identifies itself as raeleigh. The first commit preserves that release with the working font URL. No upstream repository or license was identified in the supplied file. Credit for the original UI belongs to its authors.

## Running the library

Run `Atlanta.lua` directly for the original demo. Insert toggles the menu. The demo includes the original configuration and server controls. To load just the library from a local copy in a compatible Roblox executor workspace, use the following.

```lua
local library = assert(loadstring(readfile("Atlanta.lua")))("library")
local window = library:window({name = "Atlanta"})
local tab = window:tab({name = "Main"})
local section = tab:column():section({name = "Options"})
section:toggle({name = "Enabled", flag = "enabled", callback = print})
tab.open_tab()
```

The supplied library depends on executor file and custom asset APIs. It requires a network connection on the first run to fetch [fs Tahoma 8px](https://github.com/i77lhm/storage/blob/9010ac4b563169d4e83126ab90e32796778a8570/fonts/fs-tahoma-8px.ttf). The font binary is not bundled.

## Theme presets

Open **Style → Theme** and select a swatch. Hover to read its name. The underline marks the active palette. Select the first swatch to restore Atlanta. Adjusting an individual color shows **Custom** until the colors match a preset again.

Each palette coordinates the accent, glow, gradient, borders, text and text outline. Applying one stops rainbow cycling for those colors. Saved configurations store the individual colors.

| Palette | Accent | Palette | Accent |
| --- | --- | --- | --- |
| Glacier | `#74DDFF` | Ember | `#FF914A` |
| Cobalt | `#719FFF` | Gold | `#FFD253` |
| Ultraviolet | `#B18AFF` | Toxic | `#BCFA45` |
| Orchid | `#EC82FF` | Emerald | `#44F399` |
| Bubblegum | `#FF78B5` | Aquamarine | `#36F6E1` |
| Crimson | `#FF5269` | Platinum | `#F2F5FF` |
| Bordeaux | `#B14C71` | Atlanta | `#6078BE` |

After creating a window, call `library:apply_preset("Ultraviolet")` to select a palette or `library:apply_preset("Atlanta")` to restore the original.

## Text rendering

Use **Style → Other → Control Size** to adjust the panels, checkboxes, sliders, dropdowns, buttons and row spacing. Level 12 gives the original dimensions. Level 13 is the default. All four levels keep Tahoma at native 12px.


At the original 12px size, a standard space advances 160 font units, or 2.5 screen pixels. Words following an odd number of spaces can start between pixels. The fork uses 192 units (3 pixels) in a separate local font cache under `raeleigh/fonts`. It retains the glyph shapes, weight, colors, outlines and existing layout. Text may occupy half a pixel more per space. The original font files remain untouched.

The fix targets the supplied font version at native scale. Fractional UI scaling or resizing a screenshot can still soften text. The original demo and existing ESP project are independent.

## Verification

At 12px, measure `AA` and the same letters separated by 20 spaces with Roblox TextService. The difference should be 60px. The live test measured 14px and 74px. Check the words after spaces in “Enable ESP”, “Fill Opacity (%)” and “Player ESP” at native resolution.
