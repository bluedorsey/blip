# Blip

An app assistant character: a soft, springy blob that blinks, winks, and follows your pointer.

## Screenshots

<!-- Add your images to screenshots/ as 1.png, 2.png, 3.png and 4.png -->

| | |
|---|---|
| <img width="660" height="635" alt="image" src="https://github.com/user-attachments/assets/6f7d07de-5287-4da3-9df2-51ccfcc8c20d" />
| <img width="367" height="756" alt="image" src="https://github.com/user-attachments/assets/5fbebcf7-ecb7-40a4-a072-487c994bf718" />
| <img width="370" height="748" alt="image" src="https://github.com/user-attachments/assets/583c3646-7b81-4483-b925-de9d955136c1" /> 
|<img width="573" height="252" alt="image" src="https://github.com/user-attachments/assets/b4a77664-8364-4dcc-9c3c-288ca0a97e2d" /> |

## Features

- Nine moods: happy, cheeky, thinking, listening, talking, sleeping, celebrating, confused, sad
- Eyes and face track the pointer
- In-app examples: onboarding, chat, empty state, loading, error, and a sneak-in reminder

## Run locally

The pages load each other over HTTP, so serve the folder instead of opening the file directly:

```bash
python -m http.server 8000
```

Then open <http://localhost:8000/Blip%20Assistant.dc.html>. An internet connection is needed, as React and the Archivo font load from a CDN.

## Files

| Path | Contents |
|---|---|
| `Blip Assistant.dc.html` | Character sheet and app screens |
| `Blob.dc.html` | The Blip component (`mood`, `size`, `track`) |
| `support.js` | Runtime for `.dc.html` files (generated, do not edit) |
| `_ds/` | Modernist design system styles |
