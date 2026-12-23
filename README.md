# Personal template

A minimal Jekyll template for a personal website with a profile, blog, experience timeline, and games.

The header includes a Night mode toggle. New visitors start in light mode; their selection is saved in browser storage for subsequent visits. Both palettes can be customized in `assets/css/style.css`.

## Notes

`/notes/` automatically lists topic indexes. Each topic shows its introduction above its related notes. Search includes note titles, note content, and topic introductions.

To add a topic, create `notes/databases/index.md`:

```markdown
---
layout: note-topic
title: Databases
---

My database learning roadmap and introduction.
```

Then add `notes/databases/indexing.md`:

```markdown
---
title: Database Indexing
date: 2026-09-19
---

Write your note here.
```

No topic entries in `_config.yml` are needed. Notes inherit their layout and find the nearest topic index by folder. Deeper folders can contain their own `index.md` with `layout: note-topic`; otherwise their notes belong to the closest ancestor topic. Topics and notes are listed alphabetically.

Optional note fields include `description`, `tags`, and `permalink`. Dates are only reference metadata: they do not control ordering, URLs, or publication. A date in a filename is not automatically used as the note date.

The existing `notes/text-searches/introduction.md` continues to supply the Text Searches index through its explicit permalink. Its content appears above the notes list.

## Free license

The repository includes the free [MIT License](LICENSE). Keep its copyright and license notice when reusing covered code. Personal content and third-party assets retain their existing rights.
