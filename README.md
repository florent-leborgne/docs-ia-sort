# Docs Card Sort

A lightweight, single-file web app for running collaborative card sorting exercises on documentation navigation. Built for reorganizing the Elastic documentation L1/L2 navigation structure.

## What it does

The app lets you (and colleagues independently) drag and rearrange navigation items ("cards") across categories ("buckets"), then clearly see what changed compared to the original structure.

### Status badges

Every card is automatically tagged based on how it differs from the original:

| Badge | Meaning |
|---|---|
| **New** | Card was added — didn't exist in the original |
| **Moved** | Same title, placed in a different bucket |
| **Renamed** | Title changed, still in the same bucket |
| **Moved+Renamed** | Both title and bucket changed |
| **Removed** | Deleted from the nav (shown as a ghost card) |

Unchanged cards have no badge.

## How to run it

No build step, no server, no dependencies.

1. Clone or download this repository
2. Open `index.html` in any modern browser

```
open index.html
```

That's it.

## How to use it

### Your session

- Enter your name in the **Session** field at the top right — this namespaces your work in the browser's local storage so colleagues using the same machine don't overwrite each other.

### Rearranging cards

- **Drag** a card from one bucket to another
- **Double-click** a card title to rename it (press Enter or click away to confirm)
- **Double-click** a bucket title to rename the bucket

### Managing cards and buckets

- Click **+ Add card** at the bottom of any bucket to add a new item
- Click **+ New bucket** at the end of the board to create a new category
- Hover a card and click **Remove** to delete it (it appears as a ghost in its original bucket)
- Hover a ghost card and click **Restore** to bring it back
- Hover a bucket header and click **✕** to delete the bucket

### Saving and sharing

| Action | How |
|---|---|
| **Save** | Click **Save** or press `Cmd/Ctrl+S` — saves to your browser's local storage under your session name |
| **Export** | Click **Export JSON** to download a `.json` snapshot of your current arrangement |
| **Import** | Click **Import JSON** and paste a colleague's exported JSON to load their arrangement |
| **Reset** | Click **Reset** to discard all changes and return to the original navigation |

### See all changes at a glance

Click **Show changes** to open the diff panel on the right. It lists every change grouped by type (added, moved, renamed, removed) with arrows showing before → after.

## Collaboration model

Each person works **independently** in their own browser:

1. Everyone opens `index.html` and enters their name as the session key
2. Everyone makes their own changes
3. To compare, export your JSON and share it — colleagues import it to see your version
4. Discuss and iterate

There is no real-time sync by design — the goal is to collect independent perspectives before converging.

## Source data

The original navigation is seeded from the **Elastic documentation** site (`elastic.co/docs`) as of March 2026, specifically the LLM-optimized zip export. It includes:

- **11 L1 sections** (buckets)
- **~110 L2 items** (cards)

The original data is frozen in the app — it's used only as a reference baseline for computing change status. Your edits never modify it.

## File structure

```
docs-card-sort/
├── index.html   ← the entire app (HTML + CSS + JS, no dependencies)
└── README.md
```
