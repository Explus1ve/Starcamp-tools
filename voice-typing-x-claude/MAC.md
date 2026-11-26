# On a Mac

The tool was built and tested on Windows. Most of it carries over to a Mac
as it is: the speech model, the word list, the log and the never-press-Enter
rule. Three small pieces of the code are written for Windows and need
changing first, and the Mac asks for three permissions. Claude can make the
changes with you in a few minutes.

**Untested on a Mac so far.** Everything below comes from reading the code,
not from running it on one. If something here turns out wrong, the terminal
window will say what happened; paste that to Claude.

## What is different

| Piece | On Windows | On a Mac |
|---|---|---|
| **The key you hold** | Right Ctrl | Most Mac keyboards have no Right Ctrl. Use **Right Option** (`⌥`) instead. |
| **The paste** | Ctrl+V | **Cmd+V**. |
| **The glowing ring** | Drawn with a Windows-only part (`layered.py`) | Skipped. The tool runs without it, and the terminal window shows each result. |
| **The speed** | Fastest on an Nvidia graphics card | Runs on the processor, so each sentence takes longer. If it feels slow, a smaller model is faster (see `THE-MODEL.md`). |
| **Installing uv** | A PowerShell command | In Terminal: `curl -LsSf https://astral.sh/uv/install.sh \| sh` |
| **Where the model goes** | Your user folder on C: | `~/.cache/huggingface` in your home folder |
| **Disk space** | About 4 GB | Less: the 1.6 GB model, plus libraries without the graphics-card part |
| **A desktop shortcut** | Step 8 of the setup | Skip it. Start it from Terminal with `uv run voicetype.py`. |

## The three code changes

These are the words to give Claude. It should read `voicetype/NOTES.md`
first, because the changes sit next to two of the four things in there that
look wrong and are not.

1. **Let the tool start without the ring.** In `voicetype.py`, the line
   `from overlay import Overlay` fails on a Mac, because `overlay.py` loads
   `layered.py`, which only exists on Windows. Wrap that import so that if
   it fails, the tool uses `_NoOverlay` (it is already in the file, made for
   exactly this). Keep `_NoOverlay`'s sleep loop: it is what lets Ctrl+C
   stop the tool.
2. **Hold Right Option.** `HOTKEY = keyboard.Key.ctrl_r` becomes
   `keyboard.Key.alt_r` on a Mac. Change the "hold RIGHT CTRL" line it
   prints to match.
3. **Paste with Cmd.** In `paste()`, `keyboard.Key.ctrl` becomes
   `keyboard.Key.cmd` on a Mac.

Each change can check `sys.platform == "darwin"` (that is how Python names
macOS), so the same code still works on Windows.

## The three permissions

The first time it runs, macOS blocks it until you allow these. All three are
in **System Settings → Privacy & Security**, and each one is for **Terminal**
(or whichever terminal app you run it from):

- **Microphone**, so it can hear you.
- **Input Monitoring**, so it can tell when you hold Right Option.
- **Accessibility**, so it can press Cmd+V for you.

**After switching them on, quit Terminal completely (Cmd+Q) and open it
again.** A permission only takes effect in a freshly opened app.

If you hold the key and nothing at all happens, not even a line in the
terminal, it is almost always Input Monitoring or Accessibility. If the
terminal shows your words but nothing lands at the cursor, it is
Accessibility.

## Speaking Hebrew, or another language

The tool is set to English (`language="en"` in `voicetype.py`, in two
places). Whisper understands Hebrew and many other languages too. If you
want to dictate in another language, ask Claude to change that setting, or
to let Whisper detect the language on its own. English stays the most
accurate.

## The message to start with

Paste the message in `START-HERE.md` to Claude as usual, and add one line
at the top:

> I'm on a Mac. Read `MAC.md` first and make its three code changes before
> we start the setup.
