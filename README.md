# LangDict MCP server

Save the words and phrases from your AI chats as flashcards in [LangDict](https://mibuki.dev/langdict).

[日本語](README.ja.md)

LangDict is a flashcard app for learning languages on iPhone and Android.
It supports 17 languages, and you can study any pair of them. LangDict AI decides when each card comes back for review.

This remote MCP server lets AI assistants such as Claude, ChatGPT, Grok and Muse create LangDict decks and add cards to them.
Send "Save the words from this chat to LangDict", and the words become flashcards you can review in the app.

This repository holds documentation only. mibuki hosts the server, so there is nothing to install.

## Server

| | |
| --- | --- |
| URL | `https://langdict.api.mibuki.dev/mcp` |
| Transport | Streamable HTTP |
| Authentication | OAuth. You sign in with the Google or Apple account you use in the LangDict app. |
| Official MCP Registry | [`dev.mibuki/langdict`](https://registry.modelcontextprotocol.io/v0.1/servers?search=dev.mibuki/langdict) |
| Glama | [glama.ai/mcp/connectors/dev.mibuki/langdict](https://glama.ai/mcp/connectors/dev.mibuki/langdict) |

## Tools

| Tool | What it does |
| --- | --- |
| `list_decks` | Lists your decks and their language pairs. |
| `get_quota` | Shows how many more cards AI connections can create. |
| `create_deck` | Creates a new deck for one language pair (source language to target language) and adds cards to it. |
| `add_items` | Adds cards to an existing deck. |

Each card has front text in the source language, back text in the target language, and a pronunciation for each side.
For each tool's inputs, outputs, side effects, errors and limits, see [Tool reference](#tool-reference).

The server also has two prompts: `create_deck_from_words` creates a deck from a list of words or phrases, and `add_words_to_deck` adds them to an existing deck.

## Tool reference

Endpoint: `https://langdict.api.mibuki.dev/mcp` (production, Streamable HTTP, JSON-RPC over POST).
Authentication: OAuth 2.1 authorization code with PKCE (S256), public client, scope `decks`. Clients register with Dynamic Client Registration (`/oauth/register`). One scope covers all four tools; there is no read-only scope yet.

| Tool | Classification | Input | Output | Side effects |
| --- | --- | --- | --- | --- |
| `list_decks` | Read | none | `{decks: [{deck_id, name, source_language, target_language}]}`. No card text or counts. On LangDict Free, only decks created through AI connections. | Does not change decks or cards. Updates internal records (the connection's last-used time and cached Premium status, and on Premium a cached deck index). When no active Premium status is cached, checks it with RevenueCat, which creates a customer record there if none exists. |
| `get_quota` | Read | none | Free: `{plan: "free", unlimited: false, card_limit, used_cards, remaining_cards, max_cards_per_request: 40}`. Premium: `{plan: "premium", unlimited: true, max_cards_per_request: 200}`. | Does not change decks or cards. Updates internal records (the connection's last-used time and cached Premium status). When no active Premium status is cached, checks it with RevenueCat, which creates a customer record there if none exists. |
| `create_deck` | Write (not sensitive) | `name` (1–100 chars), `source_language`, `target_language`, `cards` (1–200; 40 on Free), optional `request_id` | `{deck_id, name, cards_added}`, plus `remaining_cards` on Free and `cards_without_pronunciation` when some pronunciations could not be generated | Creates a deck with the cards in the user's account. On Free, uses the card allowance. Card text may be sent to Google's Gemini API to fill in missing pronunciations. |
| `add_items` | Write (not sensitive) | `deck_id` (from `list_decks`), `cards` (1–200; 40 on Free), optional `request_id` | `{deck_id, cards_added}`, plus `remaining_cards` and `cards_without_pronunciation` as above | Adds the cards to the deck. Same as above. |

Each card is `{front, back, front_pronunciation, back_pronunciation}`. Front and back are 1–500 characters; pronunciations are up to 500 characters. Languages: en, ja, ko, zh, zh-TW, es, fr, de, it, pt, ru, ar, hi, th, vi, id, sv.

No tool is a sensitive write: none takes payments, sends messages, shares or publishes content, or deletes data. The tools cannot edit or delete decks or cards.

Status handling: a write saves all of its cards or none. The result is the confirmation. Send a unique `request_id` with every write. After a timeout, retry with the same `request_id`; if the first attempt was saved, the server returns its result without saving again. If the first attempt had no `request_id`, do not retry automatically, because a retry can save the cards twice. Use a new `request_id` for each different write, because the server returns the earlier result for a reused ID without comparing the input. New cards appear in the app through cloud sync, or, on Free without cloud sync, the next time the app opens.

Errors: a tool error returns `isError: true` with `{error, message}` in the text content.

| `error` | Meaning | What to do |
| --- | --- | --- |
| `invalid_input` | The input does not match the schema | Fix the input |
| `deck_not_found` | The deck does not exist or is not available on this plan | Call `list_decks` and choose a listed deck |
| `free_card_limit_reached` | The request has more cards than the Free allowance left; nothing was saved (`remaining_cards` included) | Send no more than `remaining_cards`, or upgrade |
| `too_many_cards` | More than 40 cards in one request on Free; nothing was saved | Split into requests of 40 or fewer |
| `sync_not_connected` | Premium user has not turned on cloud sync | Turn on cloud sync in the app, then retry |
| `account_deleted` | The account is being deleted; nothing was saved | None |

A missing, invalid, or expired token returns HTTP 401 with `WWW-Authenticate: Bearer resource_metadata="..."`. Protocol errors use JSON-RPC errors (-32700, -32601, -32602, -32603).

Limits: Free allows up to 40 cards at a time through AI connections (+40 for each referred friend, up to 5, and +40 for the in-app survey) and 40 per request. With cloud sync on, deleting those cards in the app frees up space; without it, every card created counts. Premium has no total limit and allows 200 per request. There is no per-user rate limit or daily limit. Server capacity is limited, so requests can fail with HTTP 429 under heavy load.

## Connect

Before you start:

- Sign in to the LangDict app with Google or Apple. Guest accounts can't connect.
- On Premium, turn on cloud sync in the LangDict app first. Without it, cards can't be created.

When the LangDict sign-in page appears, sign in with the same account (Google or Apple) you use in the LangDict app, then choose "Allow".
If you sign in with a different account, the cards won't show up in your app.

### Claude

Start from Claude's Connectors directory. If LangDict doesn't appear there, [add it by URL](#add-langdict-by-url) instead.

1. Open LangDict's listing page in the directory: [claude.ai/directory/langdict](https://claude.ai/directory/langdict). You can also search for it: open the Connectors directory on claude.ai ([claude.ai/customize/connectors](https://claude.ai/customize/connectors)) or in Claude Desktop, choose "Discover" if you see it, and search for `LangDict`. In Claude Desktop, the directory is under "Customize" → "Connectors" in the sidebar ("Plugins" if the sidebar shows that instead).
2. If the page shows LangDict, choose "Connect to Claude" or "Add", whichever the page shows.
3. When the LangDict sign-in page appears, sign in with the same Google or Apple account you use in the LangDict app, then choose "Allow".
4. In a chat, open "+" in the message box and check that LangDict is turned on under "Connectors" (or "Plugins"). Then send a request such as:

   ```text
   Save "Where is the station?" and "How much is this?" to LangDict as English–Spanish flashcards.
   ```

   If Claude asks before using a LangDict tool, choose "Allow once" or "Always allow".
5. Open the LangDict app and review the new cards. On LangDict Free without cloud sync, they arrive the next time you open the app.

A connector you connect on claude.ai or Claude Desktop is also available in the Claude mobile app.
On Team and Enterprise plans, an organization Owner adds the connector first, and then each member connects their own account.

#### Add LangDict by URL

If LangDict doesn't appear in the Connectors directory, add it as a custom connector with the URL `https://langdict.api.mibuki.dev/mcp`.
Claude's free plan can add one custom connector. On Team and Enterprise plans, an organization Owner adds it.

On claude.ai or Claude Desktop, open the Connectors directory, choose "Add" → "Add custom connector", and enter the URL. For details, see Anthropic's guide [Add a connector that isn't in the directory](https://claude.com/docs/connectors/custom/add-unlisted).

In the Claude mobile app:

1. Open Claude settings and tap "Connectors".
2. Tap "+" at the top right and choose "Add custom connector".
3. Enter `LangDict` as the Name and `https://langdict.api.mibuki.dev/mcp` as the MCP server URL, then tap "Continue".
4. Leave the authentication settings as detected ("Sign in now" and "Register automatically"), scroll down and tap "Add".
5. Sign in to LangDict and tap "Allow".

Then try it with steps 4 and 5 of the directory steps above.

Guide with screenshots: [Connect Claude](https://mibuki.dev/langdict/docs/claude)

#### Claude Code

Sign in to Claude Code with the same Claude subscription account you connected LangDict with. Claude Code then loads that account's connectors.
After connecting LangDict in Claude, run `/mcp` in Claude Code and check that LangDict is listed and connected. If Claude Code was already open, run `/reload-plugins` or start a new session first.

Claude Code doesn't load these connectors when it uses an API key, a cloud provider such as Amazon Bedrock, or a token from `claude setup-token` set in `CLAUDE_CODE_OAUTH_TOKEN`. Run `/status` to see which sign-in is active.
In that case, add the server by URL with this command, then sign in to LangDict from `/mcp`:

```sh
claude mcp add --transport http langdict --scope user https://langdict.api.mibuki.dev/mcp
```

> Tested with Claude Code 2.1.329: after adding LangDict by URL and signing in, reading with `list_decks` and `get_quota` worked. Using LangDict through the Connectors directory, saving cards, and reviewing them in the app haven't been tested in Claude Code.

### ChatGPT

The free plan works too. Use ChatGPT on a computer (the web version or the desktop app). The ChatGPT mobile app can't add it; on a phone, open chatgpt.com in your browser and switch to the desktop site.

1. Open ChatGPT settings and choose "Plugins" on the left.
2. Click "Browse directory", then "Add" at the top right, and choose "Add custom MCP server".
3. Enter `LangDict` as the Name. Under Connection, choose "Server URL" and enter `https://langdict.api.mibuki.dev/mcp`. Choose `OAuth` for Authentication.
4. Tick "I understand and want to continue" and click "Create as a plugin".
5. Sign in to LangDict and click "Allow".

Guide with screenshots: [Connect ChatGPT](https://mibuki.dev/langdict/docs/chatgpt)

### Grok and Muse

You don't need to open any settings. Send this message in a chat, and the assistant walks you through the connection:

```text
Connect to LangDict. URL: https://langdict.api.mibuki.dev/mcp
```

Guides: [Connect Grok](https://mibuki.dev/langdict/docs/grok) · [Connect Muse](https://mibuki.dev/langdict/docs/muse)

## Free plan limits

| | Free | Premium |
| --- | --- | --- |
| Cards created through AI connections | 40 in total | No total limit |
| Cards per request | Up to 40 | Up to 200 |

On the free plan, the AI can list and add cards to only the decks created through AI connections, not the decks you made in the app.

You can raise the free total by 40 cards for each friend you refer (up to 5 friends), and by 40 cards by answering the in-app survey once.
Details: [Get more with referrals and the survey](https://mibuki.dev/langdict/docs/referral-survey) · [Free and Premium](https://mibuki.dev/langdict/docs/plans)

## Data shared with the AI

The AI can read only your deck names and language pairs. Your cards and study history are not shared.

To disconnect, open the LangDict app, go to Settings → Connect to AI, tap the connected row, then tap "Disconnect".

## Links

- Get the app: [App Store](https://apps.apple.com/app/id6744624064) · [Google Play](https://play.google.com/store/apps/details?id=tech.mibuki.langdict)
- Website: [mibuki.dev/langdict](https://mibuki.dev/langdict)
- [Privacy Policy](https://mibuki.dev/langdict/privacy)
- [Support](https://mibuki.dev/support)

## License

The text in this repository is licensed under [CC BY 4.0](LICENSE).
