# Step 2: Install Cursor

Cursor is our **highly recommended** code editor. It's built on VS Code with AI features deeply integrated, including code completion, inline chat, and agent mode. We'll use it throughout the course.

> **Not required.** If you strongly prefer VS Code, that works too. But the course materials will reference Cursor.

## Why install Cursor first?

Cursor has a built-in terminal. If you've never used a terminal app before, Cursor gives you everything in one window: your code editor and a terminal side by side. You'll use this terminal in the next step to install Claude Code.

## Installation

1. Go to [cursor.com](https://cursor.com)
2. Download the macOS version
3. Move Cursor to your Applications folder
4. Open Cursor

## First launch

When you open Cursor for the first time:

1. **Import VS Code settings** — If you already use VS Code, Cursor will offer to import your extensions and settings. Accept this.
2. **Sign in** — Create a Cursor account or sign in. The free tier is sufficient for this course.
3. **Open the built-in terminal** — Press `` Ctrl + ` `` (backtick) to toggle the terminal panel at the bottom of the window. This is where you'll run commands for the rest of the setup.
4. **Enable the shell command** — Open the command palette (`Cmd + Shift + P`) and search for `Shell Command: Install 'cursor' command in PATH`. This lets you open Cursor from the terminal:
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

Next: [Step 3: Install Claude Code](03-install-claude-code.md)
