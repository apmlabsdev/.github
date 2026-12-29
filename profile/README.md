# APM Labs

Independent software studio building fast, local-first developer utilities and browser extensions. Zero telemetry, zero accounts, verifiable builds.

Website: [apmlabs.dev](https://apmlabs.dev/) · Changelog: [apmlabs.dev/changelog](https://apmlabs.dev/changelog/)

## Products

| Product | What it does | Links |
| :--- | :--- | :--- |
| **[GhostKey](https://ghostkey.apmlabs.dev/)** | 100% offline native Rust app & IDE companions (VS Code, Cursor, Windsurf, JetBrains, Visual Studio, Neovim) that hide common API keys during screen shares and mask secrets pasted into AI chats or Slack. | [Website](https://ghostkey.apmlabs.dev/) · [Releases & SHA-256](https://github.com/apmlabsdev/GhostKey-app/releases) · [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=apmlabs.ghostkey) |
| **[Usual](https://apmlabs.dev/usual/)** | Free, MIT open-source desktop and CLI monitor (Windows, macOS, Linux) that learns what each app normally uses and highlights what is different today. Zero network code. | [Website](https://apmlabs.dev/usual/) · [Source](https://github.com/apmlabsdev/usual) |
| **[UmbraMail](https://apmlabs.dev/umbramail/)** | Free Chrome extension that previews how dark mode inboxes (Gmail, Outlook, Apple Mail) render your emails and repairs dark logos that disappear. | [Website](https://apmlabs.dev/umbramail/) · [Chrome Web Store](https://chromewebstore.google.com/detail/fapmnkjinngamaaomeiofcflbmjmjkhc) |

## Free Browser Tools (100% Client-Side, No Uploads)

- **[.env to .env.example Generator](https://apmlabs.dev/tools/env-example/)** — Strip API keys, PEM private keys, and database credentials while preserving comments and safe defaults.
- **[Mask API Keys Before You Paste](https://ghostkey.apmlabs.dev/mask)** — Replace secrets in logs, configs, or code with readable placeholders locally, then restore real values from replies.
- **[HAR File Cleaner](https://ghostkey.apmlabs.dev/har-cleaner)** — Remove cookies, authorization headers, tokens, and passwords from `.har` captures before sending them to support.
- **[API Key Format Checker](https://ghostkey.apmlabs.dev/api-key-formats)** — Identify key prefixes (`sk-`, `AKIA`, `ghp_`, etc.) and see which ones are secret.
- **[Email Dark Mode CSS Matrix & Generator](https://apmlabs.dev/tools/email-dark-mode-css/)** — Support matrix for 9 email clients plus a WCAG-checked dark mode CSS snippet generator.
- **[Dark Mode Logo Fixer](https://apmlabs.dev/tools/dark-mode-logo/)** — Add a crisp white outline to dark PNG logos so they stay readable in dark mode inboxes.
- **[Email Size Checker (102 KB Gmail Clip)](https://apmlabs.dev/tools/email-check/)** — Check if Gmail will clip your HTML email and spot broken links or heavy blocks.
- **[Spot the Leak](https://play.apmlabs.dev/play)** — Free daily browser game: find the leaked secret on a shared screen before the call sees it.

## Guides

- [Leaked an API Key? What to Do in the First 10 Minutes](https://ghostkey.apmlabs.dev/leaked-api-key)
- [How to Hide .env From Claude Code and Cursor](https://ghostkey.apmlabs.dev/hide-env-from-claude-code)
- [How to Hide .env and API Keys While Screen Sharing in VS Code](https://ghostkey.apmlabs.dev/hide-env-while-screen-sharing)
- [Why Is My Email Logo Invisible in Gmail Dark Mode?](https://apmlabs.dev/guides/logo-invisible-gmail-dark-mode/)
- [Outlook Dark Mode: Email Background Still White, or the Wrong Color](https://apmlabs.dev/guides/outlook-dark-mode-email-background/)
