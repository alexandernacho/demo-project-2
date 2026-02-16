# Session 00: Master To-Do List (Final)

**Goal:** Send the Session 00 onboarding email to Cohort 1 participants with everything they need to be ready for Week 1 (Feb 23).

**Deadline for email:** Feb 16, 2026

---

## Decisions (all resolved)

| Decision | Answer |
|----------|--------|
| Discord | Skip for now |
| GitHub access model | Private course repo, participants get read-only access. They add it as upstream remote and `git pull` weekly. Their own repo is where they build. |
| Curated project templates | Detailed briefs in the main repo, no separate template repos |
| Claude Code billing | Covered by Claude Pro ($20/month), no separate API billing |
| Course delivery | GitHub repo + email for materials, ProductCoder dashboard for videos |
| Code editor | Cursor highly recommended (fallback for Claude Code limits, used for Agent Review). VS Code as alternative. |
| Personal project repo | Created during Session 00 setup as part of git basics |
| SSH vs HTTPS | HTTPS for cloning (simpler for beginners), SSH optional/advanced |
| Platform | macOS focused guides only |

---

## The participant's setup journey

This is the experience from the participant's perspective. Each step maps to a file in the repo.

```
Step 1: Create all required accounts
       (01-accounts-checklist.md)
           ↓
Step 2: Install Claude Code via terminal
       (02-install-claude-code.md)
           ↓
Step 3: Install Cursor (highly recommended)
       (03-install-cursor.md)
           ↓
Step 4: Learn terminal basics for macOS
       (04-terminal-basics.md)
           ↓
Step 5: Learn git + clone course repo as upstream + create personal project repo
       (05-git-setup.md)
           ↓
Step 6: Run verification checks to confirm everything works
       (06-verify-setup.md)
           ↓
Step 7: Complete the "What Will You Build?" pre-work on productcoder.ai
       (session-00-prework/what-will-you-build.md)
```

---

## Repo structure

```
productcoder-cohort-1/
├── README.md                              # Welcome, how this repo works, start here
├── session-00-setup/
│   ├── 01-accounts-checklist.md           # All accounts + links + cost overview
│   ├── 02-install-claude-code.md          # Claude Code installation (points to Anthropic docs + tips)
│   ├── 03-install-cursor.md               # Cursor installation (highly recommended, not required)
│   ├── 04-terminal-basics.md              # Essential terminal commands for macOS
│   ├── 05-git-setup.md                    # Git basics + course repo as upstream + personal repo creation
│   └── 06-verify-setup.md                 # "Run these commands to confirm everything works"
├── session-00-prework/
│   ├── what-will-you-build.md             # Points to the worksheet on productcoder.ai
│   └── project-ideas/                     # Curated project briefs for those without an idea
│       ├── 01-kanban-board.md
│       ├── 02-request-doc-agent.md
│       └── 03-community-platform.md
├── resources/
│   ├── example-claude-md/                 # Curated CLAUDE.md examples with annotations
│   ├── example-skill-md/                  # Curated SKILL.md examples with annotations
│   └── recommended-reading.md             # Articles, videos, background material
├── week-1/                                # Pushed before Week 1 starts
├── week-2/                                # Pushed before Week 2 starts
└── week-3/                                # Pushed before Week 3 starts
```

---

## Priority 1: Must have for tomorrow's email

### A. Create the GitHub repo

- [ ] Create `productcoder-cohort-1` as a private repo under your GitHub account
- [ ] Push the folder structure above (empty week folders with a placeholder README each)
- [ ] Add all 10 participants as collaborators with read-only access
- [ ] Test: have someone (or a second GitHub account) verify they can clone via HTTPS

### B. Write the repo content

These are the files that need to exist when participants first clone:

- [ ] **README.md** -- Polished welcome, "start here" navigation, explains the upstream workflow, sets expectations
- [ ] **01-accounts-checklist.md** -- Table of all accounts, links, cost, what each is used for
- [ ] **02-install-claude-code.md** -- Points to Anthropic docs, adds macOS-specific tips, explains that Claude Pro covers usage
- [ ] **03-install-cursor.md** -- Download link, why it's recommended, basic first-launch walkthrough
- [ ] **04-terminal-basics.md** -- Opening Terminal on macOS, navigating folders (cd, ls, pwd), creating folders (mkdir), essential commands they'll use daily
- [ ] **05-git-setup.md** -- Adapted from AI Maker Space pattern:
  1. Install git (likely already on macOS, verify with `git --version`)
  2. Configure git (name, email)
  3. Clone the course repo via HTTPS
  4. Create their own empty GitHub repo (their project repo)
  5. Clone their project repo locally
  6. Add the course repo as upstream remote
  7. Verify with `git remote -v`
  8. First `git pull upstream main`
  9. First `git push origin main`
- [ ] **06-verify-setup.md** -- Checklist of commands to run:
  - `git --version`
  - `claude --version` (Claude Code)
  - `cursor --version` (if installed)
  - `node --version` (needed for Claude Code)
  - Verify `git remote -v` shows both origin and upstream
  - Verify they can open their project repo in Cursor
- [ ] **what-will-you-build.md** -- Points to the website form (or placeholder text if form isn't ready yet: "Coming before Week 1")

### C. Write and send the onboarding email

- [ ] Draft the email with:
  - Welcome to Cohort 1 (you're one of 10, this is special)
  - Start date: Feb 23 (Wednesday live sessions at 7:00 PM CET)
  - What to do now:
    1. Accept the GitHub repo invite (link)
    2. Follow the setup guides in session-00-setup/ (budget 2-3 hours)
    3. Complete the "What Will You Build?" pre-work before Week 1
  - Link to ProductCoder dashboard (for future video content)
  - What to expect: async content drops weekly, you pull from the repo
  - Encouragement: "You're about to build something real"
- [ ] Send to current participants
- [ ] Save as template for future signups

---

## Priority 2: Must have before Week 1 (Feb 23)

### D. "What Will You Build?" worksheet on productcoder.ai

**This is a dependency.** Participants need to complete this before Week 1 so they arrive with a scoped project idea.

- [ ] Design the form questions:
  - What problem are you solving? / Who is this for?
  - Describe the simplest version that proves the idea works (Phase 1)
  - What does "done" look like after 3 weeks?
  - What features would you add after Week 3? (Phase 2+)
  - Any technical requirements you already know about? (auth, database, external APIs)
- [ ] Build the form/page on productcoder.ai
- [ ] Test end-to-end
- [ ] Update what-will-you-build.md in the repo with the actual link

### E. Curated project briefs (3)

For participants who don't have their own idea:

1. **Kanban board (Trello clone)**
   - [ ] Write brief: what it is, Phase 1 scope (single board, drag-and-drop cards, columns), Phase 2+ ideas (multiple boards, user auth, team sharing), tech stack notes
   
2. **Request Document AI agent**
   - [ ] Write brief: conversational agent that walks you through questions to generate a Request.md, Phase 1 (basic Q&A flow, markdown output), Phase 2+ (iterative refinement, multiple doc types)

3. **Community platform (Mighty Networks clone)**
   - [ ] Write brief: reference build exists, Phase 1 scope, Phase 2+ ideas

### F. Resources folder

- [ ] Collect and clean up 2-3 CLAUDE.md examples from your projects
- [ ] Collect and clean up 2-3 SKILL.md examples
- [ ] Write recommended-reading.md (5-10 links)

---

## Priority 3: Nice to have / iterate after launch

### G. Video infrastructure
- [ ] Create YouTube channel or playlist for unlisted course videos
- [ ] Naming convention for videos
- [ ] Verify dashboard can embed/link unlisted YouTube videos

### H. ProductCoder dashboard
- [ ] Verify dashboard works for video delivery
- [ ] Add Session 00 landing page / content section
- [ ] Light testing before Week 1

---

## Summary: what to tackle and in what order

### Today (for tomorrow's email):
1. Create the GitHub repo + folder structure
2. Write README.md
3. Write setup guides (01 through 06)
4. Write what-will-you-build.md (can be placeholder)
5. Draft and send the onboarding email

### This week (before Feb 23):
6. Build the "What Will You Build?" form on productcoder.ai
7. Write the 3 curated project briefs
8. Populate the resources folder (CLAUDE.md, SKILL.md examples, reading list)

### After Week 1 starts:
9. Video infrastructure
10. Dashboard polish