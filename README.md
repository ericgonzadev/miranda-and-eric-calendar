# Miranda & Eric wedding calendar

A one-page calendar for December 2026 through April 2027. It reads the **Items** tab of your Google Sheet every time it opens, so the sheet is the only thing you edit. No sign-in, no build step.

Site: https://ericgonzadev.github.io/miranda-and-eric-calendar/

## How it gets the data

The page asks Google for the sheet's Items tab directly from the browser. That only works while the sheet is shared as **Anyone with the link (Viewer)**: Share > General access in Google Sheets.

The sheet's link is in `index.html`, and this repository is public, so anyone who opens the calendar can also read the sheet. Keep confirmation numbers, passport names and card details out of it.

## Editing

Edit the sheet in Google Sheets, on the web or in the phone app. The calendar picks up changes when you switch back to its tab, every 5 minutes while it's open, or when you press **Refresh**. Nothing needs to be pushed.

- **Date**: when it's due or happens. Blank means no set date.
- **End date**: only for stays that span days (hotels). The calendar shades those days.
- **Type**: `Task` or `Event`. Events (the wedding, flights, hotel stays) label the calendar days.
- **Amount**: payments; open ones count toward the monthly totals.
- **Done**: checked when finished. Done items are hidden unless you tick **Show done**.
- **Status**: In progress, Needs input or Not started.
- **Part of**: the exact Item name of the task a sub-step belongs to.

The columns can be in any order, but keep the header names and the tab name **Items**. Keep each column to one kind of value (dates in Date, numbers in Amount): Google's reader drops a cell that doesn't match the rest of its column.

## Settings

At the top of the script in `index.html`:

- `sheet`: the Google Sheet's link.
- `tab`: the tab to read (`Items`).
- `gid`: the Items tab's id, the number after `#gid=` in its link. Used by the "Edit in the sheet" buttons.
- `weddingDate`, `firstMonth`, `lastMonth`: the countdown and the months shown.

Change a setting, then push: `git add . && git commit -m "Update settings" && git push`.

## Try it on your computer

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

`Wedding Todo List.md` is in `.gitignore`, so it never goes to GitHub.
