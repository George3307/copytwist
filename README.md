# ✨ CopyTwist — AI Copy Style Rewriter

> Paste your text. Pick a style. Get it rewritten.

**[Try it live →](https://george3307.github.io/copytwist/)**

## What is this?

CopyTwist rewrites any text into different styles with one click. Stop manually adapting the same message for different platforms.

## Styles

| Style | Description |
|-------|-------------|
| 📕 小红书 (Xiaohongshu) | Chinese Instagram — bubbly, emoji-rich, like sharing with besties |
| 💬 朋友圈 (Moments) | WeChat Moments — short, artistic, made for photo captions |
| 💼 Formal | Professional business tone — emails, reports, presentations |
| 🐦 Twitter/X | Punchy, opinionated, under 280 chars |
| 😂 Funny | Humor, exaggeration, internet slang |
| 🌸 Literary | Poetic, atmospheric, like prose poetry |

## Privacy & Security

- **Your API key never leaves your browser** — stored in localStorage, calls go directly to OpenAI
- **No backend, no server, no tracking** — pure static site
- **No sign-up required**

## How it works

1. Enter your OpenAI API key (stored locally)
2. Paste your text
3. Pick one or more target styles
4. Click generate
5. Copy the results

## Tech

- Single HTML file, zero dependencies
- Calls OpenAI GPT-4o-mini directly from browser
- Hosted on GitHub Pages (free)

## Self-host

Just serve `index.html`. That's it. Any static hosting works.

```bash
# Clone and open
git clone https://github.com/George3307/copytwist.git
open copytwist/index.html
```

## Contributing

PRs welcome! Ideas for new styles, UI improvements, or bug fixes — all appreciated.

## License

MIT

---

Built by [George3307](https://github.com/George3307) ✳️
