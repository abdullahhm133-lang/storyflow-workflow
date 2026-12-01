# StoryFlow

Android-friendly standalone workflow interface for ChatGPT → Google Flow → Muse AI.

## Important privacy boundary

This static app has no Manus login, connector, database, storage, API or upload. Project state is kept in the browser's localStorage. Google Flow and Muse AI links are entered by the user and opened manually.

The optional ChatGPT API request is made from the browser directly to OpenAI. The API key is requested at runtime and is not saved by the app. For production use, do not use a shared/public device for API keys.

## GitHub Pages

Upload these files to a public repository, enable GitHub Pages from the `main` branch and `/root`, then open the Pages URL on Android. No build step is required.

## Flow

1. Enter story idea.
2. Define and lock the character.
3. Generate a local draft or optionally call ChatGPT API.
4. Approve each scene and copy prompts into Google Flow.
5. Add the Google Flow and Muse AI links later.
6. Copy the Muse handoff brief and manually upload the final video.
7. Export the project JSON if you want a backup.
