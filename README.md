# Homebrew tap for AtAt

[AtAt](https://atatapp.com/): `@ for people. @@ for AI.`

Type `@@` in any Mac text field to call in Claude Code, Codex, your own API key, Ollama, or Siri AI. It sees your screen and puts the answer right where you were typing, without switching apps or copy-paste.

## Install

```bash
brew install --cask xinyao27/tap/atat
```

Or tap the repository first and use the short cask name:

```bash
brew tap xinyao27/tap
brew install --cask atat
```

In a `Brewfile`:

```ruby
tap "xinyao27/tap"
cask "atat"
```

Requires an Apple silicon Mac on macOS 15 (Sequoia) or later. AtAt updates itself after install.

## What's inside

- [Use Claude Code & Codex anywhere on Mac](https://atatapp.com/blog/introducing-atat): call your CLI agents, API keys, Ollama, or Siri AI in any app, or hand off with `⌘Return`
- [`atat` CLI & Agent Skills](https://atatapp.com/cli): let Claude Code, Codex, and local agents capture Mac windows, stitch scrolling pages, read clipboard history and Finder selections, and share local Git Memory ([`xinyao27/atat-skill`](https://github.com/xinyao27/atat-skill))
- [How to paste & send screenshots to Claude Code on Mac](https://atatapp.com/blog/send-screenshot-to-claude-code-mac): capture areas, windows, or scrolling pages and hand them straight to your agent
- [AI autocomplete for Mac (TabTab)](https://atatapp.com/blog/tabtab-ai-autocomplete-mac): inline Tab AI autocomplete in every Mac app using your own model
- [Mac screenshot tool](https://atatapp.com/mac-screenshot-tool), [scrolling capture](https://atatapp.com/scrolling-screenshot-mac), [clipboard history](https://atatapp.com/blog/how-to-see-clipboard-history-mac), and [voice dictation](https://atatapp.com/blog/wispr-flow-alternative)

Prefer the direct installer? [Download the DMG](https://atatapp.com/download) or browse [AtAt extensions](https://atatapp.com/extensions). Also available on [Setapp](https://setapp.com/apps/atat).
