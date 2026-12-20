# Prompt Compressor

A lightweight, single-file web app that trims fluff and filler from AI prompts while keeping your core intent, fenced code blocks, and quoted text intact.

## Features

- **Three compression levels:**
  - **Light:** Removes greetings, closings, politeness, and conversational openers.
  - **Standard:** Trims filler modifiers and tightens wordy clauses.
  - **Aggressive:** Applies dense shorthand (`w/`, `w/o`, `bc`, `&`) and drops articles (`a`, `an`, `the`).
- **Live metrics:** Tracks word count, character count, estimated tokens (`~4 chars / token`), and total percentage saved as you type.
- **Safe preservation:** Fenced code blocks (```` ```...``` ````), inline code (`` `...` ``), and quoted text (`"..."`) are left untouched.
- **Built-in samples:** One-click examples for testing (Polite Email, Code Review, Long Brief).
- **Dark / Light mode:** Toggle themes in the top-right corner.
- **Zero dependencies:** Runs entirely in the browser from a single `index.html` file. No backend, no tracking, no build step.

## Usage

### Run Locally
Download `index.html` and open it directly in any web browser.

### Host on GitHub Pages
1. Upload `index.html` to the root of your repository.
2. Go to **Settings** → **Pages**.
3. Under **Source**, choose **Deploy from a branch**, select **main** and **/ (root)**, then click **Save**.

## License

This project is licensed under the [MIT License](LICENSE).