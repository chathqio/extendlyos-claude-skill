# Settings, team, help center setup and locations

Read the current value and write it down before changing anything, so it can be put back. If a button is
missing or greyed out, the user's role probably doesn't allow it. Say that and don't look for a way around.

## Settings pages

| Page | What's there | Notes |
|---|---|---|
| General | Agency name, account ID, domain, timezone | Agency name has its own Edit. Timezone needs Save |
| Team | Members and Invitations tabs, Invite, a role menu per person | Invite emails the person. The trash icon removes their access |
| Roles | Built-in roles and custom ones | See below |
| Tags | Name and one of ten colors | For contacts and tickets. The trash icon is the only control, so plan names first |
| Widget | Its own guide | `widget.md` |
| Message templates | Name, shortcut, category, body | `{{contact.name}}` and `{{agent.name}}` fill in by themselves |
| Email | An address that turns emails into tickets | Copy it. Forwarding is set up in the user's own email |
| Billing | Plan and cards | Read only. The user does anything involving payment |

**Tags, templates and roles save with one click** on Create and show a message at the bottom right. There is no draft.

## Team and roles

- **Agent** answers chats and tickets. **Viewer** only looks. **Team Member** can do everything the
  owner can except remove people or rename the agency. Suggest the smallest role that does the job.
- Before an invite, show the name, email and role and get a yes. Read the email back letter by letter.
- **The Invite box offers only Agency Owner (Admin), Team Member and Agent.** It doesn't list Viewer or
  custom roles. Invite as Agent, then use the role menu beside their name on Members. If the role you need
  isn't in that menu either, tell the user. Say before inviting that they'll have Agent access until then.
- Changing a role, inviting and removing someone each need their own yes. Never change the role of the
  person you're signed in as.
- **Custom role:** New Role, name and description, **Create & Edit**. It starts with **no** permissions.
  Tick what's needed, then Save. Each area has a "nav" permission that shows it in the menu and
  separate ones for what they can do there, so a person who answers tickets needs `nav:tickets`,
  `ticket:read` and `ticket:reply`, plus `ticket:manage` to change status, priority and tags.
- Name these to the user before ticking them: `ticket:delete`, `team:delete`, `role:manage`,
  `billing:manage`, `settings:manage`.

## Message templates

Agree the text first. Keep the shortcut short, with no spaces. Give related ones the same category.
Check for an existing template with the same job before adding another.

## Help center setup

- **New Collection** has an icon, name and description. **New sub-collection** goes inside one, up to
  five levels deep. Two levels is usually enough.
- **Agency only** on a collection hides it and everything in it from clients.
- Drag to reorder. A collection can be deleted only after its contents are moved or deleted.
- **Introduction:** an article's "..." menu has "Set as introduction". It becomes the first thing readers see.
- **New help center design (rolling out, so it may not show yet):** the Home page has a search bar, the newest
  articles, the Introduction, Pinned articles and the six largest categories.
- **Settings** (bottom left of Help Center): name, logo URL, favicon URL, primary color, preferred
  language, custom domain, header and footer HTML, Publish to the web, and the Deleted items tab.
  - A custom domain needs a paid plan and a DNS change the user makes.
  - Header and footer HTML can break the whole site. Don't change it unless the user gives you the code.
  - "Publish to the web" makes every public article readable by anyone. It always gets its own yes.

## Locations

If the page says "No locations found", HighLevel isn't connected yet. The owner connects it (see
`new-account-setup.md`, step 4).

- One row per HighLevel location: OAuth Access, LiveChat, Knowledge Base, Support Widget and Form.
- **LiveChat needs a plan that includes it.** If an "Upgrade required" box appears, click **Cancel** and
  tell the user. Never click Upgrade.
- **The form box at the top right is the default form for every location** that shows "Default Form". Its
  **X** clears it for all of them, so don't touch it unless that's the request. The "..." beside it previews
  or edits that form. To change one location, use the Form menu in its own row. Only published forms are listed.
- **The switches take effect right away, for real clients.** Name the location and the switch, get a yes,
  click once, reload, and read it back.
- Search by name first so only the row you want is showing. Two locations can have nearly the same name, so read the full row before clicking.
- The list has pages. For "all locations", go through every page and give the total you checked.
- **Re-Authorize HighLevel** and any OAuth step are for the owner. Claude doesn't approve access.
- For many locations, do one, check it, then do the rest from the approved list.

## Your own menu

The picture at the bottom left has Available (whether you're open for chats), theme, Profile,
Documentation and Logout. **Turning Available off can stop new chats reaching you**, so it needs a yes. The
bell shows notifications, with All, Mentions and Unread.

## Deleting

- **Roles and tags delete the moment you click the trash icon.** There is no confirmation box, so get the yes first
  and check the name on that exact row.
- Templates, forms, announcements and articles have a delete button. The form box doesn't name the form, so check
  which card you opened.
- Tickets have no delete button on screen. Set the status to Done.
