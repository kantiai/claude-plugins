# Kanti Voice for Claude Code

**Claude, out loud.** Start a long job, walk away, and hear "All 212 tests pass" from the next room. A small English voice speaks on your own computer: no API key, no account and no cloud.

[![Type a sentence and hear it made in your browser](https://raw.githubusercontent.com/kantiai/kanti-tts/main/assets/card.png)](https://kantiai.com/?utm_source=claude-code&utm_medium=listing)

[Hear it at kantiai.com](https://kantiai.com/?utm_source=claude-code&utm_medium=listing) · [All toolkits](https://github.com/kantiai/kanti-sdk) · [A voice of your own](https://kantiai.com/for-products/)

In Claude Code:

```
/plugin marketplace add kantiai/claude-plugins
/plugin install kanti-voice@kantiai
```

Then ask:

- "Run the tests and tell me out loud when they are done."
- "Read me the summary out loud."
- "Save this paragraph as intro.wav."
- Or type `/kanti-voice:voice Your coffee is ready.`

It needs Node 18 or later on macOS, Windows or Linux (with `aplay` or `paplay`). It speaks only when you ask.

The plugin has one skill and one [MCP server](https://github.com/kantiai/kanti-tts-mcp). Both are Apache-2.0.
