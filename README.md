# im.do Multi-AI

[한국어](README.ko.md)

A small skill that helps Claude decide **when a second AI is worth using**, pick one, and check what comes back.

Using more AIs isn't always better. This skill suggests a method in three lines, warns you when one AI is enough, and leaves decisions to you.

## A real run

On 22 December 2026 we asked for two new winter drinks (November to December) from each of five Korean coffee chains.

> **Goal:** a table of 10 new drinks with price and launch date
> **Method:** Gemini (free) searches widely, Claude checks every row
> **Why:** easy to split, and every row can be checked

Gemini returned all 10 rows. Claude then compared them with other published sources:

| Check | Rows | What happened |
|---|---|---|
| Held up | 6 | Kept |
| Date needed fixing | 1 | Dec 10 was the franchise date; company-run stores started Nov 26 |
| Didn't fit the request | 3 | Two were returning drinks, not new. One launched on Oct 31, before the period |

Only two of the remaining prices could be confirmed, one of them from a single store's menu. The rest were left blank instead of guessed.

**Without the check, 4 of 10 rows would have been wrong or off-target.** This is one small test, not a benchmark.

## What it does

- **Suggests before it starts.** Goal, method and reason in three lines.
- **Picks AIs at the time of use.** No built-in list to go stale. It looks up current rankings, and uses AIs you already pay for, then free ones.
- **Keeps facts honest.** Anything another AI says is a hint until checked against the original source.
- **Fits you.** Three short questions on first use, all optional. You get a short settings block to paste into later chats; nothing is saved for you.

## Examples

- "Collect the new winter drinks of five coffee chains, with prices and sources."
- "Which agent should I use to track these prices every week?"
- "Have two AIs review this plan without seeing each other's answers."

## Install

In Claude: open **Plugins > Add > Add marketplace** and enter `kaeales-collab/imdo-multi-ai`.

In Claude Code:

```
claude plugin marketplace add kaeales-collab/imdo-multi-ai
claude plugin install imdo-multi-ai@imdo
```

Designed for Claude Pro and above. Browser use and scheduled tasks depend on your plan.

## Troubleshooting

- **The skill doesn't start.** Name it: "Use im.do Multi-AI for this."
- **Claude can't open the other AI.** Ask for the prompt and paste it there yourself, then paste the answer back.
- **It picked an AI you don't want.** Say which ones to use or avoid.

## Data

The plugin contains only instructions. It has no server, scripts or tracking, and collects nothing itself. When you agree to use another AI, the text of that task goes to that service under its own terms. The skill tells Claude not to send personal or company information without your permission, and never to a free AI. See [PRIVACY.md](PRIVACY.md).

## Support and security reports

Open an issue at https://github.com/kaeales-collab/imdo-multi-ai/issues. For a security problem, leave out sensitive details and ask for a private channel.

## Disclaimer

AI can make mistakes. Check the results before you use them; you are responsible for how you use them. This is an independent plugin made by im.do. It is not endorsed by or affiliated with Anthropic.

## License

MIT
