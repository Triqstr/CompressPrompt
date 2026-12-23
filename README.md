# Prompt Compressor

> **Alpha:** This is an early version, so expect mistakes and changes. Keep a copy of your original prompt, and read the compressed version before you use it, because removing words can change the meaning. Take extra care in Aggressive mode.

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

## Project status

**Alpha** means the app is at an early stage and has had very little real use. Its main features are in place, but it may still cut words that matter.

Goals before 1.0:

- Use it on a wide range of real prompts and fix any that change meaning.
- Have other people try it and report what goes wrong.
- Add a set of repeatable tests for the compression rules to this repository.
- Check it in the main browsers, on both computers and phones.

The app does not save your prompts. Closing or reloading the page clears them, so copy anything you want to keep into a file of your own.

Please report bugs on the [Issues page](https://github.com/Triqstr/CompressPrompt/issues). Include the original prompt, the level you chose, and the result, but leave out anything private.

## Support Prompt Compressor

Prompt Compressor is free. If it is useful to you, you can support it on [Ko-fi](https://ko-fi.com/futureflow). There is also a **♥ Donate** link at the top of the page.

## How this was made

I am not a programmer by background. The code was written with the help of an AI assistant (Claude, by Anthropic), and I direct the design. So far, most of the testing has been done by the AI assistant. I have tried the app myself with one sample prompt, at the Standard and Aggressive levels. Bug reports and code reviews are welcome.

## License

This project is licensed under the [MIT License](LICENSE).
