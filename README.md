# im.do Multi-AI

[한국어](README.ko.md)

**Use another AI only when something clearly gets better.**

- **Only it can do it.** For example, reading what is on its own platform.
- **It does it better.** Shown by a small test, not by its own claims.
- **You need a different option.** A new angle for ideas and reviews.

If none of these fits, Claude does the work. Mixing AIs for its own sake just adds checking.

## Each AI reaches different sources

| AI | What it draws on |
|---|---|
| Gemini | [Google Search, Google Maps, YouTube](https://support.google.com/gemini/answer/17094507) |
| Meta AI | [Public posts on Instagram, Facebook and Threads](https://about.fb.com/news/2026/04/introducing-muse-spark-meta-superintelligence-labs/), a feature Meta is still rolling out, starting in the US |
| Grok | [Public posts on X, and web search](https://help.x.com/en/using-x/about-grok) |
| ChatGPT | [Outside search providers and content from partners](https://openai.com/index/introducing-chatgpt-search/) |
| Claude | No platform of its own. It picks who gets the job and checks the answer |

Taken from each company's own pages, December 2026. This is not a ranking.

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
- **Lets results decide.** The skill lists sources, not who is best. When it isn't clear who is best, two or three AIs or agents get the same small item, and the winner gets the job.
- **Ready for change.** AIs and agents are treated the same way. They get a goal and limits, not step-by-step instructions, and are tested again when their abilities change.
- **Keeps facts honest.** Anything another AI says is a hint until checked against the original source, and saved results are opened again to make sure they are really there. Reviews are checked for ads, and social posts count as opinions, not facts.
- **Fits you.** Three short questions on first use, all optional. You get a short settings block to paste into later chats; nothing is saved for you.

## Examples

- "What do YouTube reviews say about this vacuum? Leave out the ads."
- "How are people on social media reacting to this product launch?"
- "Which agent should I use to track these prices every week?"
- "Have two AIs review this plan without seeing each other's answers."

## Install

In Claude: open **Plugins > Add > Add marketplace** and enter `kaeales-collab/imdo-multi-ai`. Use the Add button, not the search box.

In Claude Code:

```
claude plugin marketplace add kaeales-collab/imdo-multi-ai
claude plugin install imdo-multi-ai@imdo
```

Designed for Claude Pro and above. Browser use and scheduled tasks depend on your plan.

## First use

1. After installing, open a new chat.
2. Ask for what you want in plain words, such as "What do YouTube reviews say about this vacuum? Leave out the ads."
3. Claude shows the goal, method and reason in three lines. If anything would go to another AI, it asks first.
4. You get the result. Anything that couldn't be checked is listed separately.

## Troubleshooting

- **The skill doesn't start.** Name it: "Use im.do Multi-AI for this."
- **Claude can't open the other AI.** Ask for the prompt and paste it there yourself, then paste the answer back.
- **It picked an AI you don't want.** Say which ones to use or avoid.

## Limits

It uses more tokens. Trying several AIs and checking their answers adds to your Claude usage. We haven't measured how much. That is why small jobs stay with Claude alone, and Claude tells you before a job that will use a lot.

## Data

The plugin contains only instructions. It has no server, scripts or tracking, and collects nothing itself. When you agree to use another AI, the text of that task goes to that service under its own terms. The skill tells Claude not to send personal or company information without your permission, and never to a free AI. See [PRIVACY.md](PRIVACY.md).

## Support and security reports

Open an issue at https://github.com/kaeales-collab/imdo-multi-ai/issues. For a security problem, leave out sensitive details and ask for a private channel.

## Disclaimer

AI can make mistakes. Check the results before you use them; you are responsible for how you use them. This is an independent plugin made by im.do. It is not endorsed by or affiliated with Anthropic.

## License

MIT
