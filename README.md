# Selector

Selector is a small Tkinter desktop application that randomly chooses one item from a collection of saved lists.

## Requirements

- Python 3.9 or newer
- Tkinter, which is included with most Python installations. On some Linux distributions it is provided by a separate `python3-tk` package.

## Run

From this directory:

```bash
python Selector.py
```

Build a working list in the editor with **Add item**, then click **Save to gallery** to persist it to `lists.json` beside the script. Select a saved list from its colorful gallery tile, rename it, delete it, or choose an item from it.

The item panel uses colorful, rounded **Blobs**. Click a blob to open **Rename**, **Add tag**, or **Delete** actions. Each item's clickable tag chip offers **Add tag** and **Edit tag**. Tags default to the current working list; enable **Show tags from all gallery lists** only when you want to browse tags from other lists. Use **+ NEW TAG** to define a tag and multiplier. Duplicate tag names keep their existing multiplier.

An item's effective chance is its normal weight multiplied by every assigned tag multiplier. For example, `pop = 0.5` and `recommended = 2.0` combine to an overall multiplier of `1.0`.

Clicking **Choose for me!** cycles through the available items like a slot machine for a fixed five seconds before landing on the weighted result. The chosen item appears in a closeable popup window.

## Current scope

Lists persist locally in a versioned JSON file when explicitly saved. The option model, repository, and selection behavior are separated from the Tkinter interface so future versions can add import/export and more advanced weighting without putting that logic in the widgets.

## Project files

- `Selector.py` - application entry point, selection model, and Tkinter interface.
- `ARCHITECTURE.md` - design boundaries and planned evolution.

## Web / phone version

`index.html` is a standalone, dependency-free web version of Selector for phones and other browsers. It uses the same weighting rules and the same `lists.json` format.

- **Data** is stored in the browser's `localStorage` on each device. Use **••• → Import lists.json** to load lists from the desktop app and **Export backup** to save them. Import merges lists by ID.
- **Hosting:** push this folder to a GitHub repository, then enable **Settings → Pages → Deploy from branch (main, / root)**. `lists.json` is in `.gitignore` so your personal lists stay off the public site.
- **Install on a phone:** open the Pages URL. On iPhone, use Safari's Share → *Add to Home Screen*. On Android, use Chrome's menu → *Add to Home screen*.
