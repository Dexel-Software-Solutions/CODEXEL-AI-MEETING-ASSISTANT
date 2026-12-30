# CODEXEL · AI Meeting Assistant

![CODEXEL v1.0.2 floating answer bar](assets/banner.png)

[Download for Windows x64](https://github.com/Dexel-Software-Solutions/CODEXEL-AI-MEETING-ASSISTANT/releases/latest/download/CODEXEL-Setup.exe) · [All releases](https://github.com/Dexel-Software-Solutions/CODEXEL-AI-MEETING-ASSISTANT/releases) · [Feature guide](FEATURES.md) · [Privacy](PRIVACY_POLICY.md)

CODEXEL turns spoken programming questions into short replies for authorized practice, classes, and technical discussions. A floating bar shows the answer while a separate scrollable panel displays code.

## Getting started

1. On Windows x64 build 20348 or later, download `CODEXEL-Setup.exe` from **Releases**. The GitHub source archives contain the public documentation.
2. Compare the installer hash with the matching release's `SHA256SUMS.txt`. In PowerShell, run `Get-FileHash .\CODEXEL-Setup.exe -Algorithm SHA256`.
3. Close CODEXEL before installing. If replacing an older installation that included plain Python modules, uninstall it first. Run setup and review the agreement.
4. Open Settings. Sign in with Codex CLI or supply an OpenAI API key. API usage may incur charges.
5. Select the meeting app or system audio, confirm permission, and press **Start**. For typed questions, use **Ask**.

## Features

- Select Zoom, Chrome, Edge, WhatsApp, System, or Calls. For Google Meet, select the browser running the meeting.
- Hear English speech locally with Vosk in Codex mode. Choose replies in English, Sinhala, or Singlish.
- Ask follow-up questions and view formatted code with adjustable opacity.
- Link a sanitized project folder to ask about specific functions and files. Up to five matching excerpts can be sent to the AI provider.
- Check for stable GitHub releases automatically and install updates manually.

![CODEXEL floating bar and code panel with an example Python exercise](assets/interface.png)

## Use and distribution

Use CODEXEL only with permission from participants and in accordance with class or workplace rules. Review answers and verify what others can see before sharing your screen.

CODEXEL is closed-source software. This repository contains public documentation and images. Download the compiled installer from Releases.

[Release history](CHANGELOG.md) · [License and use agreement](LICENSE.txt) · [Report a security issue](SECURITY.md)

Developed by **Demiyan Dissanayske** · Dexel Software Solutions
