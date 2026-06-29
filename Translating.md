MTskR supports per user language, you can make your own translation if no one made it.

## Using Languages

The language of players is stored in `{-MTskR::lang::%player%}`.

The language will be changed when players change their client language or typed command `/mtskr lang <key>`.

> If your server already have a lang system, do `set {-MTskR::lang::%player%} to best mtskr language for {your_variable::%player%}`, make sure your variable is using locale code.

## Creating Language Files

1. Copy any [language file of MTskR](https://github.com/ryanpeng69/mtskr/tree/main/mtskr/lang) that you can read.
2. Place the file in `plugins\Skript\.\mtskr\lang\`.
3. Get the locale code from [Minecraft Wiki](https://minecraft.wiki/w/Language#Languages).
4. Rename the file to `%locale code in-game%.yml`.
5. Translate every line.

### Rules:

1. You should **NOT** change the author or contributors of MTskR.
2. You **should** change the `other_keys` of the language at the top.
3. Write the language author in `language_changed`.
4. For the tutorial message, you may add `translated by ... on %date%`.

```yml
other_keys: "en_au, en_ca, en_gb, en_nz, en_pt, en_ud, enp, enws, lol_us" # Please change this one.
language_changed: "&eYou language have been changed to the &6official &elanguage &6en_us &eby &6RyanPeng69" # Please change this one.
```

`other_keys`: Alternative keys that will use this lang when there isn't a file for it. If no lang file match player's language, it will check here. If still no, use the default `en_us`. (For `en_us`, this line is useless because it's the default.)

***

<img width="83" height="431" alt="image" src="https://github.com/user-attachments/assets/68d6b67b-09d4-4e46-a353-b6d9f9afc127" />
< Locale Code