MTskR supports per-user languages. You can create your own translation if one doesn't exist yet.

## Using Languages

The language of a player is stored in `{-MTskR::lang::%player%}`.

The language will change automatically when a player changes their client language, or when they type the command /mtskr lang <key>.

> If your server already has a language system, use `set {-MTskR::lang::%player%} to best mtskr language for {your_variable::%player%}`. Make sure your variable uses a locale code.

## Creating Language Files

1. Copy any [language file of MTskR](https://github.com/ryanpeng69/mtskr/tree/main/mtskr/lang) that you can read.
2. Place the file in `plugins\Skript\scripts\.\mtskr\lang\`.
3. Get the locale code from [Minecraft Wiki](https://minecraft.wiki/w/Language#Languages).
4. Rename the file to `%locale code in-game%.yml`.
5. Translate every line.
6. `[Optional]` Ask an AI to review your file to check if you miss anything by uploading more than 1 language files. (don't need to state)
7. `[Optional]` Submit your file to [Discord](https://discord.gg/kSSmEyVSRR) to let it show on github and everyone's folder.

### Rules:

1. You should **NOT** change the author or contributors of MTskR.
2. You **should** update the `other_keys` list at the top of the language file.
3. Credit yourself as the translation author in `language_changed`.
4. For the tutorial message, you may add `translated by ... on %date%`.
5. Follow comments in the file.
6. State if you **use AI to translate** in `language_changed`.

```yml
other_keys: "en_au, en_ca, en_gb, en_nz, en_pt, en_ud, enp, enws, lol_us" # Please change this one.
language_changed: "&eYour language has been changed to &6en_us &eby &6RyanPeng69&e." # Please change this line and state if you use AI to translate.
```

`other_keys`: Alternative keys that will use this language when a direct file for them doesn't exist. If no language file matches the player's language, the system checks this list. If there is still no match, it falls back to the default `en_us`. (For `en_us`, this line is unnecessary because it is already the default.)

***

<img width="83" height="431" alt="image" src="https://github.com/user-attachments/assets/68d6b67b-09d4-4e46-a353-b6d9f9afc127" />
< Locale Code