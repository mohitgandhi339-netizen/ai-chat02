# Archive — Personal Data Dashboard

A static, local-only dashboard for browsing your own exported data (chats,
contacts, photos, videos, documents). No backend, no network calls to any
external service — it only reads JSON/media files you place under `/datasets/`.

## Deploying

Just push this folder to GitHub and deploy with Vercel (or any static host).
No build step required.

## Folder structure

```
datasets/
  datasets.json              <- ["dad_export_2024", "old_phone_backup"]

  dad_export_2024/
    profile.json
    chats.json
    contacts.json
    photos/
      index.json              <- ["sunset.jpg", "trip.png"]
      sunset.jpg
      trip.png
    videos/
      index.json              <- [{"file":"clip1.mp4","duration":"0:42"}]
      clip1.mp4
    documents/
      index.json              <- [{"file":"notes.pdf","size":"340 KB"}]
      notes.pdf
```

### `datasets.json`
Array of folder names under `datasets/`:
```json
["dad_export_2024", "old_phone_backup"]
```

### `profile.json` (optional)
```json
{ "name": "Dad Export 2024" }
```

### `chats.json`
```json
[
  {
    "id": 1,
    "name": "Mom",
    "messages": [
      { "text": "Hey, call me when you're free", "time": "9:14 AM", "date": "Mon, Jun 2", "out": false },
      { "text": "Sure, calling now", "time": "9:20 AM", "date": "Mon, Jun 2", "out": true },
      { "text": "", "image": "photos/sunset.jpg", "time": "9:25 AM", "date": "Mon, Jun 2", "out": false }
    ]
  }
]
```
`out: true` renders as a sent (right-aligned) bubble; `out: false` as received.

### `contacts.json`
```json
[
  { "name": "Mom", "phone": "+1 555 0100", "email": "mom@example.com" }
]
```

### `photos/index.json`
```json
["sunset.jpg", "trip.png"]
```
Just filenames — actual image files live in the same `photos/` folder.

### `videos/index.json`
```json
[{ "file": "clip1.mp4", "duration": "0:42" }]
```

### `documents/index.json`
```json
[{ "file": "notes.pdf", "size": "340 KB" }]
```

## Why manifests instead of live directory reads

A static site (GitHub Pages / Vercel static hosting) can't list a folder's
contents at runtime — there's no server to ask "what files are in here?".
The `index.json` manifests solve this: regenerate them whenever you add or
remove files (a one-line script, or by hand for small datasets), then
redeploy. The UI code itself never needs to change.

## Updating data

To add a new dataset: create a new folder under `datasets/` with the files
above, and add its name to `datasets.json`. To update an existing one,
just replace the files/JSON and keep the manifests in sync. No UI code
changes needed either way.
