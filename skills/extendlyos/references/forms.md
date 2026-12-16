# Forms

Open Forms. Each card shows Draft or Published. **Templates** (top right) has Global templates and the
user's own, with Preview and Use template. Look there before building from nothing.

The card's "..." menu has Edit, Rename, View responses, Save as template, Archive and Delete. Archive
and Delete are next to each other, so take a screenshot before clicking.

## Build one

1. Agree the questions in chat first: label, type, required or not, and the order. If the user already
   gave all of that, go ahead.
2. Click **New Form**, type the name in the box that opens, click **Create Form**. It opens as a Draft.
3. **Drag** each item from the left panel onto the page. Clicking an item does nothing. Drop it in the
   empty space below the last item, inside the dashed box, and take a screenshot after each one.
   A drag can miss without any message. Start in the middle of the item's name, and repeat a little higher if it isn't there. New items arrive
   with plain labels: a Text Input says "Text" and a Dropdown says "Select".
   **If your browser can't drag here** (Grok Build's says "Drag start was prevented by the page"), ask the user to
   drag the items on, and tell them which ones in which order. The keyboard doesn't work for this. Then carry on
   from step 4 yourself. GHL Mapping below also needs dragging.
   - Layout: Title, Subtitle, Paragraph, Rich Text, Separator, Spacer, Image / Media, Page Break, Page Name
   - Fields: Text Input, Textarea, Email, Number, Date, Dropdown, Checkbox, Radio Group, Color Picker,
     Monetary, URL, Hidden Field, File Upload
4. Click the item on the page to open its properties on the right. A text field has Label, Placeholder,
   Helper text and Required. A Dropdown also has **Options**: type one, press Enter, type the next. It starts
   empty.
   New fields start as **not** required. A red star on the label means required.
5. **After typing a property, press Tab and wait until the new text shows on the page before Save.** If you click Save straight
   away, it says "Form saved" but the last edit is lost.
6. Click **Save**, then reload and check every label, the options, the red stars, and that it still says Draft. Click a Dropdown to see all its options; the page shows only the first. "Form saved" alone isn't proof.
7. Show the user with **Preview**.
8. **Publish** only after a yes for that form. It's a separate button next to Save.

Use **+** beside "Page 1" to add a page. **Discard changes** drops everything since the last save.

## GHL Mapping

This sends answers to custom values in a HighLevel location, so it decides what gets written into a
client's account. Show the full list of pairs and the location, and get a yes first.

1. Save the form first. Fields that aren't on the saved form don't show up here.
2. Open **GHL Mapping** and choose the location. If it says "No custom values exist", the user has to create
   them in HighLevel. If no locations are listed, HighLevel isn't connected.
3. Drag the **custom value** from the left into the middle. A box appears under its name.
4. Drag the **form field** from the right into that box. Its name shows inside.
5. Take a screenshot and check each pair. Then **Save Mapping**, reload, open it again and check once more.

## Responses

Open the form's **Submissions** tab inside the editor, or "View responses" on the card. They can contain personal details.
Summarise what was asked for and don't copy whole submissions into chat.

## Which location uses which form

That's set in the Form column on the Locations page. **Only published forms can be chosen**, so a draft
needs a yes to publish first, then a yes for the location. See `settings-and-locations.md`.
