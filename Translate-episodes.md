# [This article is WIP]

Since the TheXTech version 1.3.6.1 it's possible to translate episodes and even single levels into other languages! As well, as game itself can be translated into multiple languages!

While the engine itself can be translated via [WebLate platform](https://hosted.weblate.org/projects/thextech/), to make translation for levels and episodes, you are required to do all the work locally: the (currently in-development) program called [Moondust Translator](https://github.com/WohlSoft/Moondust-Project/tree/wip-translator) should help you to do the work easier.

# Translation of texts
The translation system is non-destructive: you don't even required to edit level, world and LunaScript files (such as `lunadll.txt` and `lunaworld.txt`) in order to translate them: you need to create the `i18n` sub-directory at your episode (or at your level's data directory), and create new JSON file named `translation_XXXX.json` (where `XXXX` - should be a language code, for example: `fr` or with a country code `zh-cn`) that will contain the list of translation strings. Once the **Moondust Translator** program will be released, the whole work will go much easier.

## There are two types of translations supported:
- **"By item array index"** - Every string will be assigned to the array index of the object in the level or world files. This way allows you to make fully non-destructive translations for existing episodes that not intended to be edited in the future (the big majority of old episodes). However, this method is bad for actively development episodes which may easily break all linkings of trasnated strings or confuse them.
- **The Tr-ID** - That means, levels and worlds by theme selves will don't contain actual strings, instead, they will contain a special key strings that will be used to dynamically assign the translation string. This method allows you to share the same string between multiple objects in the level or world, and guarantees that you will never break or confuse linking of translated strings by editing of levels/worlds/scripts. However, until Moondust Editor will be updated, it won't show you actual strings, and will show the TR-ID keys only.

# Translation of pictures
You also can provide alternative resources for your language, such as pictures, for example, if they contains a text that you also want to translate.
You can make the `i18n/XXXX/` (where `XXXX` - should be a language code, for example: `fr` or with a country code `zh-cn`) at your episode (or at your level's data directory) where you can put alternative variants of custom graphics where you can make a translated text or something also you want to change in order to localise the thing.

# Specification of translation JSON files

**[THIS SECTION IS INCOMPLETE]**

This is the specification of translaion JSON files that you can use for various purposes like implementing helper tools or just compose them manually. There are two types of translation files: the meta-file (usually ends with `_origin.json`) that contains a lot of extra meta-data such as dialogue chains, translation project settings, various commentaries, preserved stuff, etc.; and the translation file that only contains translated strings and assignment key.
## Root
- `" episode_title"` - (Note: it MUST begin with a space) - the translated title of the episode. Why it must begin with a space? It's a workaround to force it being always first in the file to simplify it's retrieving during the episodes list menu building in the game itself.
- `" episode_world"` - (Note: it MUST begin with a space) - the filename of the world file - it's used to figure for which of many world map files this translation is related as there is possible to have multiple world maps at the same episode directory.
- `<filename>` - The sub-section of data related to the same filename as the title of this sub-section.

### `<filename>`
One of sub-sections that stores translations and setup for one file. For different type of file (level, world, script) are different structures used:

#### Levels
- `"dialogues"` - **Meta-file only**. A list of dialogue chains (events with a message box that calls each other) - There are helper data built by Moondust Translator to help translators to figure the order of messages shown in the game during various dialogues.
- `"events"` - List of events and translations for messages shown by events.
- `"npc"` - List of NPCs and translations for talk messages shown by NPC when player talks to them.

#### Worlds
- `"credits-n"` - Translation of credits section.
- `"credits-orig"` - The copy of original credits section. Never used in the game, just a hint for translators who prefer edit JSON files directly.
- `"levels"` - List of level start points and translations for their titles.
- `"title"` - The translated title of episode. Must be equal to the title at the root of the translation.
- `"title-orig"` - The original title of episode. Never used in the game, just a hint for translators who prefer edit JSON files directly.

#### LunaScript files
- "lines" - List of lines with `ShowText` or `ShowVar` commands in the script file and their translations.
