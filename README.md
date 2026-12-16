# BotPhone for AI agents

Give your AI agent a real business phone number. [BotPhone](https://www.botphone.tel) (botphone.tel) answers your line and places calls for you with its own voice agent, then your agent reads who called, what they said and what happened. It can also warm transfer a live call to you or your team, which doubles as a call screener, remember repeat callers, block numbers, text a caller a link you saved, like your booking page, and record calls if you turn that on. Texts people send to your BotPhone number are saved for your agent to read, and finished calls can go to your own webhook.

This package connects your agent to BotPhone's remote MCP server and adds one skill that teaches it how to use it. It works with Hermes Agent, OpenClaw, Claude, Codex and any client that supports remote MCP servers with OAuth.

Not to be confused with other products named "Bot Phone". This one lives at botphone.tel.

## What you need

- A BotPhone account. You can make one during the first sign-in.
- A BotPhone number, picked right after sign-up in the [dashboard](https://auth.botphone.tel/app/setup).

The first time your agent uses BotPhone, a BotPhone sign-in opens (OAuth 2.0 with PKCE). Sign in, review the permissions and tap **Allow**. There is no key to paste. You can disconnect any time from the BotPhone dashboard.

## What is inside

| Part | What it does |
| --- | --- |
| MCP server `botphone` | Remote server at `https://auth.botphone.tel/mcp` (streamable HTTP). Tools to list calls and read transcripts, place calls, change what the phone agent says, teach it about your business, set up warm transfers and call screening, block numbers, read texts sent to your number, save links the phone agent can text callers, turn call recording on or off, send finished calls to a webhook, connect your own APIs, and get a top-up link. Full list: [auth.botphone.tel/docs](https://auth.botphone.tel/docs). |
| Skill `botphone` | How to connect, which tools to start with, and when to ask you before acting. |

## Connect

| Agent | How |
| --- | --- |
| Hermes Agent | Under `mcp_servers` in `~/.hermes/config.yaml`: `botphone: {url: "https://auth.botphone.tel/mcp", auth: oauth, trust: untrusted}`, then `hermes mcp login botphone` |
| OpenClaw | Under `mcp.servers` in `~/.openclaw/openclaw.json`: `"botphone": {"url": "https://auth.botphone.tel/mcp", "transport": "streamable-http", "auth": "oauth"}`, then `openclaw mcp login botphone` |
| Claude Code | `claude mcp add --transport http botphone https://auth.botphone.tel/mcp`, then `/mcp` to sign in |
| Codex | `codex mcp add botphone --url https://auth.botphone.tel/mcp`, then `codex mcp login botphone` |

More agents: [botphone.tel/mcp](https://www.botphone.tel/mcp).

## Examples

- "Who called the business today, and did anyone need a call back?"
- "Call 555-0142 and ask if they have a table for four at 7 tonight."
- "Tell the phone agent we're closed Monday for the holiday."
- "Add our FAQ page so the phone agent can answer pricing questions."
- "Transfer urgent calls from existing clients to my cell."
- "Save our booking page so the phone agent can text it to callers who want to book."
- "Screen my calls: put my business partner straight through and never transfer the car warranty people."
- "Any new texts to the business line?"
- "Block the number that called three times this morning."
- "Call the venue and ask if they have parking, Wi-Fi and a projector."
- "Send every finished call to my webhook."

## What this package sends and stores

This package has no code that runs on your machine. It only points your agent at BotPhone's MCP server and adds instructions (a skill).

- **Where data goes:** only to `https://auth.botphone.tel/mcp`, run by BotPhone. BotPhone's voice agent handles the live phone calls.
- **What is sent:** the phone numbers and call goals you give your agent, changes to the phone agent's instructions, and business info you ask it to add.
- **What BotPhone stores:** your phone number, call records, transcripts and summaries, texts sent to your number, your phone agent's setup and the business info you add, under your BotPhone account. Call audio is recorded only if you turn on call recording, and recordings are deleted after 30 days. See the [privacy policy](https://www.botphone.tel/privacy-policy).
- **Calls cost money and reach real people.** Placing a call uses your prepaid BotPhone minutes and rings the number you give. A warm transfer rings the people you add, and each new transfer number gets a short free test call. Transferred time counts as call time on the same call. A link text goes only to a caller who asked for it and costs 5 cents from your balance. In Hermes the server is marked untrusted, so Hermes asks before any tool that isn't read-only (placing calls, changing the phone agent, its transfer list or its text links, test calls, adding or removing business info) and won't run them when nobody is there to answer.
- **Pricing:** $9/month includes a number and 60 minutes a month (extra minutes $0.20), or pay as you go at $0.20/minute plus $2/month for the number. Link texts are 5 cents each. Call recording is optional, $0.02 a minute extra. Receiving texts and blocking numbers are free. No setup fee. Details: [botphone.tel/mcp](https://www.botphone.tel/mcp).

The tool list is served by the remote server, so it can change without a new version of this package.

## Privacy policy

https://www.botphone.tel/privacy-policy

## Terms

https://www.botphone.tel/terms-of-use

## Support

Email [info@botphone.tel](mailto:info@botphone.tel).

## License

MIT, see [LICENSE](LICENSE).
