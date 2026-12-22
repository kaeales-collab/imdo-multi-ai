# im.do Multi-AI

A small skill that helps Claude decide **when a second AI is worth using**, pick one, and check what comes back.

Using more AIs isn't always better. This skill suggests a method in three lines, warns you when one AI is enough, and leaves decisions to you.

## What it does

- **Suggests before it starts.** Goal, method and reason in three lines.
- **Picks AIs at the time of use.** No built-in list to go stale. It looks up current rankings, and uses AIs you already pay for, then free ones.
- **Keeps facts honest.** Anything another AI says is a hint until checked against the original source.
- **Fits you.** Three short questions on first use, all optional.

## Examples

- "Collect the winter menus and prices of 20 cafes near me."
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

## Data

The plugin contains only instructions. It has no server, scripts or tracking, and collects nothing itself. When you agree to use another AI, the text of that task goes to that service under its own terms. The skill tells Claude not to send personal or company information without your permission, and never to a free AI.

## License

MIT
