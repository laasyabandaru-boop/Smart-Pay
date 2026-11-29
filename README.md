```markdown
# Smart-Pay

SmartPay is an AI-powered fintech dashboard designed to simplify payment management with voice assistance, an intuitive interface, and easy navigation.

## SMARTPAY (Demo)

A static fintech demo with a Web Speech API voice assistant. All data is simulated; no real payments are made.

## Run locally

Open `index.html` in Chrome, Edge, or Safari. For microphone access, use a local server (microphone access requires HTTPS or localhost):

```sh
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

Voice commands: **Open Dashboard**, **Payments**, **Transactions**, **Bill Payments**, **Go to Profile**, and **Settings**. Routes use URL hashes (for example, `#payments` and `#preferences` for Settings).

## Microphone notes

Speech recognition requires Chrome, Edge, or Safari and a secure page (HTTPS or localhost). Inside an embedded frame, the browser may block microphone access; open the page on its own instead. The voice panel can switch the language to Hindi.

### Making the microphone work

The microphone is blocked inside the Claude preview. Choose one of these options:

1. **On your computer:** Unzip the project, open a terminal in its folder, and run `python3 -m http.server 8000`. Open `http://localhost:8000` in Chrome or Edge and allow microphone access.
2. **Online (including on a phone):** Visit [Netlify Drop](https://app.netlify.com/drop), drag in the `smartpay` folder, and open the HTTPS link in Chrome on Android or Safari on iPhone.

## Voice engines

The page tries Claude's built-in dictation first (when hosted on claude.ai in a Chromium browser or desktop app), then the browser Web Speech API (on your own HTTPS site or localhost), and finally typed commands.

## Run with Docker

Requires Docker.

```sh
docker build -t smartpay .
docker run -d --name smartpay -p 8080:80 smartpay
```

Open `http://localhost:8080` in Chrome or Edge. Microphone access works on localhost. Stop the container with:

```sh
docker rm -f smartpay
```

To use the microphone from another device (for example, your phone), serve the site over HTTPS. Put the container behind an HTTPS reverse proxy or host it on a service such as Netlify.

## Files

- `index.html` — the complete SMARTPAY website
- `Dockerfile`, `nginx.conf`, `.dockerignore` — Docker setup
- `README.md` — this file

## Publish on GitHub Pages

GitHub Pages provides free HTTPS, so microphone access works:

1. Create a GitHub repository and upload all project files.
2. Go to **Repository Settings > Pages**. Set the source to **Deploy from a branch**, select branch `main` and folder `/ (root)`, then save.
3. After publishing, visit `https://<your-username>.github.io/<repo-name>/`.
```
