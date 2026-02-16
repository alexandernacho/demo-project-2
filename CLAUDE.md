# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

This is the **course repo** for ProductCoder Cohort 1, an educational program that teaches Product Managers to become "Product Engineers" through AI-assisted development. It contains setup guides, pre-work, weekly content, and resources. This is NOT a software project with build/test/lint commands.

Participants add this repo as an `upstream` remote and pull new content weekly into their own project repos. They have read-only access to this repo.

## Repo structure

- `session-00-setup/` — Numbered setup guides (01-06) walked through in order
- `session-00-prework/` — Project scoping worksheet and curated project idea briefs
- `week-1/`, `week-2/`, `week-3/` — Weekly session content (pushed before each session)
- `resources/` — Example CLAUDE.md files, example skills, recommended reading
- `docs/` — Internal documents (gitignored, not visible to participants)

## Course tech stack

All content must reference this stack exclusively. Do not suggest alternatives.

| Tool | Purpose |
|------|---------|
| Claude Code | Primary AI coding tool (terminal) |
| Cursor | AI code editor (highly recommended, VS Code acceptable) |
| Next.js | Web framework |
| Supabase | Database and auth |
| Vercel | Deployment |
| Linear | Project management |

## Brand voice

- Confident, direct, no fluff. Lead with empowerment, not fear.
- Practical over theoretical. Slightly provocative.
- **Never use em dashes.** Use commas, periods, or restructure instead.
- Keep formatting minimal. Don't over-use bold, headers, or bullet points.
- All technical instructions assume **macOS only**.

## Key decisions

- HTTPS for cloning (not SSH)
- Claude Code billing is covered by Claude Pro ($20/month), no separate API billing
- No Discord for now
- Participants create their own project repo and add this repo as upstream (no standalone clone of course repo)
- Curated project briefs live in the repo only, no separate template repos with starter code

## The Product Engineer Cycle (core methodology)

1. Gather Context → 2. Write Request Document → 3. Write Technical Spec → 4. Write Implementation Plan → 5. Build with AI → 6. Review → 7. Deploy → 8. Iterate
