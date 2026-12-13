# Sprezzatura

Sprezzatura is a fork of **[effortless](https://github.com/HeyCubit/effortless)** by
**[HeyCubit](https://github.com/HeyCubit)**: a plugin for [Claude Code](https://claude.com/claude-code) that takes care
of the small decisions while you work.

- **Picks the reasoning effort for each prompt.** A quick question runs at low effort, a big refactor at high, so you
  don't pay for deep thinking you don't need. A small Haiku "judge" makes the call in about a second.
- **Shows how full the chat is,** measured against the point where Claude Code will auto-compact (about 400k tokens on
  1M-context models), not against the model's full window. So 45% really means you're about halfway to a compaction.
- **Counts down the prompt cache.** While the cache is warm, the next message is cheap and fast. When it goes cold, you
  get a nudge to compact first.
- **Helps you move on cleanly:** one-click Compact, a Handoff that writes a summary for a fresh chat, and a warning
  when you're close to your usage limits.

## Credit

Almost everything here is HeyCubit's work, used under the MIT licence (see [LICENSE](LICENSE)). If you like it, go
and star [the original](https://github.com/HeyCubit/effortless).

What this fork changes:

- The context percentage is measured against the autocompact window instead of the model's full window.
- The second plugin (textless), the website and the bug-report service are removed; links point to this repository.
- Renamed to Sprezzatura (`/sprezzatura`), so it can be installed next to, or instead of, the original.

## Install

In Claude Code's chat box:

```text
/plugin marketplace add LaKakaReal/sprezzatura
```

```text
/plugin install sprezzatura@sprezzatura
```

Then run `/reload-plugins` or restart Claude Code. If you have effortless installed, uninstall it first: both would
draw their bars above the prompt.

## Use

- `/sprezzatura settings`: effort range, judge, handoff, looks
- `/sprezzatura setup`: the short first-run setup again
- `/sprezzatura stats`: what the automatic effort saved this session
- `/sprezzatura debug`: what it sees, including which window the context % is measured against

## Licence

MIT. Original work © 2026 HeyCubit; see [LICENSE](LICENSE).
