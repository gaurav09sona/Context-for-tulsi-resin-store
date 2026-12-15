# context

A portable bundle of my AI working context — skills, plugins, memory and reference files —
so any model or assistant (Claude, ChatGPT, Gemini, local LLMs, Claude Code, Cursor, …) can
start from the same context without re-uploading files every time.

## Layout

| Folder | What's in it |
|---|---|
| `CONTEXT.md` | Who I am / how I work, connected tools & connectors, and how to load this repo into a new chat. **Start here.** |
| `skills/account-synced/` | Skills enabled on my Claude account that are openly licensed (docx, xlsx, pdf, pptx, skill-creator) |
| `skills/anthropic-public/` | Built-in document skills (docx, pdf, pptx, xlsx, frontend-design) |
| `skills/anthropic-examples/` | Example skills (algorithmic-art, mcp-builder, brand guidelines, canvas design, …) |
| `plugins/` | Installed plugins: **cinedance-block-library**, **realism-first-visual-generation**, **remotion**, **find-skills** |
| `memory/` | Persistent memory notes (one fact per `.md` file) |
| `uploads/` | Photos, videos and files I want every model to have |

Each skill is a folder with a `SKILL.md` (instructions) plus optional scripts/references.

## Using it with another model

- **Claude Code / Claude cloud sessions:** select this repo when starting a session, or
  `git clone` it; copy skills into `~/.claude/skills/` to make them invocable.
- **Claude.ai / ChatGPT / Gemini (no shell):** attach `CONTEXT.md` plus the `SKILL.md` of the
  skill you need, or paste the repo URL if the model can read GitHub.
- **Any agent with a shell:** `git clone` this repo, then tell it: *"Read CONTEXT.md and use the
  skills in skills/ and plugins/ when relevant."*

## Keeping it updated

Add files to `uploads/`, new notes to `memory/`, new skills to `skills/`, then commit and push.
Large media (>100 MB per file) needs Git LFS.

> **This repo is public.** Only openly licensed skills are included (Apache-2.0, MIT, or my own
> uploads). Anthropic skills marked "all rights reserved" or shipped without a licence were left
> out: computer-use, chrome-browser, built-in-browser, artifact-emulator, android/iphone
> widget builders, file-reading, pdf-reading, video-making, docs, deep-research,
> google-workspace, import-memory, morning, doc-coauthoring, setup-writing-style,
> claude-science-migration, product-self-knowledge, session-start-hook. They're built into
> Claude already, so nothing is lost there. Don't put private photos, face references or client
> files in `uploads/` while the repo is public.