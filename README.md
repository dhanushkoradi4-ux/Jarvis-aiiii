# JARVIS AI — Android phone-first starter

This project is an installable Progressive Web App (PWA), not a native APK yet. It is designed to be deployed from a phone using a cloud IDE/host.

## Features
- OpenAI-powered chat through a server-side API key
- English/Hindi response selector
- Manual voice input using the browser Speech Recognition API
- Spoken answers using browser text-to-speech
- Local chat history
- Installable PWA shell

## Deploy
1. Import this project into a Node.js hosting workspace that supports a persistent web server and environment secrets.
2. Set the secret `OPENAI_API_KEY` in the host's Secrets/Environment Variables panel. Never put the key in `public/`, frontend JavaScript, or a public repository.
3. Optionally set `OPENAI_MODEL` to a model available to your API account. Default: `gpt-4.1-mini`.
4. Run `npm start`. The server listens on `0.0.0.0` and uses the host-provided `PORT`.
5. Open the deployed HTTPS URL in Chrome on Android. Use the browser menu > Add to Home screen / Install app.

## Voice notes
- Voice recognition support depends on browser and Android speech services. Chrome on Android is recommended.
- Recognition is started only after tapping the microphone.
- English uses `en-IN`; Hindi uses `hi-IN`.
- Speech synthesis voices are provided by Android/browser settings. Pitch and rate are requests, not a guarantee of a particular deep male voice.
- If voice recognition is unavailable, text chat still works.

## Security
- API key stays on the server.
- Use hosting secrets; do not commit `.env`.
- Add authentication and stronger abuse controls before sharing the app publicly.
- API usage may cost money. Have a parent/guardian manage the developer account, billing and limits.

## Limitations
- This PWA is installable from Chrome but is not a native APK.
- The app does not have always-on listening, unrestricted phone control, or persistent AI memory.
- The service worker caches the app shell only; chat requests require internet.
