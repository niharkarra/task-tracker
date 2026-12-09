# Task tracker

A personal tracker for tasks, bills and document expiry dates.

Live site: https://niharkarra.github.io/task-tracker/

## Where the data lives

This repo is public and holds only the page code (`index.html`). It contains no tasks, bills or dates.

The data is stored in a separate private repo, in `data.json`. The page reads and writes that file through the GitHub API, using a fine-grained token that you paste once per browser with the **Sync** button. The token is kept in that browser's localStorage and can only read and write the private data repo.

Without sync set up, the page keeps everything in the browser's localStorage only.

## Sections

- **Today's Tasks (Urgent)** and **Total Tasks Pending**: task cards you can drag between the two sections. Ticked tasks stay visible with a strikethrough.
- **EB-1A**: tasks marked `eb: true` appear only here, grouped by due date. Drag a card in or out of the section, or tick "EB-1A task" in the edit dialog.
- **Bills to pay**: grouped by month with a total for each month. Monthly bills move to the next month when marked Paid.
- **Document expiry dates**: one row per document type and one column per person, with a badge showing how long until each date.

## Backup

**Export JSON** downloads all data. **Import JSON** merges a file into the current data by item id, so importing the same file twice does not create duplicates.
