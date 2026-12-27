# Plainspoken

A web page that rewrites stiff, AI-sounding text in a natural voice. You can paste text or drop in a PDF or Word file, save samples of your own writing for it to imitate, and download the result as .txt, Word or PDF.

- `index.html`, `config.js`: the page, served by GitHub Pages at `https://david6070.github.io/plainspoken/`.
- `worker/`: the rewrite server, a Cloudflare Worker. It holds the Anthropic API key, writes the prompts itself, limits use, and streams Claude's reply back to the page.

The page works without the server (file reading, style checks, downloads), but the Humanize button stays off until `config.js` points at a deployed Worker.

## One-time setup (about 15 minutes)

You need an Anthropic API key (console.anthropic.com), a free Cloudflare account, and Node.js on your computer.

1. **Set a spend limit first.** In the Anthropic Console, set a monthly spend limit on the workspace the key belongs to. This is your real protection against surprise bills.
2. **Deploy the Worker.** From this `worker` folder:
   ```
   npx wrangler login
   npx wrangler secret put ANTHROPIC_API_KEY     # paste the key when asked
   npx wrangler deploy
   ```
   Wrangler prints an address like `https://plainspoken.<your-subdomain>.workers.dev`.
3. **Optional daily cap.** Run `npx wrangler kv namespace create USAGE`, paste the id it prints into the commented `[[kv_namespaces]]` block in `wrangler.toml`, uncomment that block, and run `npx wrangler deploy` again. `DAILY_LIMIT` sets the number of requests allowed per day.
4. **Point the page at it.** In `config.js`, set
   ```
   window.PLAINSPOKEN_API = 'https://plainspoken.<your-subdomain>.workers.dev/rewrite';
   ```
   then commit. GitHub Pages updates in a minute or two.
5. Check it: `https://plainspoken.<your-subdomain>.workers.dev/health` should say `ok`, and the Humanize button on the page should turn on.

## Settings (`worker/wrangler.toml`)

| Setting | Default | What it does |
|---|---|---|
| `ALLOWED_ORIGINS` | `https://david6070.github.io` | Sites allowed to call the server |
| `MODEL_BEST` | `claude-sonnet-5-5` | Model for the "Best" setting. `claude-opus-5-5` writes better and costs more |
| `MODEL_FAST` | `claude-haiku-5-5` | Model for the "Faster" setting |
| `[[ratelimits]]` | 20 a minute | Requests allowed per visitor IP |
| `DAILY_LIMIT` | 400 | Site-wide requests a day (needs the USAGE binding) |

Each section of a rewrite uses one request, or two with "Audit and revise" on. A section holds about 3,500 characters.

## What it protects against, and what it doesn't

- The API key never reaches the browser.
- The server only accepts rewrite requests. It builds the prompt itself, caps every field's size, and rejects other kinds of request, so it can't be used as a general chat proxy.
- The origin check stops other websites from using your server. It does not stop scripts, which can fake the origin header. The per-IP limit, the daily cap and the Console spend limit cover that.
- Nothing is stored on the server. Text goes to Anthropic's API for the rewrite, and style samples stay in each visitor's browser.
