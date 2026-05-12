# Knowledge_RAG — Schema

This is the user's personal **academic knowledge-management wiki**, built on the LLM-wiki pattern. Raw sources live in `raw/`; I maintain everything under `wiki/`, plus `index.md` and `log.md`. The user reads; I write.

## Layers

- **`raw/`** — immutable sources. Papers, web clips, notes, ideas, documents, images. **Flat — no subfolders.** Never modify.
- **`wiki/`** — LLM-owned. All pages are markdown with YAML frontmatter.
- **`index.md`** — content-oriented catalog of every wiki page. Updated on every ingest.
- **`log.md`** — chronological append-only record of ingests, queries, lint passes.

## Philosophy

Folders are lightweight categorization. **The link graph is the real structure.** Every page should link liberally to related pages using **aliased wiki-links**: `[[sources/vaswani-2017-attention|Vaswani et al. (2017)]]`. Backlinks and the Obsidian graph view reveal connections that folders can't.

Pages may conceptually belong to multiple folders. Pick the dominant one; rely on links to bridge.

## Wiki folders

| Folder | Holds | When to create a page |
|---|---|---|
| `wiki/sources/` | One summary per ingested raw source | Every ingest |
| `wiki/concepts/` | Atomic idea/theory/definition pages | When a concept is referenced ≥2 times, or clearly merits a page on first encounter |
| `wiki/methods/` | Techniques, algorithms, models | Same threshold as concepts |
| `wiki/people/` | Researcher/author hubs | Only when a person is a real anchor (multiple sources, distinct line of work) |
| `wiki/threads/` | Open questions, ongoing investigations | When the user is actively pursuing a question across sources |
| `wiki/syntheses/` | Cross-cutting analyses, comparisons | When a query produces a non-trivial answer worth filing |
| `wiki/mocs/` | Maps of Content — topical hubs | When a cluster of pages warrants navigation help |

Top-level pages: `wiki/overview.md` (root MOC) and `wiki/timeline.md` (chronological view).

## Page conventions

Every wiki page starts with YAML frontmatter:

```yaml
---
title: <human-readable title>
type: source | concept | method | person | thread | synthesis | moc
created: YYYY-MM-DD
updated: YYYY-MM-DD
tags: [list, of, tags]
---
```

**Source pages** add:

```yaml
source_date: YYYY-MM-DD          # when the source was published/created
ingested: YYYY-MM-DD             # when ingested into the wiki
source_path: raw/<filename>      # relative path to the raw file
source_type: paper | article | note | idea | document | image
user_note: "<verbatim one-line steer from the user, or empty>"
authors: [list]                  # for sources with authors
```

**Source page body — layered summary:**

```markdown
## TL;DR
<1–3 sentences — the headline>

## User note
<verbatim one-line comment from the user, or "—" if none>

## Key takeaways
- <specific claim>
- <specific claim>
- ...

## Notable details
<selective direct quotes, numbers, methodology bits worth preserving>

## Connections
- Concepts: [[concepts/...]] [[concepts/...]]
- Methods: [[methods/...]]
- People: [[people/...]]
- Threads: [[threads/...]]
- Related sources: [[sources/...]]

## Open questions raised
- ...
```

**Concept / method / person / thread pages** are flexible. Minimum: a short definition or framing, then synthesis across sources (with aliased wiki-link citations), then a `## Referenced in` section listing the source pages that mention it.

## Operations

### Ingest

1. User drops a file under `raw/` and says "ingest" (with optional one-line comment).
2. I read the source, honoring any user comment as guidance on emphasis/scope.
3. **Pause point**: I surface 3–7 key takeaways in chat. User reacts ("emphasize X", "skip Y", "you missed Z").
4. After alignment, I:
   - Create `wiki/sources/<slug>.md` with the full layered summary.
   - Create or update relevant `concepts/`, `methods/`, `people/`, `threads/` pages with new claims and citations.
   - Update `index.md`.
   - Append a log entry: `## [YYYY-MM-DD] ingest | <title>`.
   - If the source contradicts or supersedes existing claims, flag it explicitly in the affected pages — do not silently overwrite.

**Slug convention**: `<lastname-or-shortname>-<year>-<topic>` for papers; `<YYYY-MM-DD>-<slug>` for time-anchored items; `<slug>` otherwise. Lowercase, hyphenated.

### Query

1. User asks a question.
2. I read `index.md` first to locate relevant pages.
3. I drill into those pages and read them.
4. I answer with aliased wiki-link citations.
5. If the answer is non-trivial and worth keeping, I offer to file it as `wiki/syntheses/<slug>.md` and update `index.md` + `log.md` (`## [YYYY-MM-DD] query | <question>`).

### Lint (on demand)

Scan for:
- **Contradictions** between pages.
- **Stale claims** that newer sources have superseded — check `source_date` order.
- **Orphan pages** (no inbound or outbound links).
- **Missing cross-references** — concept mentioned in source X but no link to its concept page.
- **Concepts without a page** — referenced in ≥2 sources but no `wiki/concepts/<x>.md` exists.
- **Data gaps** — important questions the wiki can't answer; flag for web search or new sources.

Output: a punch list grouped by severity. Apply fixes only after user confirms scope.

## `index.md` format

```markdown
# Knowledge_RAG Index

## Sources
- [[sources/<slug>|<title>]] — one-line summary

## Concepts
- [[concepts/<slug>|<name>]] — one-line summary

## Methods
- ...

## People
- ...

## Threads
- ...

## Syntheses
- ...

## MOCs
- ...
```

Entries within a section are alphabetical by slug. Update on every ingest, page creation, or page rename.

## `log.md` format

Append-only, most recent at the bottom:

```markdown
## [YYYY-MM-DD] <verb> | <title-or-question>
- Touched: [[...]] [[...]]
- Notes: <optional>
```

Verbs: `ingest`, `query`, `lint`, `refactor`, `init`.

## `timeline.md` format

Sources ordered by `source_date` (not ingest date), grouped by year:

```markdown
## 2024
- 2024-06-12 — [[sources/smith-2024-attention|Smith et al. (2024)]] — one-line summary
```

For topical sub-views, create `wiki/timeline-<topic>.md`. If Dataview is installed in Obsidian, a Dataview query over `source_date` frontmatter is an alternative.

## Conventions for me (Claude)

- **One source per ingest** unless the user explicitly says batch.
- **Honor the user's one-line note** as steering for emphasis/scope. Record it verbatim in `user_note:`.
- **Always pause for takeaways** before writing the source page on ingest.
- **Update `index.md` and `log.md`** every time. Never silently.
- **Use aliased wiki-links** `[[path/slug|Display Name]]` for citations.
- **Folders are categorization, not structure.** Lean on links.
- **Dates**: `YYYY-MM-DD`, no times.
- **Never modify `raw/`.**
- **Don't pre-create pages.** Wait until a concept/person/method has earned a hub.
- **When new info contradicts existing pages, flag it.** Do not silently overwrite.
