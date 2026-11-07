# LLM Wiki Schema — Coding Notes

## Purpose
Personal knowledge base for studying. Notes must be concise but complete — essential info + important details for recall months later.

## Structure
- Raw sources: not used (notes are the source)
- Wiki: existing markdown files in current folder structure (General/, Web/, Spring/, etc.)
- Schema: this file (CLAUDE.md)

## File Format
Every markdown file follows:
```
#tag1 #tag2 #tag3
https://example.com/link1 https://example.com/link2

Note content starts here. Use [[wiki-links]] for cross-refs.
```

- Line 1: tags (space-separated, no frontmatter)
- Line 2: web URLs (space-separated, optional)
- Line 3+: note content

## Tag Conventions
- `#def` — definition
- `#theory` — concept/theory
- `#tool` — tool/IDE/config
- `#web` — web/network
- `#spring` — Spring framework
- `#maven` — Maven
- `#security` — security
- `#prog-lang` — programming languages
- Add domain-specific tags as needed

## Abbreviations (use consistently)
| Abbrev | Meaning |
|--------|---------|
| `def` | definition |
| `prop` | property |
| `ex` | example |
| `rmk` / `>` | remark |
| `≠` / `!=` | not equal / different |
| `⇒` | implies / leads to |
| `∃` | exists |
| `∀` | for all |
| `&` | and |
| `w/` | with |
| `w/o` | without |
| `etc.` | etcetera |
| `~` | approximately |
| `lvl` | level |
| `dep` | dependent |
| `exec` | execute |
| `config` | configuration |
| `impl` | implementation |

## Cross-References
- Use `[[Page Name]]` for internal links
- Use `[[Page Name|display text]]` for custom display
- Always link related concepts

## Index Maintenance
- `index.md` at root catalogs all pages
- Organized by category (folder) → tag → page
- Each entry: `- [[Page]] — one-line summary`
- Update on every ingest/query that creates new pages
- **Title format:** space between `(` and first tag: `## Spring/SB Features ( #spring)` not `## Spring/SB Features (#spring)` — required for Obsidian link rendering

## Ingest Workflow
1. Read new source
2. Extract key entities/concepts
3. Create/update wiki pages (one per entity/concept)
4. Add cross-refs to related pages
5. Update `index.md`
6. No log.md

## Query Workflow
1. Read `index.md` to find relevant pages
2. Read those pages
3. Synthesize answer with citations
4. Optionally file answer as new wiki page

## Lint Checks (periodic)
- Contradictions between pages
- Stale claims superseded by newer notes
- Orphan pages (no inbound links)
- Missing pages for frequently-linked concepts
- Broken cross-refs

## Output Formats
- Markdown pages (default)
- Comparison tables
- Marp slides (if requested)
- Matplotlib charts (if requested)

## Folder Structure (preserve existing)
```
coding-notes/
├── CLAUDE.md
├── index.md
├── - Attachments/    ← images (Obsidian) + raw sources for ingestion
├── General/
│   ├── Defs/
│   ├── General theory/
│   └── Tools/
├── Web/
└── Spring/
    ├── Init/
    ├── Features/
    ├── Security Config/
    └── Maven/
```

No `/wiki` subfolder. Wiki pages live in existing folders. Drop new sources in `- Attachments/` for ingestion.