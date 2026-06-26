# ZynDev0 Brainrot Scripts
A polished black & white glowing UI for reporting and loadstring support.
To suggest games, report bugs, etc. Join https://github.com/zyndev0/zyndevbrainrotscripts/issues
## Last update 25/06/2026 {DD/MM/YYYY}

This is an open source little project I made for a bunch of shitty brainrot games. Don't take it too serious lads

https://github.com/zyndev0/zyndevbrainrotscripts

```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/zyndev0/zyndevbrainrotscripts/refs/heads/main/src/init.lua"))()
```

## Adding Custom Games
1. Put `getgenv().FileScripts = true` before the loadstring.
2. In your executors workspace folder, open the ZynDevBrainrotScripts folder and make a new .lua file.
3. Name it the place id of the game it supports, for example: `12345678910.lua`
4. Enjoy!

## Custom Game Template
```lua
-- game name

return function(section)
    local elements = loadstring(game:HttpGet(getgitpath("src").."elements.lua"))()

    elements:Label("This is a Label", section)

    elements:Toggle("This is a Toggle", section, false, function(bool)
        if bool then
            print("Enabled!")
        else
            print("Disabled.")
        end
    end)

    elements:Button("This is a Button", section, function()
        print("Clicked!")
    end)

    elements:Textbox("This is a TextBox, section, "", function(str)
        print("Typed: "..str)
    end)
end
```

