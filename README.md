# Hanlore × AI Connect

A zero-backend interactive demo integrating TensorPass's open-source [`@tensorpass/aiconnect-elements`](https://github.com/tensorpass/aiconnect) SDK into a Chinese character-origin and idiom learning studio inspired by [Hanlore](https://hanlore.quantumstudiohk.com/).

**Live Demo:** https://xuyingthu.github.io/hanlore-aiconnect-demo/

## What This Demonstrates

- **Zero API cost for the site:** Visitors connect their own ChatGPT, Claude, Gemini, Grok, or OpenRouter account via AI Wallet or OpenRouter sign-in. The site holds no LLM API key and runs no backend server.
- **Client-side catalog tools:** The `<aiconnect-chat variant="inline">` element registers in-page `tools` (`listTools` and `callTool`) backed by a curated sample catalog of 8 Chinese character origins (`明`, `休`, `好`, `家`, `信`, `安`, `森`, `武`) and 5 classic idioms (`画龙点睛`, `塞翁失马`, `守株待兔`, `破釜沉舟`, `井底之蛙`).
- **Custom inline result cards:** Implements `renderToolResults` to render Hanlore-styled etymology and idiom cards directly inside the chat thread.
- **Optional site key support:** Runs out of the box without a hardcoded key; pass `?siteKey=tpk_...` in the URL to test with a TensorPass site key.

## Local Preview

Serve the directory with any static HTTP server:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000`.
