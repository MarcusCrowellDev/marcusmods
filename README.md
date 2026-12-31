# Marcus's Mods

**Three mods for Claude Code.** Take one or all: each works without the others.

In a Claude Code terminal session, or in the shell with `claude plugin` in place of `/plugin`, add this marketplace once:

```
/plugin marketplace add MarcusCrowellDev/marcusmods
```

Then install the mods you want, and run `/reload-plugins`. The desktop app reads the same settings, so they work there too, from the next session on.

## [Theme Hub](https://github.com/MarcusCrowellDev/claude-theme-hub)

Pick a theme for Claude Code, then ask Claude to make it yours.

```
/plugin install theme-hub@marcusmods
```

[![The same Claude Code conversation shown in four themes in turn: dark blue, white, dark olive and cream](https://raw.githubusercontent.com/MarcusCrowellDev/claude-theme-hub/main/docs/media/theme-hub.gif)](https://github.com/MarcusCrowellDev/claude-theme-hub)

## [Holodeck](https://github.com/MarcusCrowellDev/claude-holodeck)

A live dashboard in a pane beside your conversation: context, cost, usage limits, permission checks and every subagent. It is based on [flightdeck](https://github.com/scasella/claude-flightdeck) by Stephen Casella.

```
/plugin install holodeck@marcusmods
```

[![The Holodeck pane beside a Claude Code conversation: three subagent cards appear and run, then two finish and become rows](https://raw.githubusercontent.com/MarcusCrowellDev/claude-holodeck/main/docs/media/holodeck.gif)](https://github.com/MarcusCrowellDev/claude-holodeck)

## [BCK: Brother's Cache Keeper](https://github.com/MarcusCrowellDev/claude-bck)

What every turn cost, and how long your prompt cache stays warm. If you step away, BCK can keep the cache warm for you.

```
/plugin install bck@marcusmods
```

[![The BCK line above the prompt: 59:28 left, a cost bar that is mostly cache writes, a turn cost of $1.85, and a breakdown of read, write, output and cache rebuild costs](https://raw.githubusercontent.com/MarcusCrowellDev/claude-bck/main/docs/media/bck.png)](https://github.com/MarcusCrowellDev/claude-bck)

## Good to know

| Mod | Needs Claude Code |
|---|---|
| Theme Hub | 2.1.333 or later |
| Holodeck | 2.1.311 or later |
| BCK | 2.1.341 or later |

- **Tested by hand on Windows.** On macOS and Linux the automated tests pass, but nobody has checked how the mods look there yet.
- **Mods aren't sandboxed.** They run inside Claude Code with your permissions. Each mod's page says what it can reach, and explains the warning that an install can print.
- **Updates** don't come by themselves unless you turn on auto-update for `marcusmods`, under **Marketplaces** in `/plugin`.
- **Something wrong, or an idea?** Open an issue in that mod's own repository.

## License

[MIT](LICENSE), copyright (c) 2026 Marcus G Crowell. Each mod has its own license file.

This is an unofficial project. Anthropic didn't make it and doesn't endorse it.
