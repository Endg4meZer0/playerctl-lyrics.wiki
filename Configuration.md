# Configuration of playerctl-lyrics
By default playerctl-lyrics reads the config file from `$XDG_CONFIG_DIR/playerctl-lyrics/config.json` (or `$HOME/.config/playerctl-lyrics/config.json`, if `$XDG_CONFIG_DIR` is not set). It can be changed, however, via the `-config` flag.

If no `config.json` is found in the said folder, the default configuration is used for generation of a new `config.json` file.

<details> 
  <summary> Default configuration file </summary>
   
   ```json
   {
    "playerctl": {
        "includedPlayers": [],
        "excludedPlayers": [],
        "playerctlMetadataCheckInterval": 1
    },
    "cache": {
        "enabled": true,
        "cacheDir": "$XDG_CACHE_DIR/playerctl-lyrics",
        "cacheLifeSpan": 0
    },
    "output": {
        "timestampOffset": 0,
        "terminalOutputInOneLine": false,
        "showSongNotFoundWarning": true,
        "showNotSyncedLyricsWarning": true,
        "showGettingLyricsMessage": true,
        "showRepeatedLyricsMultiplier": true,
        "repeatedLyricsMultiplierFormat": "(x%v)",
        "printRepeatedLyricsMultiplierToTheRight": true,
        "romanization": {
            "japanese": false,
            "chinese": false,
            "korean": false
        },
        "instrumental": {
            "interval": 0.5,
            "symbol": "♪",
            "maxCount": 3
        }
    }
   }
   ```

</details>

## Notes on some of the options
* Available configuration options for `playerctl` can be set accordingly to `man playerctl`.
* `playerctlMetadataCheckInterval` - is measured in seconds and can be float.
* `cacheDir` - if `$XDG_CACHE_DIR` is not set, automatically falls back to `$HOME/.cache`.
* `cacheLifeSpan` - is measured in days and can only be non-negative integer. 0 means cache is saved permanently.
* `timestampOffset` - is measured in milliseconds. Positive values make lyrics appear later, negative - earlier.
* `terminalOutputInOneLine` - do NOT use this option if you're using the app to redirect output to another app like waybar or other bars or etc. It is intended only for terminal usage.
* `romanization/japanese` - can NOT romanize kanji.
* `instrumental/interval` - is measured in seconds and can be float.