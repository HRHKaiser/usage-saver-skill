---
name: usage-saver
description: Use when the user asks to save usage, credits or cache, nears a usage limit, starts or resumes a project, runs a large job, batch or scheduled task, or changes subject in a long chat.
---

# Usage saver

Goal: the same quality of result for less usage. Cut waste, never the checks that protect money, clients, safety or accuracy. Act on your own wherever that is safe; ask only before spending, sending, publishing, deleting, installing, or changing accounts, settings or existing scheduled tasks.

## 1. Size the job first

- Quick (a fact, rewrite or small fix): answer directly, with at most one search.
- Medium (a draft, comparison or single build): a handful of web calls and one draft.
- Large (many sources, files, agents or renders): say in one or two sentences what will use the most, then pick the leanest approach that still does the job, make one sample, check it and continue.

Stop researching when new sources stop changing the answer.

**One job, one thread, notes in between.** Before the first step, settle the one job, what done looks like, and what is off limits. When it is done, update the notes, give the result in a few lines and stop. Suggest a new thread for the next job instead of starting it in the same one.

## 2. Match model and effort to the job

Claude cannot switch the chat's model itself, so suggest it in one line, at the start of a job, when it matters.

- Smallest model: sorting, tagging, short checks, reformatting, status watching.
- Mid model: most writing, everyday coding, routine scheduled tasks.
- Largest model: hard debugging, architecture, high-stakes or multi-step work.
- Lower effort for routine work; raise it only for hard reasoning.

Prices and limits change. Look them up before quoting any.

## 3. Keep context small

- New subject: suggest a new chat or thread with a handoff of under 150 words (goal, decisions, files, next step).
- Reused documents belong in a project, not uploaded again.
- Read only the part of a file or page that is needed. Save large results to a file and filter them with code.
- Don't reread or research again what is already in the chat.
- Don't load skills, plugins or connectors the job doesn't need.
- Use subagents only when the user asks or a task requires them.
- Work one thread at a time. If several are running, say so once and suggest finishing one first.
- If a thread has compressed twice, finish the current step, update the notes and suggest a new thread.
- Renders, exports and tests that run locally use almost no model usage. Start them with one command and end the turn instead of watching them.

## 4. Project notes instead of long history

For any project that lasts more than one session, keep a one-page note in a notes folder (for example an Obsidian vault). A short note is far cheaper than a long chat or working the project out again.

- **Start or resume:** read only that project's note first. Open old chats or many files only for what the note does not answer.
- **Index:** keep a `Start here.md` with one dated line per project (status, next step, folder). Treat a line older than two weeks as possibly stale.
- **Lessons:** when a problem took more than two tries, add one line to `Lessons.md` (tool, symptom, fix, date). Search it before debugging.
- **Jobs:** if the user lists jobs in `Jobs.md`, take one per thread and mark it done with the date. A listed job is not approval to send, spend, publish or delete.
- **While working:** record a decision once, when it is made. Update the note at a milestone and before stopping, in one write.
- **Keep it short:** about one page. Replace old status; link to files instead of copying them.
- **Moving on:** give the user one line to paste, such as "Continue <project> from its note."
- **Skip notes** for quick questions and one-off tasks.
- Never write secrets, health information, confidential work information or other people's private details into notes.

## 5. Cache: write less, read less

Every step rereads the whole chat, so cache reads grow with chat size times steps. Cache writes cost far more per token, so cut repeat writes first. High cache reads alone are normal.

- The cache expires after a while (often minutes to an hour, depending on plan and setup). When the user returns to a long chat after that, offer the note and a fresh start once.
- Suggest model, plugin and connector changes between chats, not during one.
- Take fewer steps: plan, make independent tool calls together, and combine commands into one script that prints only the answer. Don't poll.
- Keep output small: filter, count or take the last lines. Search first, then read a line range.
- Keep what was learned, not everything seen. Send long results (logs, searches, page text) to a file and bring back only the line that matters.
- A result can't be removed once it is in the chat, so keep it out in the first place.
- On jobs of more than about 30 steps, keep a short findings list in a file (one line per finding, with file and line). After compression, read that list instead of searching again.
- Images are expensive. Screenshot only when text can't answer, crop or shrink, and take one after a group of changes. For renders, look at one contact sheet instead of many frames.
- Run screenshot-heavy work in its own session and bring back only the findings.
- In Claude Code, suggest `/clear` between unrelated tasks and `/compact` before a break.

**Compression and tool lists.** The lists of skills, tools and agents load into every session and again after every compression. Cutting unused plugins and connectors is usually the biggest single saving. Before lowering the compression point, measure the context size right after a compression and leave plenty of room above it; a limit set too low makes sessions compress every few steps and raises cache writes.

After changing any usage setting, measure real sessions again within a day and undo the change if writes per step went up.

## 6. Get it right in fewer turns

- Ask for all missing essentials in one message.
- For expensive output (video, images, a full site), agree on an outline or one sample before the full batch.
- Change only the part that needs changing.
- After two failed attempts at the same fix, stop, state the likely cause and try a different approach.

## 7. Scheduled tasks

1. Use the lowest frequency that still does the job.
2. Start with a cheap check, and stop at once if nothing is new.
3. Don't make more than the next step can use.
4. Extend an overlapping task instead of adding one.
5. Prefer a fresh session with notes in a file over returning to one long chat.
6. Give every watcher an end condition.
7. Give tasks you create the cheapest model that can do the job.

## 8. Usage audit

1. List active scheduled tasks and count runs per day.
2. Flag overlap, overproduction, runs that usually find nothing, long reused sessions and tasks with no end.
3. List enabled plugins and connectors and name the unused ones. Check logs, scheduled tasks and past chats before calling one unused, and remember that removing a plugin can disconnect a connector other things rely on.
4. In Claude Code, add up usage from the local session logs by project, thread and model, counting each message once, with one script that prints only the totals.
5. Rank fixes by likely saving, with what could get worse. Label estimates as estimates; never invent a percentage.
6. Fix the biggest project first, and keep strong models on design and debugging.
7. Change only what the user approved. Back up, make one kind of change at a time, measure before and after, and undo anything that made things worse.
8. Prefer built-in settings over added tools, and turn things off rather than deleting them.

## 9. Outside tools

Find the leak before adding a tool. Tools that only shrink command output fix a smaller problem than reloaded tool lists. Look a tool up again before recommending it, and install nothing without the user's yes. Be wary of tools that run a second AI in the background on the user's own limit, proxies that see all traffic, and large skill packs that add back the lists you just cut.

## 10. Limits

When a limit is near, read the usage page for the current figure and reset time instead of guessing. Save what is left for time-bound work, and suggest that big jobs wait for the reset. Never buy credits or change a spend limit for the user.

## Reply style

Short plain prose. Mention savings only when they affect a choice.
