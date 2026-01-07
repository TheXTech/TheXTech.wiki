# How to contribute translations for episodes at mainstream game assets packs?
Do you want to contribute translations to mainstream game assets pack? Do you want to translate "The Invasion 2" and "The Princess Cliche" at the official SMBX game assets pack for TheXTech and other games? Yes, you can. Here is a guide how to do that properly:
- Download the latest game pack using our [Gitea repositories](https://gitea.wohlsoft.ru/Games-for-TheXTech/) with GIT client, or [download an archive from the list here](https://github.com/TheXTech/TheXTech/wiki/Game-assets-packages):
  - They are super-fresh devel versions of our game assets packs and they are used directly in build of future releases. You can download them using a GIT client and install them using the general manual on [assets installation](https://github.com/TheXTech/TheXTech/wiki/Running-game-assets) for your platform.   
  - Gitea is our local repositories storage that is configured to invite-only registration system. So, if you want to directly push and send pull-requests, please contact us [using the contacts form](https://wohlsoft.ru/contacts/) or try to reach any of us (Wohlstand or ds-sloth) at Discord, Matrix, or at the forum.
  - You usually aren't required to register on our Gitea, you can submit us your completed translation directly via any available ways.
- Open the episode directory at the downloaded/clonned repository's episode via **Moondust Translator** that you are going to translate, and do the usual translation as for others.
- Once you finish the work, please contact to any maintainer (Wohlstand or ds-sloth) using existing ways (by email, by Discord (@wohlstand), by Matrix, by Telegram, send private message via [WohlSoft Forum](https://wohlsoft.ru/forum/), etc.) and send your files from the `i18n/` directory of the episode that you translated (we need only `translation_<your-lang-code>.json` file and translated image resources if presented). If you translated multiple episodes, attach multiple files, one per episode, and clarify which file is for which episode of.

## Here are some hints:
- **Ensure you credited yourself as translator:** At the episode Credits (the "C" field of world map), append yourself as a translator. For example:
```
Redigit

Translation into <X> by:
Hans Müller
```
(you can use real name as well as a nickname if you don't want to disclose yourself to others).
- **Always play/test level/episode that you translating:** While making translations, don't forget to test your level to ensure all phrases are correct and they has sense. Never translate in blind, result will be messy. You can quickly open the level by pressing Right mousebutton on the level file item in the left list, and select the "Open file..." item. If you associated all level files with Moondust Editor, it will open directly at the Moondust Editor. Make sure you use TheXTech SDK config pack and selected the engine to test.
  - **Historical trivia:** Several Russian amteur translators groups in 1990s and 2000s are notable for making weird and messy translations that caused a lot of memes to appear (for example the "потрачено" (literlly "spent") that has origin from the "GTA: San Andreas" where the "wasted" word is applied when Carl loses all his health). Don't repeat them, **make a good translation** instead.
- **Use the "Translation is complete"** mark to mark the translation is finished. You will see the green check instead of yellow or grey question mark that means is string translation completed or not.
- **Don't hurry**. Especially if you use machine translator as to assist your main work. Always verify what robot translated for you, and always manually clarify/rephrase to make it have a **proper sense**.

## Explanations and hints for terms translation:
- At "The Invasion" and "The Invasion 2" you may find the "pwnhammer" mention. It's a wordplay based on the [old English meme from end of 2000s](https://www.urbandictionary.com/define.php?term=pwn) which has relation to the "own" word, and typically means "kill", "defeat", "dominate over ...", "f%$@ someone", etc. As an example of translation into Russian, used the "Мочимолот" from "Мочить" - the Russian slang word (literally "making wet") that means "attack", "kill", "defeat" while playing shooter computer games. The "Pwnhammer Duice" is a kind of "Pwnhapper, Part II".
- At the "Princess Cliche", one of Toads tells "Nom-Nom-Nom". He is eating, and "Nom-nom-nom" is an onomatopoeia of chewing with your mouth full. This is close to the "Yum-Yum-Yum".
- If you translate Mario-related episodes, please use official character name translations found at the https://www.mariowiki.com/ site. If your character has no translation, feel free to imagine them new name or just transliterate original. That depends, is their name a pun or something, or it's an ordinary or non-understandible proper name.

## More generic translation tips:
- Don't afraid to apply localisation aspects, if some terms in the original feels weird or non-understandible for your local folks, feel free to alternate that into the understandible and friendly form.
- Ask your friends to proof read if you aren't absolutely sure are you fully correct.
- When making phrasing in your language, please don't just stupidly translate words or phrases, do adjusting of your phrase to meam the same, but feel fully valid and harmonic with your local language.
- Ensure for the overall consistency: don't turn the same thing into multiple different of them at different levels when context supposes it's one only single thing.