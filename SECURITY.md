# Security policy

## Reporting a vulnerability

Please report security problems privately, not in a public issue:

- **GitHub:** the repository's **Security** tab → **Report a vulnerability**
  (private vulnerability reporting is on), or
- **Email:** jamesccupps@proton.me

Say what you found, how to reproduce it, and which version you tested. You
will get an answer within a week. Fixes go into the next release, and the
changelog credits the report unless you would rather it didn't.

## Supported versions

Only the [latest release](https://github.com/jamesccupps/FlavorForge/releases/latest)
gets security fixes.

## What is in scope

FlavorForge is a desktop program and a command line tool with no server
component. The parts with security consequences are:

- **The Claude API key.** It is stored in `~/.flavorforge_config.json`,
  owner-only on Linux and macOS, and sent only to `api.anthropic.com`.
- **The AI Chef's network calls**: to the Ollama URL you configure, and to the
  Claude API. Nothing else leaves the machine.
- **The files it reads back**: the settings, the pantry and saved recipes in
  your home directory, which it must survive being damaged or hand-edited.

Recipe content from an AI model is shown as plain text and never executed.
