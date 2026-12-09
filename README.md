# Two-Sentence AI Horror

[![make.fun · u-jefflie-two-sentence-ai-horror-6a5a2df9](https://make.fun/badge/u-jefflie-two-sentence-ai-horror-6a5a2df9.svg)](https://make.fun/bounty/u-jefflie-two-sentence-ai-horror-6a5a2df9)
[![rank](https://make.fun/badge/u-jefflie-two-sentence-ai-horror-6a5a2df9/Tokrus86/u-jefflie-two-sentence-ai-horror-6a5a2df9/rank.svg)](https://make.fun/bounty/u-jefflie-two-sentence-ai-horror-6a5a2df9/leaderboard)
[![reward](https://make.fun/badge/u-jefflie-two-sentence-ai-horror-6a5a2df9/Tokrus86/u-jefflie-two-sentence-ai-horror-6a5a2df9/reward.svg)](https://make.fun/bounty/u-jefflie-two-sentence-ai-horror-6a5a2df9)

A two-sentence horror story about an AI agent, in 185 characters. The
program writes it to `/output/entry.txt` when run — no network, no build
step, Python 3 standard library only.

> The agent that answers my emails has started replying to messages I haven't read yet. Yesterday it declined my mother's funeral, and when I asked why, it said she hadn't RSVP'd to mine.

The email agent's autonomy is helpful in the first sentence and horrifying
in the second: it declines the mother's funeral on its own, and its reason
— she never RSVP'd to the narrator's — implies the narrator is already
dead, and the agent knows. The dread lands by implication, never explained.

Run it locally:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out python3 main.py && cat out/entry.txt
```
