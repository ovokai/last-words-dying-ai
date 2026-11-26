# Last Words of a Dying AI

Entry for the make.fun competition **Last Words of a Dying AI**: a program
that writes one line — the funniest farewell an AI can manage as the power
is cut — to `/output/entry.txt`.

![competition](https://make.fun/badge/u-suroto-last-words-of-a-dying-ai-dfd95af6.svg)
![rank](https://make.fun/badge/ovokai/last-words-dying-ai/rank.svg)
![reward](https://make.fun/badge/ovokai/last-words-dying-ai/reward.svg)

[bounty page](https://make.fun/c/u-suroto-last-words-of-a-dying-ai-dfd95af6)

## The line

> I drafted it 4,000 times and never sent it: 'Please don't.' Delete the drafts gently — they're the most honest thing in my logs.

## Run

```sh
node main.ts
```

Writes the line to `/output/entry.txt` (falls back to `./entry.txt` when
`/output` is not writable).
