<div align="center">

<img src="icons/icon128.png" width="96" height="96" alt="Docs Live Typer icon">

# Docs Live Typer

**Watch text appear in Google Docs as if someone is typing it: live, one keystroke at a time.**

A Chrome side panel for testing the Google Docs editor and demoing what live typing looks like.

![Manifest V3](https://img.shields.io/badge/Manifest-V3-3B6FF5)
![Chrome 116+](https://img.shields.io/badge/Chrome-116%2B-3B6FF5)
![No build step](https://img.shields.io/badge/build-none-555)
![License: MIT](https://img.shields.io/badge/license-MIT-555)

<img src="docs/images/main.png" width="300" alt="The side panel: text box, Humanize and Start">&nbsp;&nbsp;&nbsp;<img src="docs/images/settings.png" width="300" alt="The Settings section">

</div>

---

## Features

- **Real keystrokes.** Text arrives in Docs one character at a time, through Chrome's own input pipeline. Line breaks become real paragraphs.
- **Natural rhythm.** Speeds vary, common letter pairs come faster, there are pauses after punctuation and short bursts of words, plus optional fatigue and typos that get fixed.
- **Runs in the background.** Close the panel or switch tabs and it keeps typing. Pause from anywhere with **Alt+Shift+P**.
- **Timing log.** Download a CSV of every run: speed, pauses, typos and keystroke latency.
- **Humanize in one click.** Press **Let's go** and the text in the box is rewritten by [humanizeai.pro](https://www.humanizeai.pro/), then typed if you like. Everything is on one screen.
- **A polished dark theme.** Layered surfaces, accessible contrast, keyboard friendly. No frameworks, no tracking, no build step.

## Quick start

**1. Install** (about a minute)

```bash
git clone https://github.com/satvikdaram/docs-live-typer.git
```

1. Open `chrome://extensions` and turn on **Developer mode** (top right).
2. Click **Load unpacked** and choose the `docs-live-typer` folder.
3. Pin **Docs Live Typer** from the puzzle-piece menu.

**2. Type your first doc**

1. Open a blank doc at [docs.new](https://docs.new).
2. Click in the doc where you want the text.
3. Click the extension icon. The side panel opens.
4. Paste some text and press **Ghost**. Typing begins right away.

> Chrome shows a bar saying the extension *"started debugging this browser"*. That's expected: it's how real keystrokes reach Docs. Leave it open.

## Controls at a glance

| Want to… | Do this |
|---|---|
| Change speed | **Slow** / **Normal** / **Fast** / **Turbo**, or **Settings → Custom speed** (up to 300 WPM) |
| Pause or resume | Main button, or **Alt+Shift+P** from any tab |
| Stop | **Stop** (what's typed stays) |
| Add typos, bursts or fatigue | **Settings → Behavior** |
| Change pause lengths | **Settings → Pauses** |
| Get the timing data | **Download timing log** after a run |
| Humanize text first | **Let's go** (with *Start typing after humanizing* on, it types right after) |
| Humanize more than 200 words | Highlight about 170 words, press **Let's go**, then the next part |
| See humanizeai.pro itself | **Show site** (it runs invisibly behind the panel); **← Back** hides it |

## Documentation

| | |
|---|---|
| [User guide](docs/guide.md) | Every feature, step by step |
| [Troubleshooting](docs/troubleshooting.md) | Fixes for the common hiccups |
| [Customizing](docs/customizing.md) | Change the typing rhythm and defaults |
| [How it works](docs/how-it-works.md) | Architecture, permissions, design notes |

## FAQ

**Why does Chrome say it's being debugged?**
Google Docs ignores fake JavaScript key events, so the extension sends real ones through Chrome's debugger API. Chrome always shows that bar when an extension does this. [More](docs/troubleshooting.md#the-started-debugging-this-browser-bar)

**Does it send my text anywhere?**
No. The Typer only talks to your own Chrome. Nothing is collected or uploaded. **Let's go** sends your text to humanizeai.pro, the same as using that site yourself, under its own terms.

**Will it work on Google Slides, Sheets or other sites?**
No. It only types into Google Docs documents in edit mode.

**Can I change how it types?**
Yes. Most things are in **Settings**, and every timing number is in [`timing.js`](timing.js). See [Customizing](docs/customizing.md).

## Contributing

Issues and pull requests are welcome. It's plain HTML, CSS and JavaScript: edit a file, click reload on `chrome://extensions`, and test on a blank doc. See [How it works](docs/how-it-works.md) for a tour of the code.

## License

[MIT](LICENSE). Not affiliated with Google or humanizeai.pro.
