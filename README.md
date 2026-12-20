# SAPI Manager

Set up SAPI 5 speech on Windows from one small window: choose the default voice, its speed and the audio output, hear a preview, hide the voices you don't use from every program, and make Windows OneCore voices (such as Microsoft Pattara, Thai) usable as SAPI 5 voices.

It does the job of the Text to Speech page of `sapi.cpl`, which Windows 11 no longer opens directly. SAPI Manager is one small `.exe` file that needs no installing. Its windows use standard Windows controls, so you can use it with the Tab key and a screen reader such as NVDA. The program is in English.

คู่มือภาษาไทย: [README.th.md](README.th.md)

## Download

Download the latest version: [SapiManager.zip](https://github.com/oabi-siriwat/SapiManager/releases/latest/download/SapiManager.zip)

This link always gives the newest version. Extract the zip: it holds a SapiManager folder with `SapiManager.exe` and the English and Thai manuals. Open `SapiManager.exe` from that folder, not from inside the zip. The [latest release](https://github.com/oabi-siriwat/SapiManager/releases/latest) page also has the checksum.

The file is not signed. Windows SmartScreen may warn that it does not know the publisher. Choose More info, then Run anyway.

## Requirements

- Windows 10 or Windows 11
- .NET Framework 4, which comes with Windows
- Hiding voices and adding OneCore voices change the whole PC. If Windows asks to confirm (UAC), choose Yes. When UAC prompts are off and you use an administrator account, nothing is asked.

## How to use it

1. Open `SapiManager.exe`.
2. Choose a voice in Voice selection. Choose Preview Voice (Alt+P) to hear it; the same button stops it.
3. Set Voice speed (Alt+D) with the arrow keys, from -10 to 10. The text next to it says Normal, Faster or Slower.
4. Choose the speaker in Audio output (Alt+U), or leave Default audio device.
5. Choose OK to save and close, or Apply (Alt+A) to save and stay.

Programs that use the default SAPI 5 voice then speak with it, 32-bit and 64-bit programs alike. A voice marked "(64-bit only)" or "(32-bit only)" can be heard only in programs of that kind.

## SAPI 5 voices (Alt+5)

A list of the installed SAPI 5 voices with check boxes. A ticked voice can be used by every program and shows in Voice selection. Untick a voice and choose OK to hide it from every program, NVDA included. A hidden voice is not removed: tick it again at any time to bring it back.

Microsoft David Desktop and Microsoft Zira Desktop are not in this list. Windows locks them, so they cannot be hidden. They can still be chosen in Voice selection.

## OneCore voices (Alt+O)

A list of the Windows OneCore voices, such as Microsoft Pattara (Thai), Mark, David and Zira. SAPI 5 programs cannot see them normally. Tick a voice and choose OK: it becomes a SAPI 5 voice and shows in Voice selection. Untick it to take it out again. A OneCore voice added by another program is marked so and cannot be unticked here.

## Keys

- Alt+V: Voice selection
- Alt+T: the preview text
- Alt+P: Preview Voice / Stop
- Alt+D: Voice speed
- Alt+U: Audio output
- Alt+5: SAPI 5 voices
- Alt+O: OneCore voices
- Alt+A: Apply
- Enter: OK, Escape: Cancel

## Licence

SAPI Manager is free to use and to share unchanged. See [LICENSE](LICENSE).
