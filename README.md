# ExtendlyOS skill for Claude

Let Claude work in [ExtendlyOS](https://os.extendly.com) for you through the Claude in Chrome
extension: set up a new account, redesign your support widget, write help articles and announcements,
read your inbox and tickets, and pull report numbers. It makes changes only after you say yes.

Claude uses the same screens you do, in your own Chrome and with your own login, so it can only see
and do what your ExtendlyOS role allows.

## What it does

- **Sets up a new account with you:** checks what's missing, asks a few questions, shows one plan, then
  does the branding, widget, first articles and locations. You connect HighLevel and paste the install script
- **Redesigns your widget** in the live preview, so you see it before anything is saved
- **Writes help center articles and announcements** as drafts, and publishes only the ones you pick
- **Works your tickets:** finds, creates, assigns and tags them, and drafts replies for you to approve
- **Builds forms**, and sets up your team, roles, tags, message templates and help center
- Reads and summarises tickets, conversations, announcements, forms, help center articles and reports
- Shows which locations have LiveChat, Knowledge Base and Support Widget on or off
- Makes a change (reply, ticket update, location switch, setting) **only after you confirm it**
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

**Other AI tools**

The guides are plain Markdown, so other assistants that accept skill files can read them. Doing the steps
needs browser control in your own signed-in Chrome. This skill is written for and tested with Claude in
Chrome. It hasn't been tested with other assistants.

## Try it

> I just signed up for ExtendlyOS. Set up my account with me.

> Redesign my widget to match my website. Show me the preview before you save.

> Write a help article on how to book an appointment and save it as a draft.

> Build an intake form with name, email and business type.

> What tickets are open and past their due date in ExtendlyOS?

> Which locations have LiveChat turned off?

> Turn the Support Widget on for the Downtown location.

## Updates

ExtendlyOS changes often. This skill is updated as new versions ship. If Claude says a screen doesn't
match, update to the latest version.

### 1.1.0

- New guide: set up a brand new account
- New guide: redesign the widget
- New guide: write help center articles and announcements
- New guide: inbox, tickets and reports
- New guide: forms
- New guide: team, roles, tags, message templates, help center settings and locations

## License

MIT
