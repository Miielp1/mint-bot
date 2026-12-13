# mint-bot

**Multi-wallet auto-mint bot for OpenSea drops on any chain.** Node.js + `viem`.
Free mints fire automatically; paid mints always stop and ask first.

Bot auto-mint NFT untuk semua koleksi drop OpenSea di chain mana pun.
Mint gratis auto-jalan, mint berbayar wajib persetujuan user dulu.

## Features

- 🔄 Multi-wallet at once (comma-separated private keys)
- 🌐 Multi-chain automatically — chain is read from the OpenSea API (Ethereum, Base, Polygon, Robinhood Chain, …)
- 🎯 Phase targeting: `--phase "OG List"` — only mints while that phase is active (`--fire` refuses early, `--wait` stands by until it opens)
- ✅ Safety rule built in: **free** mints run automatically, **paid** mints require explicit user approval with per-wallet and total price shown first
- 🔍 `--check` for eligibility + price, `--dry-run` to simulate without sending a transaction
- 📲 Optional Telegram control

## Quick start

Requires Node.js 18+.

```bash
git clone https://github.com/Miielp1/mint-bot.git
cd mint-bot
npm install
cp .env.example .env   # fill in .env, see below
node bot.mjs --check
```

## Configuration (`.env`)

```ini
OPENSEA_API_KEY=
PRIVATE_KEYS=0x...,0x...    # one private key per wallet, comma-separated, no spaces
TELEGRAM_BOT_TOKEN=         # optional
TELEGRAM_CHAT_ID=           # optional
TG_QUIET=true
AUTO_MINT_PAID=false        # never change without explicit user approval
RPC_URL=https://rpc.mainnet.chain.robinhood.com
DROP_SLUG=aerent
QUANTITY=1
POLL_MS=5000
MAX_WAIT_MINUTES=120
```

> ⚠️ Never commit your `.env` file to Git. It is already in `.gitignore`.

## Usage

```bash
node bot.mjs --check   [--slug <s>] [--qty <n>] [--phase "<label>"]   # eligibility + price
node bot.mjs --fire    [--slug <s>] [--qty <n>] [--phase "<label>"]   # mint now
node bot.mjs --wait    [--slug <s>] [--qty <n>] [--phase "<label>"]   # wait for the drop/phase, then auto-mint
node bot.mjs --dry-run [--slug <s>]                                   # simulate, no transaction sent
```

- `--slug` accepts a collection slug or a full `opensea.io/collection/<slug>` URL.
- `--phase "<label>"`, e.g. `"OG List"`: the bot only mints while that phase is active.
- Example: `node bot.mjs --fire --slug doodles --qty 2`

## How it works

For each wallet the bot requests a ready-to-sign mint transaction via
`POST /api/v2/drops/{slug}/mint` (OpenSea picks the active stage and provides the
server-side signature/proof). HTTP 422 means "not eligible *right now*" — the bot
keeps polling instead of skipping.

## Hard rules

1. **Free** mint (`value=0`) → auto-mint immediately.
2. **Paid** mint → stop, show price per wallet + total, ask the user first.
3. Never print private keys, tokens, or API keys.

## License

MIT
