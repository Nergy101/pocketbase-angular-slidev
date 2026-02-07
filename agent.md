# Agent instructions

## Slidev project

This is a **Slidev** project. When editing or adding content:

- **Always check that slides and layouts are properly formatted.**
- Slide frontmatter must use **YAML between `---` delimiters**, not markdown headings. Correct format:

  ```markdown
  ---
  layout: default
  ---

  # Slide title
  ```

- **Wrong** (shows "layout: default" on the slide): a line like `## layout: default` or any layout line outside a `---` block.
- After any edit to `slides.md`, verify there are no stray `## layout: ...` lines; convert them to proper `---`/`layout: ...`/`---` frontmatter blocks.
