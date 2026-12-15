# MFGC Song Timeline

Static site on GitHub Pages: https://jessesebutinde.github.io/mfgc-song-timeline/

- `index.html` is the Song Timeline (Sundays cut into songs). Its localStorage keys are `mfgc-edits-v1`, `mfgc-splits-v1`, `mfgc-clip-v1`.
- `library.html` is the **Song Library**: https://jessesebutinde.github.io/mfgc-song-timeline/library.html

## Song Library

Songs live in `songs.json`, with the audio in `audio/` (about 96 kbps mono MP3). Each song has:
`id, title, category, date, start, end, duration, audio, bytes, peaks` (`peaks` is the small waveform the player draws).

Jesse sets categories in the app (Praise, Worship, Hymn, Kikadde). Every song starts as `Uncategorised`. His choices and his Sunday lists are saved on his phone in localStorage:

| Key | Holds |
| --- | --- |
| `mfgc-library-cats-v1` | `{ songId: category }` |
| `mfgc-library-lists-v1` | Sunday lists and the selected list |
| `mfgc-library-ui-v1` | Last tab and filter |

**Export categories** (⋮ menu, or the button at the bottom of the Songs tab) copies a JSON array `[{id, title, category}]`. To bake the choices into `songs.json`, set each song's `category` to the exported value.
**Backup lists** downloads a JSON file with the lists and categories. **Restore from backup** loads it back.

### Add a new clip to the library

Put the cut MP3 in `/workspace/mfgc-clips-out/`, then run:

```bash
/workspace/mfgc-clip-worker/add_to_library.py "Song Name - MFGC 2025-03-16.mp3" \
    --title "Song Name" --date 2025-03-16 --start 11:45 --end 16:45
```

The script compresses the clip to 96 kbps mono, saves it as `audio/<title>-<date>.mp3`, makes the waveform, adds the song to `songs.json`, then commits and pushes. GitHub Pages updates in about a minute.

| Option | Meaning |
| --- | --- |
| first argument | MP3 path, or a file name inside `/workspace/mfgc-clips-out/` |
| `--title` | Song title shown in the app (required) |
| `--date` | Service date `YYYY-MM-DD`. Read from the file name (`MFGC 2025-03-16`) if left out |
| `--start`, `--end` | Where the song sits in the service (`MM:SS`). Optional, shown in `songs.json` only |
| `--category` | `Praise`, `Worship`, `Hymn` or `Kikadde`. Default `Uncategorised` (leave it, Jesse chooses in the app) |
| `--no-push` | Commit but do not push |
| `--no-commit` | Only update `audio/` and `songs.json` |

Running it again with the same title and date replaces that song instead of adding a duplicate. Git needs the `gh` login; the script ignores the bad `GITHUB_TOKEN` variable on its own.
