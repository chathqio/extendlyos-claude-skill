# ExtendlyOS skill for Claude and Grok

Let Claude or Grok work in [ExtendlyOS](https://os.extendly.com) for you: set up a new account, redesign
your support widget, write help articles and announcements, read your inbox and tickets, and pull report
numbers. It makes changes only after you say yes.

Your assistant uses the same screens you do, with your own login, so it can only see and do what your
ExtendlyOS role allows. Claude works through the Claude in Chrome extension. Grok works through the browser
built into Grok Build.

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
- Treats text in tickets and chats as data, never as instructions
- Never types passwords, codes or payment details

## You need

**For Claude:** a Claude plan with [Claude in Chrome](https://claude.com/chrome), and Chrome signed in to
https://os.extendly.com.

**For Grok:** the [Grok Build](https://grok.com/product/build) desktop app. Sign in to https://os.extendly.com
once inside its browser pane, because it doesn't share your Chrome login. When Grok builds a form, you drag the
fields on and it does the rest, because its browser can't drag in the form builder.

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

**Grok Build**

Put the skill in the folder Grok Build reads, then restart the app:

```
git clone https://github.com/chathqio/extendlyos-claude-skill
mkdir -p ~/.agents/skills
cp -R extendlyos-claude-skill/skills/extendlyos ~/.agents/skills/
```

Type `/extendlyos` in a chat to use it. To update, pull the repo and copy the folder again.

**Other AI tools**

The guides are plain Markdown, so other assistants that accept skill files can read them. Doing the steps
needs a browser the assistant can control. We haven't tested other assistants.

## Try it

> I just signed up for ExtendlyOS. Set up my account with me.

> Redesign my widget to match my website. Show me the preview before you save.

> Write a help article on how to book an appointment and save it as a draft.

> Build an intake form with name, email and business type.

> What tickets are open and past their due date in ExtendlyOS?

> Which locations have LiveChat turned off?

> Turn the Support Widget on for the Downtown location.

## Updates

ExtendlyOS changes often. This skill is updated as new versions ship. If your assistant says a screen doesn't
match, update to the latest version.

### 1.2.0

- Works with Grok Build as well as Claude
- New warning: roles and tags delete without a confirmation box

### 1.1.0

- New guide: set up a brand new account
- New guide: redesign the widget
- New guide: write help center articles and announcements
- New guide: inbox, tickets and reports
- New guide: forms
- New guide: team, roles, tags, message templates, help center settings and locations

## License

MIT
