# GistMe

Paste the long version. Get the gist.

GistMe is a one-page web app that turns pasted text (an email, an article, meeting notes) into:

- a one-sentence **gist**
- 3 to 5 **key points**
- **next steps**, when the text contains any

It is a small demo of [AI Connect](https://github.com/tensorpass/aiconnect), the open source SDK from TensorPass. The answers run on the visitor's own AI account through the AI Wallet browser extension, so the site pays nothing per answer and holds no API key.

## How it works

The whole app is `index.html`. It loads the AI Connect Web Components script from jsDelivr and adds one element:

```html
<script src="https://cdn.jsdelivr.net/npm/@tensorpass/aiconnect-elements@0.1/dist/aiconnect-elements.js" defer></script>

<aiconnect-chat variant="inline" credit system="You are GistMe. ..."></aiconnect-chat>
```

- `variant="inline"` places the chat in the page.
- `system` holds the instructions that make the chat behave as a summariser.
- `credit` shows the "AI features powered by TensorPass" line.

There is no build step, no backend and no API key.

## Run it locally

1. Install AI Wallet for [Chrome, Edge, Brave or Opera](https://chromewebstore.google.com/detail/ai-wallet/gkmgamdkmlidbjfmheeghkcjdofdafge) or [Firefox](https://addons.mozilla.org/en-US/firefox/addon/ai-wallet/), and connect an AI account in the wallet.
2. Serve the folder:

   ```bash
   python3 -m http.server 4600
   ```

3. Open <http://localhost:4600>, copy the example text and paste it into the chat.

The first time, the wallet asks you to approve the site before it answers.

Live demo: https://femi17.github.io/gistme/

## Deploy

Any static host works. For GitHub Pages: push this folder to a repository, open **Settings → Pages**, and publish the `main` branch from the root.

## Change how it summarises

Edit the `system` attribute on `<aiconnect-chat>` in `index.html`. For example, ask for a shorter gist, a different language, or bullet points only.

## Limits

- GistMe reads pasted text only. It cannot open links, because the app has no server or MCP tools to fetch pages. AI Connect can call tools served by an MCP server, which would be the way to add that.
- Visitors need AI Wallet and an AI account, or a web sign-in offered by AI Connect. Without them, the chat shows the install steps.

## Licence

MIT. See [LICENSE](LICENSE). AI Connect is licensed under Apache 2.0 and is not included in this repository; it is loaded from npm through jsDelivr.
