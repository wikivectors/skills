# WikiVectors agent skills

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
