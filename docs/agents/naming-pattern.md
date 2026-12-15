# Naming pattern — detail

Read this **when changing token parsing, the dialog settings, or
`Utils.lua` token handling**. The user-facing token table is in `README.md`;
the invariant (extension preserved, not part of the pattern) stays in
`AGENTS.md`.

Token-based pattern string (editable in the dialog), default
`{date}_{custom}_{seq}`:

- `{date}` / `{date:<fmt>}` — capture date via
  `LrDate.timeToUserFormat(time, fmt)`. Default `fmt = "DD"` (switchable to
  `YY`, `YYYYMMDD`, …).
- `{custom}` — free text from the dialog, same for all stacks.
- `{seq}` — per-stack sequence number, zero-padded to a configurable width
  (default 2), start value configurable (default 1).

The **extension is preserved automatically per file** (Lightroom appends it on
rename); it is NOT part of the pattern.
