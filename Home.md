### Welcome to the Multilanguage wiki!

This will teach you how to use the Multilanguage

## Example code

```lua
-- The current language of the mod, you can also get the language from Multilanguage.language
Mod.language = nil

function Mod.onLanguageSet(language)
    -- This is called when a language is set
    Mod.language = language
end

function Mod:init()
    print("Loaded "..self.info.name.."!")

    -- You have to do this in :init, because the Multilanguage globals aren't there before :init, only in :init
    Mod.languages = {
        Language("assets/lang/en.json"), -- You can add as many languages as  you like
        Language("assets/lang/pt-br.json"),
        EsperantoLanguage("assets/lang/eo.json"),

        -- Language({"languageName": "You can also use tables!", "languageFlag": "kristal/starwalker"})
    }

    function Mod:postInit()
        Multilanguage:openMenu(Mod.languages, Mod.onLanguageSet)
    end
end
```


_... So, what does this all mean?_

`Mod.onLanguageSet` will be called when the player selects a language, this is because it is the fallback in `Multilanguage:openMenu` (`Mod:postInit`)

The languages are from the .json files, they are from **YOUR mod's** folder, not the library.
You can also use tables on the Language class
