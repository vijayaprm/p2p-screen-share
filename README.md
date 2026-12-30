# InfinityCast

Share your screen from one browser to another, with no account, no install and no application server.

**[Try the live demo](https://vijayaprm.github.io/p2p-screen-share/)**

![InfinityCast streaming an editor window, with chat and the viewer list open](screenshot.png)

## Why

Most screen sharing tools need a signaling server to introduce the two browsers to each other. InfinityCast replaces that server with copy and paste. The host sends a key over any channel they already use, the viewer sends one back, and WebRTC connects the browsers directly. The whole app is static files, so it runs on GitHub Pages.

## Features

- Direct peer-to-peer video over WebRTC, with optional shared audio
- Several viewers at once, each on their own connection
- Invite links that fill in the host key for the viewer
- Two-way chat between the host and each viewer over data channels
- Drawing tools on the host's own view
- A built-in diagnostics console that shows connection events

## How it works

```mermaid
sequenceDiagram
    participant H as Host browser
    participant V as Viewer browser
    H->>H: Capture screen, create offer, gather ICE candidates
    H-->>V: Host key (sent by chat, email or invite link)
    V->>V: Apply offer, create answer
    V-->>H: Response key (sent back the same way)
    H->>V: Direct WebRTC stream and chat channel
```

A key is the WebRTC session description plus a peer ID, compressed with the browser's `CompressionStream` and encoded as URL-safe Base64. The app waits for ICE candidates before it creates the key, so one exchange in each direction is enough.

| Path | What it holds |
| --- | --- |
| `src/lib/signaling.js` | Encoding and decoding session keys |
| `src/lib/rtc.js` | Peer connections, data channels, ICE gathering |
| `src/features/` | Host, viewer, invites, chat, stream controls, annotations |

It is plain JavaScript modules and CSS built with Vite, with no runtime dependencies.

## Run it locally

```bash
npm install
npm run dev
```

`npm run build` creates the production build in `dist/`. Pushes to `main` run the GitHub Pages workflow in `.github/workflows/deploy-pages.yml`.

## Limitations

- There is no TURN relay, so a connection can fail when both people are behind strict firewalls or NATs. Public Google STUN servers are used to find a route.
- The host uploads one stream per viewer, so it suits small groups.
- Annotations are only visible to the host and are not sent to viewers yet.

## License

[MIT](LICENSE)
