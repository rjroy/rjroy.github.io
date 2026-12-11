# Assume the Possible

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

**Assume the Possible** is a digital garden published via GitHub Pages at `rjroy.github.io`. Built with Astro, it supports Obsidian wiki-links via remark plugins and Tailwind CSS for styling. Content is publicly visible: write for readers, not just personal reference.

## Brand identity

Follow `brand/BRAND.md` and the scoped integration notes in `brand/README.md`. Use the approved `brand/assets/approved-a5.svg` unchanged; the public copy must remain byte-identical. Brand artwork is excluded from the site's CC BY license. Do not regenerate, recolor, crop, texture, or alter the mark. A.1 artwork and homepage recomposition require separate approval.

## Commands

```bash
# Local development with hot reload
bun run dev

# Build only (outputs to dist/)
bun run build

# Preview built site
bun run preview

# Type check
bun run check

# Auto-format files
bun run format
```

## Deployment

Pushes to `master` trigger automatic deployment via GitHub Actions. The workflow:
1. Installs dependencies with Bun
2. Builds with `bunx astro build`
3. Deploys to GitHub Pages

## Content Organization

The site is organized for readers, not workflow machinery.

**Visible in navigation:**
- `content/Thoughts/` - Short-form reflections and observations
- `content/Projects/` - Built and maintained work (Memory Loop, Vibe Garden, etc.)
- `content/Writing/` - Essays, series, and exploratory long-form work

**Hidden from navigation (still accessible via direct links):**
- `content/Inbox/` - Fresh captures, daily notes
- `content/Archive/` - Completed or superseded content
- `content/Resources/` - Reference materials
- `content/Attachments/` - Images and files
- `content/Metadata/` - Templates, config, Memory Loop data

## Terminology Mapping

- **"project"** - `content/Projects/`
- **"writing"**, **"essay"**, or **"exploratory article"** - `content/Writing/`
- **"thought"** - `content/Thoughts/`
- **"goals"** - `content/Metadata/memory-loop/goals.md`
- **"context"** or **"prompts"** - `content/Metadata/memory-loop/contextual-prompts.md`

## Creating Content

When a note should become a standalone piece, create the proper folder structure:

1. **Folder name**: Use Title Case with hyphens replacing spaces
   - Example: "Home Lab Setup" - `Home-Lab-Setup/`
2. **Main note**: Create an `index.md` inside the folder
3. **Location**: Choose based on content type:
    - Thoughts (short, dated reflections) - `content/Thoughts/`
    - Projects (built and maintained work) - `content/Projects/`
    - Writing (essays, series, and exploratory long-form work) - `content/Writing/`

**Examples:**
- New project "Memory Loop" - `content/Projects/Memory-Loop/index.md`
- New exploratory article "On Whimsy" - `content/Writing/On-Whimsy/index.md`

Related notes go as siblings to `index.md` within the same folder.

## Content Conventions

- Use Obsidian wiki-link syntax: `[[Note Name]]`
- Directories not routed (`Inbox/`, `Archive/`, `Resources/`, `Attachments/`, `Metadata/`) are excluded from navigation
- Mark drafts with frontmatter `draft: true` (excluded from build via content collection filtering)
- Dates in filenames use `YYYY-MM-DD` format
- Attachments go in `content/Attachments/`

### Attributing Writing

When Ron asks to attribute an article or essay to him, find its `content/Writing/<Article>/index.md` and set `personallyWritten: true` in its frontmatter. This opt-in flag displays “Written by Ronald Roy” on the article page. It means Ron wrote roughly 90% or more of the piece; do not infer it from the article's voice, subject, or site ownership. Leave other articles unmarked unless Ron explicitly names them. For an existing article, this is normally a one-file metadata change: do not redesign the page or revisit the attribution system. If the title could identify multiple articles, ask which one.

## Configuration Files

- `astro.config.mjs` - Site settings, remark plugins, wiki-link resolution
- `tailwind.config.mjs` - Tailwind theme and styling
- `src/content.config.ts` - Content collection schemas (writing, projects, thoughts)

## Memory Loop

This vault is integrated with Memory Loop for daily note capture and goal tracking.

**Configuration:**
- **Content root**: `/home/rjroy/Projects/Vaults/rjroy.github.io/content`
- **Inbox**: `Inbox/` - Daily notes created via the capture tab
- **Chat transcripts**: `Inbox/chats/` - AI conversations from the Think tab are saved here as searchable markdown
- **Goals file**: `Metadata/memory-loop/goals.md` - Active goals and priorities

**PARA directories:**
- Projects: `Projects/`
- Areas: `Writing/`
- Resources: `03_Resources/`
- Archives: `04_Archive/`

Daily notes are automatically created in the inbox through Memory Loop's capture tab and can be organized into the visible directories as they mature.

## Project tracking

Use Waystation project `githubio` for issue tracking. See [AGENTS.md](AGENTS.md#project-tracking) for the tracker workflow and handoff rules.
