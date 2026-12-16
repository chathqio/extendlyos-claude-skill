# Redesign or edit the support widget

Settings > Widget has five tabs and a live preview on the right. In a narrow window the preview is hidden, so
widen it first. The preview updates as you edit,
**before** anything is saved, so you can show a design and change nothing.

| Tab | Address ends in | What's there |
|---|---|---|
| General | `/settings/widget/general` | Widget on or off |
| Style | `/settings/widget/appearance` | Light or dark mode, color theme (Classic, Lavender, Ocean, Forest, Sunset, or Custom with a primary and a background color), background style (solid, gradient, image), logo (PNG, JPEG, WebP or SVG, max 5 MB), launcher position, floating launcher, spacing from the edge |
| Home | `/settings/widget/home` | Title, welcome message, and the list of tools on the home page |
| Spaces | `/settings/widget/spaces` | Chat, Learning and News: show or hide each one, plus their settings |
| Installation | `/settings/widget/installation` | HighLevel connection, install status, install script |

**Home page tools:** Custom Link, Dedicated iFrame, Video Embed, Commonly Asked Questions, Send a
Message, Recent Articles, Popular Articles, Pinned Articles, Search Knowledge Base, Recent News,
Pinned News. Open a tool's arrow to edit it (a Custom Link has a title and a URL). Drag the handle to
reorder. The trash icon removes it.

**First chat message:** if an initial message is set for the chat, the support AI sends that exact message,
once per chat. If none is set, it sends a standard welcome. Show the exact wording and get a yes before
changing it, because clients see it word for word.

**Only want to see a look?** Note the current style, change it, take a screenshot, then reload without
saving and check the original is back. Skip the steps below.

## Steps

1. **Record what's there now.** Visit Style, Home and Spaces. Write down every current value, including
   each tool's title, URL and order. Show it to the user. There is no undo button, so this list is how
   you put things back.
2. **Ask only what you can't see:** brand colors (hex), logo file, and the two or three things their
   clients need most. If they gave a website, offer to read the colors from it. If they name one color,
   ask whether it's the background or the primary (button) color, then suggest a readable match.
3. **Propose one design** in a short list: mode, colors, title, welcome message, tools in order, spaces
   on or off. See "What makes a good widget" below.
4. **Build it in the preview without saving.** Take a screenshot and show it. Adjust until they like it.
5. **Get a yes for the save.** Say which tabs will be saved, name every tool being removed, and say that
   a live widget changes for their clients when you do. That yes covers the named removals.
6. **Save each tab you changed.** Every tab has its own Save button. After you click it, a
   "Confirmation Required" box appears: **click Confirm, or nothing is saved.** Wait for the
   "saved" message at the bottom right.
7. **Check it.** Reload the page and compare with the approved design. Tell the user what changed and
   give them the old values from step 1.

## Watch out for

- **Unsaved edits follow you between tabs.** If you tried something in the preview and the user said no,
  reload the page before you save anything else, so a rejected change can't be saved with it.
- **Uploading a logo** needs a file the user gives you. If you can't attach it, ask them to click Upload
  Logo themselves.
- **Chat has settings that change who answers clients** (Self Managed or External Management, AI first or
  Human Only). These aren't design. Leave them alone unless the user asks for that exact change.
- **A space that's off hides its content.** News posts don't show in the widget while the News space is off.
- If the preview stays on "Loading preview…", wait a few seconds and reload once. If it still doesn't
  load, tell the user you can't show the design before saving and let them decide.

- **Custom starts with colors already filled in.** Set both. In Dark Mode the preview may not match the
  background color exactly, and a dark primary color can make arrows and icons hard to see.

## What makes a good widget

- The title and welcome message say who is helping and what to do first. Short: one line each.
- Three to five tools. Put Search Knowledge Base or Send a Message first, not a promo link.
- Primary color readable on the background. Dark text on light, light text on dark.
- No test links, placeholder videos or default names left over.
- Every Custom Link opens the page it promises. Check each URL with the user.
