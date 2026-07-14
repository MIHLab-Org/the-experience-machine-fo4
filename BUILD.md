# The Experience Machine: Fallout 4 — Build Doc

A weekend-scope Fallout 4 mod that gives one NPC a real, LLM-powered conversation: you type a line, the NPC answers in character, spoken aloud with a subtitle. Same file-bridge pattern as the Skyrim build — Fallout 4's own scripting layer talking to a small external Python backend through plain files, no native plugin or memory hooking required.

This is the Fallout 4 counterpart to `the-experience-machine-ii`. The architecture is identical; only the game-side tooling changes (F4SE instead of SKSE, SUP F4SE instead of PapyrusUtil, F4z Ro D-oh instead of Fuz Ro D-oh).

## 1. Architecture

```
 Player types a line
        │
        ▼
 Papyrus script  ──writes──▶  request.json
 (in Fallout 4, via SUP F4SE)
        │                          │
        │                    watched by
        │                          ▼
        │                  Python backend
        │                  1. read request.json
        │                  2. call LLM API → reply text
        │                  3. call Piper TTS → reply.wav
        │                  4. play reply.wav
        │                  5. write response.json
        │                          │
        ▼                          │
 Papyrus polling loop  ◀──reads────┘
 shows subtitle (Debug.Notification)
 NPC "speaks" (F4z Ro D-oh silent voice line)
```

Fallout 4 and Python never share a process. They only ever read and write two small JSON files in a shared folder — that's what keeps this buildable in a weekend, with no C++ and no F4SE plugin development required.

## 2. Tools you need

| Tool | Why | Link |
|---|---|---|
| Fallout 4 | The game | Steam |
| Fallout 4 Creation Kit | Free, official — to add the NPC trigger, and required for voice/lip generation even on the DIY path | Steam (free) |
| F4SE (Fallout 4 Script Extender) | Required for SUP F4SE; run `f4se_loader.exe` instead of `Fallout4.exe` | https://f4se.silverlock.org/ |
| Address Library for F4SE Plugins | Dependency of most F4SE plugins | Nexus Mods |
| SUP F4SE | Gives Papyrus JSON file read/write (500+ added functions) | Nexus Mods |
| F4z Ro D-oh — Silent Voice | Lets Fallout 4 show subtitles/lip-sync for unvoiced dialogue | Nexus Mods |
| Python 3.11+ | Backend runtime | python.org |
| Piper TTS | Local, free, fast text-to-speech (same as the Skyrim build) | https://github.com/rhasspy/piper |
| An LLM API key | OpenRouter or OpenAI — powers the NPC's reply | openrouter.ai |

No GPU is required. Piper runs on CPU. Note: Fallout 4 should be installed outside `Program Files` — mods that read/write to the game folder (like this one) are unreliable there due to Windows permissions.

## 3. Phase 1 — Environment setup

1. Install Fallout 4, F4SE, Address Library for F4SE Plugins, SUP F4SE, and F4z Ro D-oh. Launch once through `f4se_loader.exe` to confirm it boots with no missing-master errors.
2. Enable archive invalidation in your Fallout 4 ini (required for any loose-file mod to load).
3. Install the Fallout 4 Creation Kit from Steam (Tools tab) and open it against your Fallout 4 install.
4. Set up Python: `python -m venv venv`, activate it, `pip install requests`. Download a Piper voice model (`.onnx` + `.onnx.json`) and confirm `piper --model <voice>.onnx --output_file test.wav` produces audio from a text string.
5. Pick your test NPC. A generic, low-stakes NPC (a settler, a generic raider, a shopkeeper) is easier to iterate on than a named companion.

**Done when:** the game launches cleanly through F4SE with all dependencies active, and Piper can turn a string into a `.wav` from the command line.

## 4. Phase 2 — Creation Kit: the trigger

1. In the Fallout 4 Creation Kit, create a new Item or Perk (Fallout 4 doesn't use Skyrim-style spells — a perk with a script-only effect, or a holotape with a script attached, both work well) whose effect fires a script when used on the target NPC.
2. Attach a new Papyrus script hooked to the appropriate event (e.g. `OnEquipped` for a holotape, or a custom activation event for an item) that fires when the player triggers it near the NPC.
3. Add the item/perk to the player's starting inventory, or grant it via console while testing, so you don't need a quest to test it.

**Done when:** triggering the item/perk near the NPC fires your (still-empty) script — confirm with a `Debug.Notification("fired")` call.

## 5. Phase 3 — Papyrus bridge

1. **Capture input.** Install Simple Text Field (the FO4 equivalent of Skyrim's UIExtensions text box) for in-game typed input, or — simplest for a weekend build — have the player type into a small external always-on-top popup (a tiny Python/tkinter window triggered by a hotkey) and skip in-game text entry entirely.
2. **Write the request.** Use SUP F4SE's JSON functions to write `{"npc": "<EditorID>", "text": "<player line>"}` to a shared folder, e.g. `Data/F4SE/Plugins/ExperienceMachine/request.json`.
3. **Poll for the reply.** Use `RegisterForSingleUpdate(1.0)` to check every second whether `response.json` exists and has a newer timestamp than the last one you read. When it does: read the reply text, `Debug.Notification()` it as a subtitle, and trigger the matching `.wav` through F4z Ro D-oh's silent-voice mechanism.
4. Clear/delete `response.json` after reading it so stale replies don't reappear.

**Done when:** manually dropping a hand-written `response.json` into the folder makes the NPC show a subtitle and play a sound in-game, with no Python running yet.

## 6. Phase 4 — Python backend

This phase is nearly identical to the Skyrim build — the backend doesn't know or care which game it's talking to, only which folder to watch.

1. **Watch for requests.** Poll the shared folder (a `while True: time.sleep(0.5)` loop checking file mtime is fine for a weekend build).
2. **Build the prompt.** Keep the NPC's personality as a short hardcoded system prompt for now (2–4 sentences). Send it plus the player's line to the LLM API (OpenRouter/OpenAI chat completion).
3. **Generate speech.** Pipe the LLM's reply text into Piper, save as `reply.wav`.
4. **Play + respond.** Play `reply.wav` locally (Python's `winsound` or `playsound` library is enough) and write `{"text": "<reply>"}` to `response.json`.
5. Wrap the LLM and TTS calls in a timeout/try-except so a slow or failed API call doesn't hang the loop forever — write a fallback line ("...") to `response.json` if it times out.

**Done when:** running the Python script and manually creating a `request.json` produces a spoken `.wav` and a `response.json`, independent of the game.

## 7. Phase 5 — Integration and end-to-end test

1. Launch Fallout 4 through F4SE, launch the Python backend, trigger the item/perk on your test NPC, type a line.
2. Confirm the full loop: request written → Python picks it up → LLM reply → TTS → subtitle + audio in-game.
3. Test a second and third exchange in the same session to confirm the polling loop resets cleanly (no stale files, no duplicate triggers).
4. Time the round trip. If it's too slow to feel conversational, the cheapest fix is a faster/cheaper LLM model, not new architecture.

**Done when:** you can have a short back-and-forth with the NPC without restarting the game or the script.

## 8. Phase 6 — Stretch goals (beyond the weekend)

- **Per-NPC memory:** append each exchange to a `memory_<npc>.json` file and include the last few lines in the prompt.
- **A second NPC:** parameterize the personality prompt by NPC EditorID so more than one character can be talked to with the same scripts.
- **Voice input:** replace typed input with local Whisper transcription.
- **Packaging:** bundle the Python backend with PyInstaller so testers don't need a Python install.

## 9. Timeline

| When | What |
|---|---|
| Day 1 morning | Phase 1 (environment) |
| Day 1 afternoon | Phase 2 + 3 (Creation Kit trigger, Papyrus bridge, tested with a hand-written response.json) |
| Day 2 morning | Phase 4 (Python backend, tested standalone) |
| Day 2 afternoon | Phase 5 (full integration + test pass) |
| Beyond | Phase 6 (pick 1–2 stretch goals, not all of them) |

## 10. Troubleshooting

- **Item/perk doesn't fire:** confirm it's actually in your inventory and the trigger event you hooked (equip, activate, etc.) matches how you're using it in-game.
- **SUP F4SE calls silently fail:** check the F4SE log in `Documents/My Games/Fallout4/F4SE/` for script errors.
- **No subtitle/audio but Python ran fine:** the polling loop probably isn't finding the file — log the exact path Papyrus is checking vs. the exact path Python is writing to; these mismatch constantly on Windows due to MO2/Vortex virtualization.
- **Game won't load mods at all:** double check archive invalidation is enabled in your ini, and confirm Fallout 4 isn't installed under `Program Files`.
- **LLM replies feel slow:** switch to a smaller/faster model for the demo, and confirm you're not accidentally waiting for the full Piper render before starting playback.

