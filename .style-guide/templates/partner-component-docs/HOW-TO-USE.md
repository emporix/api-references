# How to use this template

Documentation is always required with a Partner Library component. Fill in the Markdown files in this pack and send them with your submission. Emporix turns your content into the published Partner Components guide.

## Files in this pack

| File | Required | What to write |
| --- | --- | --- |
| `overview.md` | Yes | What the component does, who it is for, and what the customer receives |
| `prerequisites.md` | Yes | What the customer needs before they start |
| `developer-guide.md` | Yes | Setup after purchase: Management Dashboard settings, API keys, storefront code, environment variables, connections to other systems |
| `user-guides.md` | Yes | Everyday tasks in the Management Dashboard |
| `troubleshooting.md` | Yes | Common problems, causes, and what to do |
| `SUMMARY.md` | Yes | The list of pages in your guide |

## How to fill it in

1. Open each file and read the **Guidance** note at the top.
2. Replace every `{{placeholder}}` with your content, including the `description` line at the top of the file.
3. Delete the **Guidance** note.
4. Put your screenshots in an `images` folder next to the Markdown files.
5. Update `SUMMARY.md` if you add, remove, or split pages.
6. Send the Markdown files and the `images` folder as one ZIP file.

Before you send, search the files for `{{` and `Guidance`. Neither should appear.

## How to write

Write for Emporix customers who have bought your component. Emporix publishes your guide for them.

* **Address the reader as "you".** For example, "Open **Settings**", not "The user opens Settings".
* **One page, one goal.** Say what the reader has when they finish.
* **Procedures:** what they need first, then numbered steps with one action each, then the result they can check.
* **Bold** the names of buttons, menus, and fields exactly as they appear on screen.
* **Headings:** `#` for the page title in title case, `##` for sections in sentence case. Use one `#` per page.
* **Description:** one or two full sentences, under 200 characters, saying what the page is about.
* **Scope:** describe only what your component adds. Link to the Emporix documentation for platform features instead of repeating them.

## Screenshots

* Add a screenshot only where it helps the reader find something on screen.
* Put it right after the step it shows. Copy the `<figure>` line from the template.
* Fill in `alt` with what the image shows, and the caption with a short phrase, for example "New campaign dialog".
* Use PNG, crop to the relevant part of the screen, and hide customer or personal data.
