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
* `playerctlMetadataCheckInterval` - is measured in seconds and can be float.
* `cacheDir` - if `$XDG_CACHE_DIR` is not set, automatically falls back to `$HOME/.cache`.
* `cacheLifeSpan` - is measured in days and can only be integer. 0 means cache is saved permanently.
* `romanization/japanese` - can NOT romanize kanji.
* `instrumental/interval` - is measured in seconds and can be float.