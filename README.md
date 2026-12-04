# VAM Enterprises website

This is a plain static website. It has no package manager, build step, environment variables, or backend server.

## Run locally

Open PowerShell in this folder (`C:\Users\SATISH\Desktop\VAM`) and run one of these options.

### Python (recommended)

```powershell
py -m http.server 8000
```

If `py` is unavailable but Python is installed:

```powershell
python -m http.server 8000
```

Open <http://localhost:8000> in your browser. Stop the server with `Ctrl+C`.

### Node.js

```powershell
npx --yes http-server . -p 8000
```

Open <http://localhost:8000>. This one-off command needs Node.js/npm and may download `http-server` if it is not already cached. Stop with `Ctrl+C`.

### No server

You can double-click `index.html` to preview it, but use the local server for normal development so browser behavior matches a hosted website.

## Settings

- **Dependencies:** none. Google Fonts and the images are loaded from external URLs, so those assets need an internet connection.
- **Business contact:** update the email, phone number, and location in `index.html` if they change. The inquiry form currently opens the visitor's configured email app and fills in a message to `vamenterprisesind@gmail.com`. It does not send the message automatically. For server-side delivery, connect a form provider or backend and replace the form submit handler.
- **Meta Pixel:** the optional `meta-pixel.html` file is a reference snippet, not loaded by the page. Get the numeric pixel ID from Meta Events Manager, replace both `PIXEL_ID_HERE` values, then put its script block in the `<head>` and its `noscript` block directly after `<body>` in `index.html`. Do not publish the placeholder unchanged.
- **Hosting:** upload `index.html`, `style.css`, and any local assets to any static web host. There is no build command or production settings file.

## Project files

- `index.html` — page content and small form behavior script
- `style.css` — responsive styling
- `meta-pixel.html` — optional Meta Pixel setup snippet
