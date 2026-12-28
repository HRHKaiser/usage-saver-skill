# Changelog

How the skill evolved. Each stage came from using the previous one on a real setup and measuring what happened.

## v4: Acts on its own (December 2026)

- Rewritten about half as long, so it costs less to load.
- Decides instead of asking: picks the approach, makes one sample, checks it and continues. It still asks before spending, sending, publishing, deleting, installing or changing accounts and settings.
- Undoes its own usage changes if measurements show they made things worse.
- Ranks the usual costs in order: reloading big threads, several threads at once, long threads, the largest model for routine work, then images.

## v3: Ideas from public skills and project notes (December 2026)

- Added project notes (for example an Obsidian vault) in place of long chat history: one page per project, a `Start here` index with a status line per project, a `Lessons` file so the same problem isn't solved twice, and a `Jobs` list.
- Folded in practices from claude-optimize and token-optimizer: back up, change one thing at a time, measure before and after, give every fix its saving and its risk.
- Added keeping long results out of the chat and a short findings list on long jobs.
- Added one contact sheet instead of many images, and verdicts on outside token-saving tools so they aren't researched again.

## v2: Lessons from the logs (December 2026)

- Built from an analysis of several days of Claude Code logs.
- One job per thread and one thread at a time.
- Found that reloading context after compression was about half the cost, and that the lists of skills, tools and agents loading into every session were the biggest driver.
- Recorded that a lower compression limit backfired, and added the rule to measure the size right after compression before changing it.
- Added a list of plugins and connectors that should not be removed because real work depends on them.

## v1: The basics (December 2026)

- Size the job first: quick, medium or large.
- Match model and effort to the job.
- Keep context small: new chats for new subjects, read only what is needed, no unneeded skills or subagents.
- Lean scheduled tasks and a usage audit.
