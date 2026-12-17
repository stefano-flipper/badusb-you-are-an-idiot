# You Are an Idiot — Flipper Zero BadUSB Payload

A DuckyScript BadUSB payload for Windows that launches PowerShell, plays a synthesized looping tune and text-to-speech voice line in memory, and spawns floating pop-up windows at random screen positions.

## Payloads
- This repositoy is divided in two parts: ofline and online. For speed, i'd reccomend using online if the target pc is online. Offline uses tts audio so it wont be as clear as the song is and its notecibly slower.
- V1 works by opening 1.000 to 10.000 windows inside powershell that open randomly on the screen and can be closed by ALT+F4
- V2 opens an uncloseable screen that can only be closed by pressong CTRL+SHIFT+Q

## Target Environment
- **OS:** Windows 10 / Windows 11
- **Disk Footprint:** Runs in memory (no files written to disk).

## Known Quirks & Tuning
- **Timing delays:** Cold PowerShell startup can be slow. If characters are dropped or the window isn't ready when typing starts, increase the `DELAY` values after `GUI r` and after `ENTER`.
- **Window loop impact:** Spawning up to 1,000 or 10,000 windows with `Start-Sleep -Milliseconds 10` can noticeably slow down or lock up the desktop until terminated (e.g., via Task Manager / `Ctrl + Shift + Esc` or power cycle on a test machine).
- **Audio & TTS:** Uses `System.Media.SoundPlayer` and `System.Speech.Synthesis.SpeechSynthesizer`—system volume must be unmuted to hear the audio.

## Disclaimer & Liability
Provided strictly for educational, prank, and authorized testing purposes on systems you own or have explicit permission to test. **I am not responsible** for any damage, data loss, downtime, system instability, or legal consequences resulting from how you use, modify, or run this payload.
