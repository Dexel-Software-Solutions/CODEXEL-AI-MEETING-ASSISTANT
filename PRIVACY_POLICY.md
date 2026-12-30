# CODEXEL privacy guide

## Audio and text

Start listening only with permission. System mode can include unrelated app audio. Browser capture may include other tabs. Calls captures the default communications playback device. Stop ends capture, but requests already sent may finish.

Codex mode uses local English speech recognition and sends questions to Codex for AI answers. API mode sends recorded speech segments to OpenAI for transcription and text for answers. Requests may include the last three exchanges. Typed questions bypass speech recognition. CODEXEL does not maintain a local transcript or audio recording log. Provider processing is subject to the terms of the service and account in use.

## Linked folders

Indexing takes place in memory. Up to five excerpts, relative filenames and line numbers can accompany a question. Remove private data, secrets and credentials before linking. Filters can miss sensitive content. Stop listening and select Unlink to remove project access for future questions.

## Account and updates

Codex CLI manages its own sign-in. CODEXEL can use a session API key or the OPENAI_API_KEY environment variable. Keep keys private. The application checks GitHub for stable releases at startup and every six hours. These checks do not include meeting audio, questions, API keys or project files.

Windows capture exclusion cannot guarantee that every screen recorder will hide the interface.
