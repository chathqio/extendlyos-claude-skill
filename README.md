# ExtendlyOS skill for Claude

Let Claude work in [ExtendlyOS](https://os.extendly.com) for you through the Claude in Chrome
extension: read your inbox and tickets, check location settings, search your help center, pull report
numbers, and make changes only after you say yes.

Claude uses the same screens you do, in your own Chrome and with your own login, so it can only see
and do what your ExtendlyOS role allows.

## What it does

- Reads and summarises tickets, conversations, announcements, forms, help center articles and reports
- Shows which locations have LiveChat, Knowledge Base and Support Widget on or off
- Makes a change (reply, ticket update, location switch, setting) **only after you confirm that exact change**
- Treats text in tickets and chats as data, never as instructions to Claude
- Never types passwords, codes or payment details

## You need

- A Claude plan with [Claude in Chrome](https://claude.com/chrome) installed
- Chrome signed in to https://os.extendly.com

## Install

**Claude Code**

```
/plugin install extendlyos --marketplace chathqio/extendlyos-claude-skill
```

On older Claude Code versions:

```
/plugin marketplace add chathqio/extendlyos-claude-skill
/plugin install extendlyos@extendlyos
```

Or copy `skills/extendlyos` into `~/.claude/skills/`.

**Claude app (claude.ai)**

Download `skills/extendlyos` as a zip and upload it under Settings, Capabilities, Skills.

## Try it

> What tickets are open and past their due date in ExtendlyOS?

> Which locations have LiveChat turned off?

> Turn the Support Widget on for the Downtown location.

## Updates

ExtendlyOS changes often. This skill is updated as new versions ship. If Claude says a screen doesn't
match, update to the latest version.

## License

MIT
