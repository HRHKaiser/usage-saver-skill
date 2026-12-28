# Usage Saver

A Claude skill that gets the same quality of work for less usage. It sizes each job, keeps context small, swaps long chat history for short project notes, cuts repeat cache writes, keeps scheduled tasks lean, and audits a Claude Code setup for waste. It acts on its own where that is safe, and still asks before anything that spends, sends, publishes, deletes or installs.

## Install

**Claude apps (claude.ai, desktop, mobile):** zip the `SKILL.md` file (or this folder), then go to Settings > Capabilities > Skills and upload it.

**Claude Code:** copy the folder into your skills directory:

```
git clone https://github.com/HRHKaiser/usage-saver-skill
mkdir -p ~/.claude/skills/usage-saver
cp usage-saver-skill/SKILL.md ~/.claude/skills/usage-saver/
```

Then start a new session. Claude loads the skill when you mention saving usage, near a limit, or start a big job. You can also say "use usage saver".

## Real results

These come from one person's Claude Code setup on one Windows PC, measured from its local session logs in late December 2026 by applying this skill's audit section.

| | Before | After |
|---|---|---|
| New cache written per step | about 21,300 tokens | about 8,000 tokens |
| Steps between compressions | 9 | 119 |
| Tools loaded in a new thread | 858 | 471 to 497 |
| Skills loaded in a new thread | 1,318 | 190 |

Before the fixes, reloading context after compression was about 47% of estimated cost, with 624 compressions in three days, while written output was only about 11%. The main causes were too many plugins and connectors loading into every session, several long threads running at once, and the largest model for nearly everything.

Most of the gain came from turning off unused plugins and hiding unused connector tools, which cut the lists loaded into every session from roughly 95K tokens to roughly 67K (estimated). One change made things worse: lowering the compression point to 250K made sessions compress about every 5 steps and raised cache writes per step from about 14,500 to 25,400 tokens. It was undone, and that lesson is now in the skill.

Be honest with yourself about these numbers. The "after" column covers only about two hours of new sessions, and fresh threads always look cheaper at first. They show proportions on one setup, not a promise for yours. Measure your own before and after.

## Version history

The skill grew in stages. See [CHANGELOG.md](CHANGELOG.md).

## Credits

Ideas, not code, were borrowed from these projects. Thank you to their authors.

- [claude-optimize](https://github.com/tomnguyenthebao/claude-optimize) by tomnguyenthebao (MIT): pairing every fix with its likely saving and quality risk, backing up before each change, measuring before changing, fixing the biggest project first, keeping strong models for design and debugging, and preferring supported settings over patches.
- [token-optimizer](https://github.com/alexgreensh/token-optimizer) by alexgreensh (PolyForm Noncommercial): measuring token deltas before and after, keeping state safe across compaction, and changing one feature at a time. No code from it is included here.
- [Claude Code documentation](https://code.claude.com/docs) by Anthropic: the settings for turning plugins off and hiding connector tools, and how compaction and caching behave.

## License

MIT. See [LICENSE](LICENSE).

## AI disclosure

I used Claude as a tool to organize and tighten my own ideas and measurements into this skill.
