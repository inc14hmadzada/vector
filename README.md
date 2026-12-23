# Groupglance

A private, browser-based WhatsApp chat catch-up tool. Paste messages or load a `.txt` export to identify likely highlights, action items, and decisions. The app does not connect to WhatsApp, make network requests to process a chat, or store chat content.

## Run

Open `index.html` in a modern browser. No build step, dependencies, account, or server is required. The sample chat works immediately. Clipboard copying requires a secure browser context (for example, localhost or HTTPS); if clipboard access is unavailable, the summary can still be selected and copied manually.

## Languages and translation

The interface and summary labels are available in English, Azerbaijani, Russian, Turkish, and Chinese. The rule-based detectors include common signals in each language. Original chat messages are intentionally shown and copied unchanged; the app does not translate arbitrary message text. Translation of informal chat is context-sensitive, and this offline, rule-based app cannot guarantee 100% translation accuracy.

## Privacy and limitations

Chat text and generated summaries remain in the current page and are not uploaded or persisted. The light/dark theme preference is stored in the browser's session storage only. Detection is heuristic and may miss context, slang, or signals in other languages. Check important information against the original chat.
