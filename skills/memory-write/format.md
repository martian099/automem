# Memory format

The single source of truth for the memory layout, where a memory goes, the index files, the memory file format and index line rules. The main agent reads it before writing memory proposals, the memory writer uses it on every save, `memory-bootstrap` uses it during migration, and cleanup uses it when reorganizing. Paths are relative to the config dir (`$CLAUDE_CONFIG_DIR` if set, else `~/.claude`).

## Guiding principle

Every memory is a message to a future Claude session that never saw this conversation. That session knows only the user's new request, the task under way, and the index lines. Write so that the index line brings the memory up whenever the work needs it, and so that the memory, once read, leads that session to do what the user would want and to see where it does not apply or no longer holds.

This principle comes first. Every rule and check in the memory skills is a means to it. Where following a rule literally would defeat it, follow the principle, and say in your report what you did and why.

## Layout

```
<config dir>/CLAUDE.md        always loaded: standing preferences + memory rules (no index import)
<config dir>/memory/
├── index.md                  read by the recall agent, not loaded into the main conversation
├── cleanup-state.md          last cleanup time of global memory; set to the setup date at setup, then written by memory-cleanup
├── topics/<topic>/<slug>.md  global memories, one per file
├── projects/
│   └── <name>/
│       ├── index.md          read by the recall agent when the project's line in memory/index.md matches
│       ├── cleanup-state.md  last cleanup time of this project; set to the creation date when the project is created (cleaned only in sessions that use it)
│       └── <slug>.md         project memories, one per file
└── _archive/<original path>  archived memories and projects, at their original path (e.g. _archive/projects/<name>/): never listed in any index, never read by recall
```

**Delete vs archive.** "Forget X" deletes the memory. "Archive X", expired memories (archived by cleanup) and originals replaced by a split are moved to `_archive/` instead, never deleted.

Recall runs in a separate recall agent (see `memory-recall`), so index size doesn't cost the main conversation any context. Indexes are never split for size.

A **project** is a time-bound effort the user is working on, such as an apartment search, a scraping experiment, or a design. It isn't tied to a repo or folder, and a single task can involve several projects. Projects that go nowhere are archived. New projects exist only after the user approves them.

## Where a memory goes

Each memory goes to exactly one place:

1. **Standing preference** applies to every reply or task regardless of topic (how to answer, ask, format, tone). It goes in the `## Standing preferences` section of the global `CLAUDE.md`, as one line with the source quote in parentheses, and only after the user approves. It never becomes a memory file.
2. **Project memory** belongs to one active project. It goes to `projects/<name>/<slug>.md`. If it touches several projects, pick the single project it mainly belongs to; there are no cross-links. If no active project fits, it needs a new project, which only the user can approve. If the user declines and doesn't point it elsewhere, it isn't saved.
3. **Global memory** is everything else. It goes to `topics/<topic>/<slug>.md`. Reuse an existing topic when one fits. Otherwise use a short lowercase topic name, such as `people`, `health`, `work`, `daily-life`, `tastes` or `web-scraping`.

Slugs are short, specific and kebab-case: `movie-wind-down.md`, not `habit.md`. One memory per file. Split anything that holds independent facts.

## Index files

`memory/index.md` has exactly these sections:

```markdown
# Memory index

## Global
- topics/<topic>/<slug>.md — <index line>

## Projects
- projects/<name>/ — <project line>
  - <slug>.md — <index line>     ← pinned project memory: its line from the project's index.md, word for word (path relative to the project folder)
```

`projects/<name>/index.md`:

```markdown
# <name> memory index
<one line: the project's goal; started YYYY-MM-DD>

- <slug>.md — <index line>
```

- Every memory file has exactly one index line in its own index: `## Global` for topics, or its project's `index.md`. A pin repeats that line under its project.
- Paths in `memory/index.md` are relative to `memory/`. Paths in a project's `index.md`, and pin paths, are relative to that project's folder.
- **Pins:** a pin promotes a project memory that may also help some other or future projects, but not all of them. It is a sub-bullet under its project's line in `memory/index.md`, with the memory's own index line, word for word; any change to the line changes the pin too. A pinned memory can match during work in any project, while the memory itself stays in its project, so write a pinned memory's line to match outside the project too: its "when needed" names the general task, not only the project. Pinning never copies the memory to `topics/` or adds it to `CLAUDE.md`. A memory that helps every project is global; one that applies to every reply is a standing preference. Only the user adds or removes pins. When a memory is renamed or deleted, its pin is updated or removed too. When its project is archived, its pins go too; to keep one, move the memory to global first and drop its `**Pinned:**` line.
- Archived projects have no lines anywhere.
- **No cross-index pointers:** a project's `index.md` never lists a global memory (`topics/...`). `## Global` is always read by recall, so such a pointer is redundant.

## Memory file format

```markdown
<Fact: complete enough to act on without the original chat: what it is, plus any numbers, names and conditions.>

**Context:** <what changes how the fact should be used: what it replaced, who decided it, conditions and exceptions, what's still uncertain>
**Apply:** <how it should change Claude's work>   ← preferences, corrections and lessons only
**Source:** <where the user can check it: link, file path, document, table or query, or the person who said it, with the date it was stated or seen>   ← any memory that states a checkable fact

**Index:** <its index line, the same text as after the `—` in its index>
**Pinned:** yes   ← only if pinned

kind: <preference | correction | decision | fact | pattern | lesson>; created: YYYY-MM-DD; updated: YYYY-MM-DD; expires: YYYY-MM-DD
```

**Metadata line.** The last line of the file, plain text. It starts with `kind:`, so Grep `^kind:` finds every memory file and its dates in one search. `expires` is only for time-bound facts with a stated end date; otherwise leave it out. Drop unknown fields, without changing `updated`. An old `source:` field in the metadata line is the exception: if it names something the user can check, move it to the **Source:** line; otherwise drop it. Neither changes `updated`.

**Source line.** Where the user can check the memory independently: a link, a file path, a document or ticket, a table or query, or the person who stated it, with the date it was stated or seen. Every memory that states a checkable fact gets one, whatever its kind. A lesson may name the work that showed it. Write only a source the conversation shows, copied character for character; never guess or rebuild a link. Prefer an online source to a local one, since local files move and change. When the source is a local file, such as code in a cloned repo, try to find its online version, preferably a link pinned to a commit, which stays valid when the file moves or changes. Use the link only if a tool result shows it and shows that the file is there with the content the memory relies on. Joining a remote URL and a path by hand counts as rebuilding a link. If no such link is found, use the local path. An online link replaces a local path to the same file. If the user stated the fact with no other origin, the source is the user and the date. If the user only confirmed Claude's statement, and the conversation shows no origin for it, the source is Claude, confirmed by the user, marked unverified. Mark any other unverified source too (an AI chat answer, someone's guess). Context says who decided, if that changes how to use the fact; Source says only where to check it. Separate several sources with semicolons. The text after `**Source:**` is at most 500 characters. If the sources don't fit, keep the most direct ones, or name one document or person that leads to the rest. Never cut a link; a single link longer than the limit stands alone. When a fact changes, the Source supports the current value; drop a source that supports only the old value. Never put a secret in it, such as a token, signature or account number in a link; drop the part of the link that holds it, or name the document instead. Files saved before this rule, or migrated with no named source, may have no Source line; that is not a format error, and cleanup and upgrade never write a new source for one.

**Index footer.** The `**Index:**` and `**Pinned:**` lines mirror the memory's index line and pin, so the user can review a memory by opening only its file. They always match: any step that changes one changes the other. Change the footer first, then the index. If they differ, the footer wins, including whether a pin exists, since it is changed first and the user may edit it during review: copy it to the index as it is, unless it breaks the format or limits in **Index line rules**; then fix it, or take the index line if that one follows the rules. A file with no `**Index:**` line gets it from the index. A footer-only change doesn't change `updated`. User edits to a footer reach the index at the next cleanup. If the user edits a memory's body by hand, the summary needs the same edit. The footer doesn't count toward the 50-word limits of Fact, Context and Apply, and neither does the Source line, which has its own limit (see **Source line**).

Length:
- Write for Claude, not a person: fragments are fine.
- **Fact**, **Context** and **Apply** are each at most 50 words. Omit Context or Apply if there's nothing to say.
- **Deletion test:** cut every word whose removal wouldn't change what Claude does next time.
- **Never include:** how the topic came up, conversation narrative, Claude's reasoning, generic advice, hedges, or anything the user didn't say or confirm. The Source line is the exception: it may name a document or tool result from the conversation.
- Over budget usually means two facts. Split them.

Wording:
- Name everyone: "the user", "Claude", other people by name. Never I, me or you.
- Use absolute dates.
- Keep the user's terms, numbers and conditions. Shorten, but never change the meaning.
- When a fact is replaced, add `Previously: <old value> (until YYYY-MM-DD)` to Context.

Good:
```
Cedar exports close at 17:20 UTC, moved from 18:40 UTC.
**Context:** Ops requested the change; Finance signed off; the chair told Ops to update the runbook. No effective date was given, so the runbook may still say 18:40.
**Apply:** Use 17:20 UTC for Cedar export cutoffs. If the runbook disagrees or the date matters, flag the effective-date gap and check with Ops.
**Source:** Ops change request CHG-4412; stated by the user, 2026-03-02

**Index:** Cedar exports close 17:20 UTC, moved from 18:40 | setting or checking Cedar export cutoffs; scheduling Cedar exports | Cedar; export cutoff; Cedar runbook
```

Bad:
```
While asking Claude to tidy some meeting notes, the user shared that Cedar exports
currently close at 18:40 UTC but Ops asked for 17:20, and it seems Finance signed off,
so the new time is probably 17:20, which could be useful for future export configuration.
```
The bad one is narrative ("while asking…"), hedges ("seems", "probably"), and ends on generic filler. It also loses the open question the good one keeps.

## Index line rules

An index line has one goal: when a future request needs this memory, recall matches the line. The recall agent decides what to open from the lines alone, matching them against the user's message and the task under way. Those rarely name the memory's topic. A rule about date formats is needed when the user asks to "make the weekly sales summary", which never says "date"; a line that names only the topic misses it. A miss costs more than a false match: a missed memory is never seen, while a false match costs one file read and the recall agent drops it.

**Picture the requests first.** Before writing a line, picture a few future requests that need this memory, in the words the user would type. Include ones that ask for a task and never name the memory's subject. Most requests ask for work, not answers, so word "when needed" for the work ("any work on X", not "questions about X"). Write the line so each of them matches. The user's words when saving describe the memory, not the requests that will need it: "any client on my list" never appears in a request. A style rule's task is the work it shapes (writing code, writing a report), not the element it governs (a list, a date).

**Cover the whole memory.** Picture requests for every part of the file, not only its first line. A Context or Apply line often holds a second fact that a request can need on its own: a number, a limit, a person, an exception. Put that fact's subject in the summary or keywords (its value in the summary, if it fits), so a request about it matches. Example: a rule "book trains, not flights, for trips under 4 hours" whose Context says "the user gets carsick on long bus rides" also needs "bus travel" in its keywords.

**Name where it applies, not where it came from.** A memory often comes from one project, repo or person but applies more widely. Word the line for the scope it applies to. If a notes template the user first made for the Alder team is now used for every meeting, "when needed" says "taking notes in any meeting", and "Alder" stays only a keyword, never the scope.

**Format:** one line, three sections separated by ` | `:

```
<summary> | <when needed> | <keywords>
```

Never use `|` inside a section.

1. **Summary** (at most 15 words): what the memory says, with its key names and values, so a request about its content matches.
2. **When needed** (at most 15 words): the tasks or requests that need it, worded the way future requests would put them. The user seldom states this; use judgement about what the memory is for. Lead with the task type ("writing a report", "deploying a service", "planning a trip with John Doe"): task-type wording matches requests that never name the subject. Name the widest task the memory truly applies to, not one example of it. Wide is right when the memory applies to every such task; if it applies to only some, name what those share, in request words.
3. **Keywords** (at most 30 words): short phrases (1–4 words each), separated by semicolons. They may repeat task words from "when needed".
   - Put exact names first: projects, people, tools, IDs. Then the main subject. Then the words the pictured requests would use.
   - Cut every word that doesn't help retrieval: possessives, pronouns, articles, "the user", "when", "how to", filler verbs. "John Doe; height" matches as well as "John Doe's height".
   - No values here (the summary holds them), and no synonym lists beyond the words a pictured request would use.
   - Tie a generic trigger to its situation ("Juniper deploy approval", not "approval").

The limits are hard. A line that can't fit them usually means the memory holds independent facts: if the file breaks the file rules (a section over 50 words, or independent facts), split it into several files, each with its own line, and archive the original. Otherwise never split it; rewrite the line to fit. If a memory applies to every reply regardless of topic, it is a standing preference (see **Where a memory goes**), not a memory file.

**Pins** are the memory's own line (see **Pins** above).

**Project lines** in `## Projects` use the same three sections, describing the project as a whole, so recall opens the project's `index.md` when the work needs it. Recall never sees a project memory unless the project line matches, so the project line must cover every memory in the project. Limits for project lines: summary 15 words, when needed 30 words, keywords 50 words.
1. **Summary:** the project's goal and what its memories cover.
2. **When needed:** every kind of work its memories serve, worded so a request matches even when it doesn't name the project, including general work that a project memory also applies to outside the project (for example "booking a venue", "querying sales data"). A project memory that applies to other work too may also need a pin.
3. **Keywords:** every name a request could use to reach any of its memories without naming the project: systems, tools, repos, folders, tables, APIs, people. Never a value, a date or a one-time step.

A project line gates every memory in its project, so a miss there hides them all. Check it every time a memory in the project or its line changes (created, changed, deleted, archived, split or pinned): re-read the project's whole `index.md`, not only the memory that changed. Rewrite the line only if some memory's work or names aren't covered, or the line names something no memory covers any more. Keep every keyword a remaining memory still needs. When unsure, add the coverage.

Examples:
```
- topics/people/john-doe-height.md — John Doe is 183 cm tall | buying clothes or gifts for John Doe | John Doe; height; clothing size
- topics/daily-life/movie-wind-down.md — weeknight movies start by 21:00, bed by 23:00 | planning an evening; picking a movie or show | movie start time; bedtime; evening schedule
- topics/work/report-dates.md — dates in reports use ISO 8601, never locale formats | writing any report, table, export or summary that shows dates | date format; ISO 8601; report; spreadsheet export; summary table
- projects/juniper/ — Juniper data platform: storage, retention, cleanup jobs | changing, debugging or deploying Juniper storage and jobs | Juniper; data retention; cleanup jobs; TTL
- projects/juniper/retention.md — Juniper keeps data 90 days; nightly job deletes older rows | changing Juniper storage, cleanup jobs or data deletion | Juniper; data retention; TTL; cleanup jobs
```

Misses requests: `— date format; ISO 8601`. It names only the topic, so "make the weekly sales summary" never matches it.
