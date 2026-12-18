<p align="center"><img src="./Topline.png" width="120" height="120" alt="Topline app icon"></p>
<h1 align="center">Topline for Mac</h1>
<p align="center">Read answers and talking points above your workspace.</p>
<p align="center"><strong><a href="https://github.com/offerbee-ai/Topline-Releases/releases/latest/download/Topline-macOS-arm64.dmg">Download Topline for Apple silicon</a></strong> · <a href="https://github.com/offerbee-ai/Topline-Releases/releases/latest">Release notes</a> · <a href="https://github.com/offerbee-ai/Topline-Releases/releases/latest/download/Topline-macOS-arm64.dmg.sha256">SHA-256 checksum</a></p>

Topline is a menu bar app for Macs with an M-series chip running macOS 26 or later. You can download it without a GitHub account. Live answers require your own eligible ChatGPT account. English call transcription requires supported on-device speech hardware and language assets.

## Install

1. Download the **DMG** above. Open it and drag **Topline** into **Applications**.
2. Eject the disk image. Open **Topline** from Applications and look for the T in the menu bar.
3. Try **Preview overlay** before signing in. For live answers, choose **Continue with ChatGPT** and review the permissions.
4. Choose **Screen** or **Call audio**, select a window and grant macOS access when prompted. Press **Control–Option–P** to stop.

**First launch.** This build is ad hoc signed and has not been notarized by Apple. If macOS blocks it, check that the download came from this repository, verify the checksum below, and review [Apple’s instructions for opening a trusted app](https://support.apple.com/en-us/102445). If you trust the build, look for **Open Anyway** under **System Settings → Privacy & Security**.

To verify the download, save the DMG and checksum in Downloads and run the following in Terminal. The result should say OK.

```sh
cd ~/Downloads
shasum -a 256 -c Topline-macOS-arm64.dmg.sha256
```

## What gets shared

- **Screen** reads text from the selected window on your Mac. Recognized text, including unrelated text visible in that window, may go to OpenAI.
- **Call audio** transcribes your default microphone and the selected app’s audio on your Mac. Get everyone’s consent before using transcription and AI assistance. Other tabs may be heard. Muting a meeting does not mute Topline. Recent transcript text goes to OpenAI for answers.
- **Résumé & context** is optional. Topline searches your chosen files locally and includes relevant excerpts in requests. Choose only documents you are comfortable sharing with OpenAI.

Your ChatGPT plan limits apply. The overlay may appear in screen shares. Hiding the overlay does not stop capture. Pause to stop capture and clear the current answer history.

## Quick controls

| Control + Option + | Action |
|---|---|
| T | Open controls |
| P | Pause capture |
| R | Request an answer |
| H | Hide or restore the overlay |
| ← / → | Previous or next call answer |
| E | Collapse or expand |
| D | Dismiss and clear answer history |
| = / − | Adjust text size |

Drag the top bar to move the answer. Double-click it to reset its position. On calls, select **New answer** when you’re ready to move on.

## Updates

Quit Topline before replacing it in Applications. macOS may ask you to grant access again. This repository hosts public downloads and instructions only. GitHub’s generated ZIP and TAR archives contain these public files. Use the DMG to install the app.
