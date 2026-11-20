# Hush

Hush is a lightweight lyrics browser for finding song lyrics, following synchronized lyrics, and watching music videos.

## Features

- Search songs by title or artist
- Switch between LRCLIB and lyrics.ovh providers
- View plain or synchronized lyrics
- Sync lyrics in list or focus mode
- Open tracks on YouTube or embed a matching video
- Customize theme, typography, size, alignment, accent color, and display style
- Save personal display preferences locally

## Run locally

Open `index.html` directly in a browser, or serve the repository with a local static server:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## APIs

Hush uses public lyrics and music-search services. An optional YouTube Data API v3 key may be added to the `YT_API_KEY` constant in `index.html`.

## License

No license has been specified for this project.
