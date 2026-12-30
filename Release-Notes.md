# CODEXEL v1.0.2 — AI Meeting Assistant

CODEXEL is a floating Windows assistant for programming discussions, technical learning, and authorized viva practice. It listens to audio from a selected app or Windows, recognizes spoken questions, and displays short answers you can read aloud.

| Release details | |
| --- | --- |
| Version | `v1.0.2` |
| Developer | Demiyan Dissanayske |
| Organization | Dexel Software Solutions |
| Platform | Windows x64 |
| Installer | `CODEXEL-Setup.exe` |

## Release highlights

- **Automatic replies.** CODEXEL listens for pauses between questions and processes each segment in order. It can use up to three previous exchanges to answer follow-up questions.
- **Programming support.** Ask about programming concepts, syntax, algorithms, debugging, or code from a linked project. Code blocks appear in a separate scrollable panel.
- **Selectable audio sources.** Capture Windows playback or choose Zoom, Chrome, Edge, WhatsApp Desktop, or Calls. System and app capture work without a microphone or physical speaker input.
- **Language options.** Choose English, Sinhala, or Singlish for replies. Local speech recognition expects English.
- **Compact display.** Drag the logo to move the 791 × 40 pixel bar. Longer replies advance automatically every 2.4 seconds. Use the arrows or mouse wheel to read at your own pace.
- **Audio processing.** A noise gate reduces short, quiet sounds, and volume normalization helps with uneven audio levels.
- **Manual questions.** Type a question and select **Ask** if speech recognition misses a term or you want to ask a follow-up.
- **Update notifications.** CODEXEL checks GitHub for stable releases at startup and every six hours.

## Full feature guide

### Programming questions and follow-ups

CODEXEL aims for a short, natural student reply, usually one sentence under 22 words. It uses “Sir” or a suitable equivalent when appropriate. It can address several questions in one turn and uses recent exchanges to interpret follow-ups. For automatic listening, the assistant tries to skip speech that does not call for a reply.

| Try asking | What CODEXEL can do |
| --- | --- |
| “What is a stack?” | Give a short definition and a familiar example. |
| “How is it different from a queue?” | Use the previous question to resolve “it.” |
| “What is the time and space complexity of binary search?” | Explain both costs and the assumptions behind them. |
| “Write a Python function to reverse a linked list.” | Show a formatted implementation in the code panel. |
| “Fix this function and explain the bug.” | Show the correction separately from the spoken explanation when the relevant code is available. |
| “Where does this project calculate the discount?” | Search the linked folder and refer to a file and line when the excerpts support the answer. |

The assistant interprets spoken programming terms in context, including “see sharp” for C#, “see plus plus” for C++, “sequel” for SQL, and “big oh” for Big O. It also recognizes common questions about who developed CODEXEL and who provides the AI API.

### Floating bar and keyboard controls

| Control | Action |
| --- | --- |
| Drag the CODEXEL logo | Move the always-on-top bar within the screen. |
| **Start** or **Stop** | Begin or end a listening session. Stopping resets conversation context for the next session. |
| Click the reply or gear | Open settings to check sign-in, session status, and previews of the last question and answer. |
| **‹** or **›**, or mouse wheel | Move between reply pages. The counter shows the current page and total. Manual navigation stops automatic paging for that reply. |
| **Ask** or **Enter** | Submit a typed question, including when listening is off. |
| **Done** | Close settings and return to the bar. |
| **×** on the bar | Exit CODEXEL and end the session. |

### Separate code panel

- Code appears in an always-on-top panel in the upper-right corner. Any accompanying explanation stays in the main bar.
- Monospaced text preserves indentation and line breaks. Horizontal and vertical scrollbars let you inspect long lines and larger examples.
- Adjust **Opacity** from **45% to 100%**. The initial setting is **75%**.
- Select **×** on the panel to dismiss only the code. The next answer replaces the previous code automatically.
- If Windows cannot apply capture exclusion to the panel, CODEXEL keeps the code hidden and displays a message.

### Audio and session feedback

- The speech detector adapts to background levels and keeps a short buffer to capture the beginning of a question.
- Status messages distinguish audio detected, no clear audio, speech recognition in progress, audio received without recognized speech, and no question detected.
- Recognition and answer generation run in the background. Questions wait in order while an earlier answer finishes.
- The settings panel reports missing apps, missing API keys, rejected credentials, usage limits, and network errors. Restart listening after changing the source, provider, key, or reply language.

### Built-in English definitions

With **English** selected and no project linked, CODEXEL can answer 26 matching definition questions locally. Try “What is a stack?”, “Define recursion”, “Explain inheritance”, or “What do you mean by time complexity?”

| Topic | Included definitions |
| --- | --- |
| Programming basics | Variable, variable in Python, function, loop, recursion, compiler, Python |
| Data structures | Stack, queue, array, linked list |
| Algorithms | Algorithm, binary search, time complexity |
| Object-oriented programming | Object-oriented programming, class, object, inheritance, encapsulation, polymorphism, abstraction |
| Databases and interfaces | Database, primary key, foreign key, SQL, API |

Other wording or follow-up questions may require the selected AI provider. In API mode, spoken questions still use cloud transcription.

## System requirements

- Windows 11 x64 or Windows 10 x64 build 20348 or later.
- An internet connection for cloud transcription and AI-generated answers.
- An installed, signed-in Codex CLI or an OpenAI API key for cloud features.
- A meeting app or browser that sends playback audio to Windows.

## Installation and setup

1. Download **CODEXEL-Setup.exe** from the assets attached to this release.
2. Run the installer, review the agreement, and choose a dedicated installation folder.
3. Choose whether to create a desktop shortcut, then launch **CODEXEL** from the shortcut or Start menu.
4. Open **Settings** using the gear icon. Select **Codex** or **API**, then choose your reply language.
5. Open the meeting app or browser and select the matching audio source.
6. Confirm that you have permission to process the selected audio, then select **Start**. Select **Stop** to end capture.

## Choosing an audio source

| Source | What CODEXEL captures |
| --- | --- |
| System | Audio rendered by Windows apps, excluding CODEXEL and its child processes. |
| Zoom | Audio from the selected Zoom process and its child processes. |
| Chrome or Edge | Browser audio, including Google Meet, WhatsApp Web, and other audible tabs in that browser. |
| WhatsApp | Audio from WhatsApp Desktop. Open the app before selecting it. |
| Calls | All audio playing through the default Windows communications playback device. Choose the same output device in your calling app. |

Stop and restart listening after changing sources, switching headsets, or restarting the meeting app. If an app produces no audio, check its playback settings. When using **System**, mute unrelated apps to reduce background speech.

## AI providers and privacy

| Mode | How it works |
| --- | --- |
| Codex | Vosk recognizes English speech locally. CODEXEL sends recognized text and relevant context to Codex through the signed-in CLI for AI replies. Account usage limits apply. |
| OpenAI API | CODEXEL sends audio to OpenAI for transcription and text for answer generation. Enter a session key or set `OPENAI_API_KEY`. API usage is billed separately. |

The **Sign in** button starts Codex CLI authentication. Settings show the current sign-in status. Entering an API key automatically selects API mode. To check the key, type a question outside the built-in definitions and select **Ask**. This tests answer generation without capturing audio.

API mode uses `gpt-4o-mini-transcribe` for speech and `gpt-4.1-mini` for answers. Codex mode requests a read-only, temporary CLI session with web search disabled.

Use CODEXEL only with participant consent and in line with meeting, workplace, and academic rules. CODEXEL does not save a local recording or transcript log. Stopping capture discards pending results, but a request already sent to a provider may still finish.

## Asking questions about a project

1. Stop listening and open **Settings → Link folder**.
2. Review the sharing notice and select a sanitized copy of your project.
3. Ask a question about the code. CODEXEL uses keyword search to find relevant files and may send up to five excerpts, including filenames and line numbers, with each question.
4. Re-link the folder after editing files. Select **Unlink** to remove project access for future questions.

The project index stays in memory for the session. It covers supported UTF-8 source files up to 300 KB each, with a limit of 1,200 files or approximately 12 MB. Filters can miss credentials and private data. Remove sensitive material before linking a folder.

### Project search and supported files

CODEXEL ranks excerpts using filenames, source text, a requested line number, and terms from the previous question. Try including an identifier or asking “What happens at line 42 in checkout.py?” For implementation questions, the assistant is instructed to cite relevant files and line numbers and flag details it cannot confirm.

Settings show the linked folder, the number of files indexed, and a partial-index notice if a limit was reached. Indexing skips hidden folders, common dependency and build directories, binary files, and files or lines that look like configuration or credentials.

| File group | Supported extensions |
| --- | --- |
| Web and UI | `.js`, `.jsx`, `.ts`, `.tsx`, `.vue`, `.svelte`, `.html`, `.css`, `.asp`, `.aspx` |
| Application and systems code | `.java`, `.kt`, `.dart`, `.go`, `.rs`, `.cs`, `.cpp`, `.c`, `.h`, `.hpp`, `.swift`, `.scala`, `.fs` |
| Scripts, data, and documentation | `.py`, `.rb`, `.php`, `.lua`, `.r`, `.sh`, `.sql`, `.md` |

## Known limitations

- A pause of approximately half a second ends a speech segment. Continuous speech is split after 12 seconds, so a long question may arrive in parts.
- Overlapping voices, accents, background noise, and technical terms can affect recognition. Selecting Sinhala or Singlish for replies does not change the local English speech model.
- AI response times vary with network conditions and provider availability. Review generated code before running it.
- Windows capture exclusion is requested for the assistant windows. Some screen-sharing tools and recorders may still show them. Verify the shared view before presenting. The code panel stays hidden if capture exclusion is unavailable.
- Project search retrieves selected excerpts and may miss relevant code elsewhere in the repository.

## Updating and uninstalling

**Update notifications** — The notification shows the installed and available versions. Select **Later** to dismiss it or **Update now** to open the [CODEXEL repository](https://github.com/Dexel-Software-Solutions/CODEXEL-AI-MEETING-ASSISTANT). Draft and prerelease builds do not trigger notifications.

**Install an update** — Open [Releases](https://github.com/Dexel-Software-Solutions/CODEXEL-AI-MEETING-ASSISTANT/releases), download the latest installer, and close CODEXEL before running it. The app checks for updates automatically and leaves installation to you.

**Uninstall** — Close CODEXEL and open **Control Panel → Programs and Features → CODEXEL**. Older per-user installations and their shortcuts are separate from the all-users installer.

## Credits

Developed by **Demiyan Dissanayske** · **Dexel Software Solutions**

CODEXEL includes Python 3.11, Tcl/Tk, Vosk 0.3.45, and the English `vosk-model-small-en-us-0.15` model from Alpha Cephei. See the bundled license files for third-party terms.
