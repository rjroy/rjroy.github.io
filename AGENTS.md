# Agent Instructions

## Brand identity

The site name is **Assume the Possible**. Follow `brand/BRAND.md` and the scoped integration notes in `brand/README.md`. Use the approved `brand/assets/approved-a5.svg` unchanged; the public copy must remain byte-identical. Brand artwork is excluded from the site's CC BY license. Do not regenerate, recolor, crop, texture, or alter the mark. A.1 artwork and homepage recomposition require separate approval.

## Attributing Writing

When Ron asks to attribute an article or essay to him, find its `content/Writing/<Article>/index.md` and set `personallyWritten: true` in its frontmatter. This opt-in flag displays “Written by Ronald Roy” on the article page. It means Ron wrote roughly 90% or more of the piece; do not infer it from the article's voice, subject, or site ownership. Leave other articles unmarked unless Ron explicitly names them. For an existing article, this is normally a one-file metadata change: do not redesign the page or revisit the attribution system. If the title could identify multiple articles, ask which one.

## Non-Interactive Shell Commands

**ALWAYS use non-interactive flags** with file operations to avoid hanging on confirmation prompts.

Shell commands like `cp`, `mv`, and `rm` may be aliased to include `-i` (interactive) mode on some systems, causing the agent to hang indefinitely waiting for y/n input.

**Use these forms instead:**
```bash
# Force overwrite without prompting
cp -f source dest           # NOT: cp source dest
mv -f source dest           # NOT: mv source dest
rm -f file                  # NOT: rm file

# For recursive operations
rm -rf directory            # NOT: rm -r directory
cp -rf source dest          # NOT: cp -r source dest
```

**Other commands that may prompt:**
- `scp` - use `-o BatchMode=yes` for non-interactive
- `ssh` - use `-o BatchMode=yes` to fail instead of prompting
- `apt-get` - use `-y` flag
- `brew` - use `HOMEBREW_NO_AUTO_UPDATE=1` env var

## Project tracking

Waystation project `githubio` is this repository's tracker. Do not use a Beads workspace inherited from a parent directory. The original Beads IDs and records are preserved in the migrated Waystation issue notes.

Do not commit, push, or sync external data without explicit authorization. At handoff, report changed files, validation, and issue status.

<!-- BEGIN WAYSTATION INTEGRATION v:2 -->
## Waystation

Project work for this repository is tracked in Waystation. Mutations are
scoped to the active project, and model inputs cannot override mutation
authority. Use Waystation for all durable task tracking; do not duplicate or
drop work by tracking it in a parallel system.

### Quick Reference

- `waystation_work()` — ready and in-progress work for the active project
- `waystation_refresh()` — current issues and knowledge
- `waystation_issue_find({query?, project?})` — find issues by ID or title, including blocked and closed ones
- `waystation_issue_get({id})` then `waystation_issue_patch({id, revision, changes})` — read an issue, then edit or reparent it
- `waystation_issue_claim` — claim ready work atomically; release with its epoch and generation, or take over with `previousSession` and that token
- `waystation_issue_create` — create an issue in the active project
- `waystation_knowledge_get/add/patch/remove` — explicitly scoped project knowledge; patch and remove require the current revision
- `waystation_knowledge_import` — import source as a pending proposal for an assigned curator and independent reviewer; use `waystation_knowledge_redispatch` if dispatch needs retrying
<!-- END WAYSTATION INTEGRATION -->
