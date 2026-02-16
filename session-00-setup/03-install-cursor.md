# Step 3: Install Cursor

Cursor is our **highly recommended** code editor. It's built on VS Code with AI features deeply integrated — code completion, inline chat, and agent mode. We'll use it throughout the course.

> **Not required.** If you strongly prefer VS Code, that works too. But the course materials will reference Cursor.

## Installation

1. Go to [cursor.com](https://cursor.com)
2. Download the macOS version
3. Move Cursor to your Applications folder
4. Open Cursor

## First launch

When you open Cursor for the first time:

1. **Import VS Code settings** — If you already use VS Code, Cursor will offer to import your extensions and settings. Accept this.
2. **Sign in** — Create a Cursor account or sign in. The free tier is sufficient for this course.
3. **Enable the shell command** — Open the command palette (`Cmd + Shift + P`) and search for `Shell Command: Install 'cursor' command in PATH`. This lets you open Cursor from the terminal:
   ```bash
   cursor .
   ```

## Why Cursor?

- **Fallback for Claude Code limits** — When Claude Code hits its usage limits (it happens), Cursor's built-in AI features keep you productive.
- **Agent Review** — We'll use Cursor to review AI-generated code, which is a key skill in this course.
- **Familiar** — If you know VS Code, you already know Cursor. Same keybindings, same extensions, same everything.

## Verify it works

```bash
cursor --version
```

You should see a version number. You can also test opening a folder:

```bash
cursor /path/to/any/folder
```

---

Next: [Step 4: Terminal Basics](04-terminal-basics.md)
