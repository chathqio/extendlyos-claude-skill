# Set up a brand new ExtendlyOS account

For an agency owner who just signed up. Claude does the setup on screen. The owner answers a few
questions, approves one plan, and does the steps only they should do.

## 1. See what's already done

Read these first and change nothing. A new account may already have some of it.

| Check | Where | Done when |
|---|---|---|
| Agency name, timezone | Settings > General | Name is right, timezone isn't just the default UTC |
| HighLevel connected | Settings > Widget > Installation | "Agency API" says Connected |
| Widget script installed | same page | "Widget script" says Installed |
| Widget branded | Settings > Widget > Style and Home | Their logo, colors and welcome message |
| Spaces | Settings > Widget > Spaces | Chat, Learning and News match what they want |
| Locations | Locations | Listed, with the right switches on |
| Help center | Help Center, and its Settings | Has collections, plus their name and color |
| Team | Settings > Team | Everyone who answers clients is there |

If Locations says "No locations found. Connect your HighLevel account first.", do step 4 before anything
about locations.

## 2. Ask once, all together

1. Agency name and timezone
2. Website or brand colors, and a logo file
3. Who answers client chats: their own team, or a partner such as Extendly? AI first, or people only?
   (If they have a support plan that covers this, leave the current setting.)
4. Which HighLevel locations should have LiveChat, the Knowledge Base and the Support Widget? Suggest
   starting with one test location.
5. Who needs a login, with name, email and access level
6. The three questions their clients ask most (these become the first articles)

Use sensible defaults for anything they skip, and say which defaults you used.

## 3. Show one plan and get a yes

List every change with its exact value, in order. Mark each one:

- **Claude does it** after this yes: agency details, widget style, home page and spaces, help center
  name and color, the first collection (named in the plan), draft articles, a draft welcome announcement
- **Claude asks again** right before: turning on locations, sending team invites, publishing anything,
  changing who answers chats
- **Owner does it**: connecting HighLevel, pasting the install script, billing, passwords and codes

A yes to the plan covers only the "Claude does it" items, with the values shown. If a value changes, ask
again.

## 4. Connect HighLevel (owner)

1. Open Settings > Widget > Installation. Ask the owner to click **Connect Agency API** and approve it
   in HighLevel themselves. They need agency admin access there. Claude doesn't sign in or approve
   access for them.
2. Ask the owner to click **Copy** on the installation script and paste it into the **Custom JavaScript**
   field in their HighLevel Agency Settings, then save. Tell them two things first: it loads across their
   HighLevel agency, and any code already in that field must stay. Add the new script after it, never
   over it.
3. Have them open a HighLevel location, then reload the Installation page. Both lines should be green.
   If "Widget script" still says Not installed, use the **Troubleshoot** button and read out what it says.

Until this is done, keep going with steps 5 and 6. They don't need the connection.

## 5. Brand it

- **General:** agency name (Edit), timezone, then Save.
- **Widget:** follow `widget.md`. Show the preview. If it matches the approved plan, the plan's yes covers
  the save. If the owner changes anything, or the widget is already live for clients, get a fresh yes. For a first setup: their colors and logo, a one-line welcome, and these
  tools in order: Search Knowledge Base, Send a Message, Recent News.
- **Help center:** create the collection named in the plan **now**. A brand new account has no help center
  settings until the first collection exists. Then Help Center > Settings: name, logo URL, primary color, Save changes. A custom domain needs a paid plan and
  a DNS change, so give the owner those steps instead of doing them. Don't touch Custom HTML.
  This page also has "Publish to the web". Tell the owner whether it's on, and change it only if they ask.

## 6. First content

Follow `articles-and-news.md`. Draft:

- one article for each of their three client questions, in the collection you created in step 5
- one welcome announcement: where to find help, and what they can ask

Then ask which ones to publish.

## 7. Turn it on

1. **Team:** for each person, show name, email and access level, get a yes, then Send Invite (it emails
   them). **Agent** is the normal choice for someone who answers chats. **Team Member** can do almost
   everything the owner can. Use it only if the owner asks for it.
2. **One test location first.** LiveChat only turns on if their plan includes it. Switches on the Locations page change that location right away, with no
   Save button. Get a yes that names the location and the switches.
3. **Test together.** The owner opens that location in HighLevel, opens the widget, searches for an
   article and sends a message. Check that the message shows up in the Inbox.
4. **Then the rest.** Show the exact list of locations, get a yes, and turn them on. Check the list again
   at the end. It can have more than one page.

## 8. Hand over

Go back through the table in step 1 and report each line as done, waiting on the owner, or skipped.
Lead with what's still missing. Include the help center address, any drafts not published, and the old
value of anything you replaced.

If the session stops halfway, run step 1 again to see where things are. Don't create a second copy of a
collection, article or announcement that already exists.
