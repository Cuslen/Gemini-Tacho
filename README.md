# Gemini-Tacho

A tiny context meter for **Google Antigravity**.

Antigravity compacts a chat automatically once the context gets full – without any warning and without
showing you how full it is. Gemini-Tacho shows the current token count of your active Antigravity chat,
so you know when it is time to save important things before the cut.

Made for the **Antigravity desktop app**, where extensions such as context monitors can't be installed.
It only reads the transcript files on disk, so it should work with the IDE as well (tested with the desktop app).

- **green** – plenty of room
- **yellow** (from ~183k tokens) – save what matters
- **red** (from ~223k tokens) – compaction can happen any moment

![Window tacho](screenshots/window.png)

![Details window of the tray version](screenshots/details.png)

Two variants:

| File | What it does | Needs |
|---|---|---|
| `gemini_tacho.py` | small always-on-top window with the number | Python only (tkinter) |
| `gemini_tacho_tray.py` | ring icon in the Windows taskbar tray, hover for the number, click for details, alert when it turns red | `pystray`, `Pillow` |

When the tray version turns red, it shows a Windows balloon **and** a red always-on-top window that stays
until you click OK – so you don't miss it when you were away. Once per chat; after a compaction it is armed
again.

## How it works

Antigravity writes token counts after every step to

```
~/.gemini/antigravity/brain/<chat-id>/.system_generated/logs/transcript.jsonl
```

The tacho picks the most recently modified chat, reads **only the end of that file and only the number
fields** (`input_tokens`, `cache_read_tokens`, `output_tokens`) and adds them up. It never reads your chat
content and sends nothing anywhere.

When the count suddenly drops below 60 % in the same chat, a compaction happened; both versions log
this to `compactions.txt` next to the script (kept out of the repo by `.gitignore`).

The tray version also counts these per chat: the tooltip shows e.g. `· 12× compacted`, the details window
has a "Compacted" line. In our experience the model drifts after many compactions, so at **25** the tooltip
adds "new chat!" and you get one balloon + red window as a nudge to start a fresh chat
(`NEW_CHAT_FROM` at the top of `gemini_tacho_tray.py`).

## Thresholds

In October 2026 the last value before an automatic compaction was measured between **243,696 and 265,166**
tokens (9 cases), so roughly around 256 Ki (262,144). Yellow and red are set below the earliest case.
If your values differ, adjust `WINDOW`, `YELLOW_FROM` and `RED_FROM` at the top of `gemini_tacho.py`.

**Note (November 2026, Antigravity 2.32.1):** Since this version we no longer see automatic compaction at
~262k. With Gemini 4 Hydrogen (1M context window) a chat ran past 510k tokens without being compacted.
Most likely the automatic compaction was switched off or moved much higher – possibly server-side by Google
(the engine reads a `compaction_threshold` from its config), so it may differ for you. We can't prove which.
Until this is clear, treat the colours as a reminder to compact by hand (`/compact`). We use `WINDOW = 300_000`
ourselves; the default here stays at 262,144.

**Update:** One automatic compaction with Gemini 4 Hydrogen was observed at **518,919** tokens – just below
524,288 (512 Ki), i.e. exactly double the old ~262k. So it seems the threshold was doubled for Hydrogen rather
than removed. One case only; if you see more, please open an issue. If you want the colours to follow the new
point, swap to the commented line `WINDOW = 524_288` at the top of `gemini_tacho.py` (since 1.0.3). Note that the compaction step itself reads
the whole chat once without cache, so compacting late is more expensive than compacting early.

**Confirmed (December 2026, Antigravity 2.38.0):** Antigravity now has its own context indicator (off by default,
Settings → Appearance / Advanced). With Gemini 4 Hydrogen it shows a window of **512K tokens**, and its number
matches the tacho exactly (297.9K vs. 297,878 in the same chat). The tacho is still useful for the colours, the
red alert and the compaction counter.

## Start

```
pythonw gemini_tacho.py
```

or the tray version:

```
pip install -r requirements.txt
pythonw gemini_tacho_tray.py
```

`pythonw` starts without a console window. To start it with Windows, put a shortcut into the startup folder
(`Win + R` → `shell:startup`).

## Caveats

- The transcript format is **not documented** by Google. An Antigravity update can change it and break the tacho.
- Tested on Windows 11 with Antigravity up to v2.38.0 only.
- Not affiliated with Google. "Gemini" and "Antigravity" are trademarks of Google.

## Changelog

- **1.0.4** – Tray version: counts compactions per chat (tooltip + details) and suggests a fresh chat after 25.
- **1.0.3** – Optional second threshold line in `gemini_tacho.py` (`WINDOW = 524_288`) for the higher auto-compaction point seen since Antigravity 2.32.1 (see Thresholds).
- **1.0.2** – Tray version: restores its icon when Windows loses it (e.g. after the monitors went to standby and the taskbar was rebuilt).
- **1.0.1** – Tray version: alert (balloon + red window until OK) when the tacho turns red, once per chat.
- **1.0.0** – First release.
