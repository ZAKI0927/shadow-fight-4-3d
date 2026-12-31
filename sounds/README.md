# Real Original Meme Sounds Folder

Upload your own `.mp3` meme clips into this folder (`sounds/`) and list the filenames inside `manifest.json` (or send the `.mp3` files in chat to wire automatically!).

Example `manifest.json`:
```json
{
  "win": ["win1.mp3", "win2.mp3"],
  "lose": ["lose1.mp3", "lose2.mp3"],
  "hit_atk": ["boom.mp3"],
  "hit_vic": ["ouch.mp3"],
  "crit": ["vine-boom.mp3"],
  "block": ["bonk.mp3"],
  "ko": ["ko.mp3"],
  "shadow": ["shadow.mp3"],
  "win_itu": ["itu-win.mp3"],
  "lose_sarge": ["sarge-lose.mp3"]
}
```
Multiple clips in one list play randomly! Zero robotic TTS voice will play when real MP3 clips are loaded.
