# ![EmojiX](https://s23.postimg.org/umly7qd57/emojix_logo.png)

This Spigot-based 1.11.2 Minecraft plugin adds Minecraft-compliant UTF-8 emoji to chat and signs without all the issues that other plugins such as Minemojis bring.

EmojiX fixes architectural flaws that you may encounter with other solutions: links get recognized as emoji, emoji in colored chat are tinted, and you are forced to use a resource pack because the emoji are merely Chinese characters that are indescribable outside of the game.

# Permissions
* **emojix.chat.*** - _Access to all chat Emojis_
* **emojix.chat.[id]** - _Access to the [id] Emoji for chat ( example:_ **emojix.chat.:)** _)_
* **emojix.sign.*** - _Access to all the sign Emojis_
* **emojix.sign.[id]** - _Access to the [id] Emoji for signs ( example:_ **emojix.sign.<3** _)_
* **emojix.chat.help** - _Access to use the EmojiX command_

It’s _**important**_ that you give users/groups access to the: **emojix.chat.help** in order for them to view _**their current Emojis available.**_

I have provided permissions for signs just in case server owners only wish to permit _**certain emojis**_ for _**signs**_ or _**none**_ at all!

# Configuration

**THE RED RECTANGLE IN THE IMAGE REPRESENTS THE ATTRIBUTE IN THE CONFIG ABOVE SAID IMAGE**

**!---- Color Code format uses ‘&’ ----!**

You can view available _**color**_ codes here: http://minecraft.tools/en/color-code.php
Don’t forget to replace ‘**§**’ with ‘**&**’ if you use the website!

I’ve tried to keep naming schemes and format of the Config relative to what they originally portray upon generation. Some attributes only have the color option; this is to help keep the plugins representation/indication!

***


    suffix:
      color: “&9"  
![](https://i.gyazo.com/b2cc3f769030a4e73c11cdcecb693aa5.png)

***

    hover:
      string: “[Hover for help]“
      color: “&f”
![](https://i.gyazo.com/6fd1995e8c21d4b47727073a04b49b08.png)

***

    noemoji:
      string: “You don’t have any Emojis!”
      color: “&c”
![](https://i.gyazo.com/92ddae81bcee590d28e78cef66811524.png)

***

    nopermission:
      string: “You don’t have permission to use this command!”
      color: “&c”
![](https://i.gyazo.com/6b79d92d45f0954f6e641d976d61de23.png)

***

    tt-suffix:
      string: “EmojiX Plugin!”
      color: “&a”
![](https://i.gyazo.com/c1e8193c67a804a04fe8ac3a53f3eea1.png)

***

    tt-hover:
      string: “Hover over an Emoji to view the syntax! \nYou can then type out the syntax in chat to use the Emote\n
              or shift-click to auto-magically put it in chat!”
      color: “&a”
![](https://i.gyazo.com/55273c0881c3cebcd5e40741414e919d.png)

***


    tt-noemoji:
      string: “You can earn Emojis by playing the game!”
      color: “&a”
![](https://i.gyazo.com/9e0f2672078c97c64397cf42dc54b04d.png)

***

    tt-emoji:
      color: “&7"
![](https://i.gyazo.com/b4e2c8e56569428a0830b2ddb1f0cd0c.png)

# Emoji.yml
The emoji format is as follows - **TEXT : EMOJI**

**TEXT**: _What the user types in chat_

**EMOJI**: _The emoji in UTF-8 format_

**EMOJI REQUIREMENTS**:
   * UTF-8

**COMPATIBLE FONTS**
   * Dingbats - http://www.fileformat.info/info/unicode/font/dingbats_/list.htm
   * More soon!