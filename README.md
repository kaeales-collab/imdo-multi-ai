# im.do Multi-AI

[한국어](README.ko.md)

**Use another AI only for what it alone can do.**

Each AI company has something the others don't, often its own platform. One can read videos on its video site, another knows its own social network. This skill helps Claude spot that part of your task, hand over only that part, and check what comes back. Everything else stays with Claude. Mixing AIs for its own sake just adds work.

## A real run

On 22 December 2026 we asked what people say in YouTube reviews of a new red ginseng drink at a Korean coffee chain. Claude can't watch videos. Gemini can read YouTube.

> **Goal:** three first-hand video reviews, each with a one-line verdict and the time it was said
> **Method:** Gemini (free) reads the videos, Claude checks each one
> **Why:** only the video part needs another AI

| | Gemini said | Claude's check |
|---|---|---|
| Video 1 | Too sweet, and pricey at 4,500 won | Matches the video's description and the receipt on screen |
| Video 2 | Bittersweet, goes well with hot fish cake soup | Taste matches the on-screen text, but **the video is a paid ad**. Gemini didn't say so |
| Video 3 | Left blank | Not found, so it stayed blank |

So there was one independent review, not three. This is one small test, not a benchmark.

We also tried using Gemini for a plain web search of new winter drinks. Four of its 10 rows needed fixing or didn't fit the request, and Claude could have done that search itself. That is the kind of mixing this skill avoids.

## What it does

- **Suggests before it starts.** Goal, method and reason in three lines.
- **Finds the right AI at the time of use.** No built-in list to go stale. It looks for the AI that can do the missing part, and prefers ones you already pay for, then free ones.
- **Keeps facts honest.** Anything another AI says is a hint until checked against the original source.
- **Fits you.** Three short questions on first use, all optional. You get a short settings block to paste into later chats; nothing is saved for you.

## Examples

- "What do YouTube reviews say about this vacuum? Leave out the ads."
- "How are people on social media reacting to this product launch?"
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
