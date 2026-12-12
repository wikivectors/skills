# WikiVectors agent skills

**Today's Wikipedia for your AI app, in one call.** AI models stop learning the day they're made, and they guess at facts few people know. [WikiVectors](https://wikivectors.com) hands your app the right paragraphs from current English Wikipedia, found by meaning, each with its link, exact revision and license line, so the model answers from sources it can cite.

## What it fixes

We tested each one. Full method and data in the linked guides.

| Problem | Without WikiVectors | With WikiVectors |
|---|---|---|
| **Out-of-date knowledge.** The model doesn't know what happened after its cutoff. | AI alone: **0 of 15** questions about 2026 right | **15 of 15**. Wikipedia edits reach us within the hour. ([test](https://wikivectors.com/guides/llm-knowledge-cutoff)) |
| **Wrong on hard facts.** Little-known facts get made up or missed. | With Wikipedia's own search: **3 to 6 of 15** right | **15 of 15** ([test](https://wikivectors.com/guides/ground-llm-in-wikipedia)) |
| **Web search costs too much.** Most questions don't need the whole web. | Web search (Exa) + model: **$7.18** per 1,000 questions | **$2.09**, 71% less, 43 of 45 right vs 45 ([test](https://wikivectors.com/guides/web-search-vs-wikipedia-for-llms)) |

**Free:** 1,000 searches a month, no card ([get a key](https://wikivectors.com/account)). Then $2 per 1,000, no subscription. [Try it in the browser](https://wikivectors.com/#try) with no key · [Docs](https://wikivectors.com/docs)

## What's in this repo

Skills that teach coding agents (Claude Code, Codex, Cursor and others) to look up
facts in current English Wikipedia with [WikiVectors](https://wikivectors.com) and cite them.

```bash
npx skills add wikivectors/skills
export WIKIVECTORS_KEY=wv_live_...   # free key: https://wikivectors.com/account
```

| Skill | What it does |
| --- | --- |
| [wikivectors](skills/wikivectors/SKILL.md) | Search Wikipedia, get short cited answers, pages, infobox facts, and which page a name means. |

Docs: https://wikivectors.com/docs · Wikipedia text is CC BY-SA 4.0.

Also installable straight from our site: `npx skills add https://wikivectors.com`.
