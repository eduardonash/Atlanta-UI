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

## Text rendering

At the original 12px size, a standard space advances 160 font units, or 2.5 screen pixels. Words following an odd number of spaces can start between pixels. The fork uses 192 units (3 pixels) in a separate local font cache under `raeleigh/fonts`. It retains the glyph shapes, weight, colors, outlines and existing layout. Text may occupy half a pixel more per space. The original font files remain untouched.

The fix targets the supplied font version at native scale. Fractional UI scaling or resizing a screenshot can still soften text. The original demo and existing ESP project are independent.

## Verification

At 12px, measure `AA` and the same letters separated by 20 spaces with Roblox TextService. The difference should be 60px. The live test measured 14px and 74px. Check the words after spaces in “Enable ESP”, “Fill Opacity (%)” and “Player ESP” at native resolution.
