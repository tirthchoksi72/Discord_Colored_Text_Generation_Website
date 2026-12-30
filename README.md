# 🎨 Discord Colored Text Generator

> 📦 **Migrated from [@Tirthchoksi22](https://github.com/Tirthchoksi22/Discord_Colored_Text_Generation_Website)**: this is my own project, moved here from my original GitHub account. I lost access to that account after losing its security credentials (2FA/recovery), so I've moved all my repositories to this new account, [@tirthchoksi72](https://github.com/tirthchoksi72). The full commit history is preserved, and you can compare it with the original repo.


A web tool for making **coloured text in Discord**. You type a message, highlight part of it, pick a text colour and a background colour, and the tool wraps it in ANSI escape codes inside an `ansi` code block. Discord renders that as coloured text.

**Live demo:** [discord-colored-text-generation-website.vercel.app](http://discord-colored-text-generation-website.vercel.app/)

## Features

- Colour any part of your message by selecting it in the text area.
- **7 text colours:** red, green, yellow, blue, purple, cyan and white.
- **Background colours:** Dark Blue, Orange, Blue, Turquoise, Gray, Indigo, Light Gray, White, or none.
- Output is wrapped in an `` ```ansi `` block, ready to paste into Discord.
- One-click **copy to clipboard**.

## How it works

Discord renders ANSI colour codes inside code blocks marked with the `ansi` language:

````
```ansi
Hello [31mworld[0m!
```
````

The app inserts the chosen text code (for example `\u001b[31m`) and background code before your selected text, then adds a reset code (`\u001b[0m`) after it.

## How to use

1. Type or paste your message.
2. Select the part you want to colour.
3. Choose a **text colour** and, if you want one, a **background colour**.
4. Click **Apply Color**.
5. Click **Copy** and paste the result into Discord.

## Tech stack

- Next.js 15 (pages router)
- React 19
- TypeScript
- Mantine UI 7

## Run locally

```bash
git clone https://github.com/tirthchoksi72/Discord_Colored_Text_Generation_Website.git
cd Discord_Colored_Text_Generation_Website
yarn install    # or: npm install
yarn dev        # or: npm run dev
```

Open http://localhost:3000.

## License

MIT
