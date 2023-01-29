# The language class

_File:_ [language.lua](https://github.com/PurpuroNovo/Multilanguage/blob/master/scripts/class/language.lua)

The language class is very simple, it accepts a `path`, the `path` can be a table or string
* If it is a string, it will treat it as a file path, it will get that path **from your mod** and set the `data` to the decoded JSON
* If it is a table, it will set `data` to that table

`name` is the Name of the language
`flag` is the image of the language

#

You can get text from the Language, you call `Language:get`
* `Language:get` accepts a `path` (string) and a `options` (table, optional)

You can set `options.type` to `"string"` or `"number"` to force a those types on it


```lua
MyLanguage:get("coolNumber", {type = "number"})
```

You can also add your own options in custom languages.

# Custom Languages

_File:_ [esperantoLanguage.lua](https://github.com/PurpuroNovo/Multilanguage/blob/master/scripts/class/esperantoLanguage.lua)

Esperanto has its own custom language, because Kristal's default font does not support Esperanto's characters

**This is Esperanto without the custom language**

![Esperanto without the custom language](https://raw.githubusercontent.com/PurpuroNovo/Multilanguage/master/wiki/esperanto_broken.png)

**This is Esperanto with the custom language**

![Esperanto with the custom language](https://raw.githubusercontent.com/PurpuroNovo/Multilanguage/master/wiki/esperanto_fix.png)

The custom language swaps fonts every Esperanto character

#

You can use custom languages to modify 1 language

This custom language reverses the characters from the string

```lua
---@class CustomLanguage: Language
---@overload fun(path: string|table, name?: string, flag?: string): CustomLanguage
local CustomLanguage, super = Class(Language)

---@param path string
---@param options? table
---@nodiscard
function CustomLanguage:get(path, options)
    local options = options or {}
    local result = super.get(self, path, options)

    if type("result") == "string" and options.reverse ~= false then
        result = string.reverse(result)
    end

    return result
end

return CustomLanguage
```