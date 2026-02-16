# Step 3: Install Claude Code

Claude Code is a command-line AI assistant that lives in your terminal. It can read your codebase, write code, run commands, and help you build software.

## Prerequisites

- **Node.js 18+** — Claude Code requires Node.js. Check if you have it:
  ```bash
  node --version
  ```
  If you don't have it or it's below v18, install it from [nodejs.org](https://nodejs.org) (LTS version recommended).

- **Claude Pro subscription** — You should have this from Step 1.

## Installation

Open a terminal and install Claude Code globally via npm. If you don't have a separate terminal app, use the built-in terminal inside Cursor (press `` Ctrl + ` ``).

```bash
npm install -g @anthropic-ai/claude-code
```

For the full official installation guide, see: [Anthropic's Claude Code documentation](https://docs.anthropic.com/en/docs/claude-code/overview)

## First launch

1. Open your terminal (or Cursor's built-in terminal)
2. Navigate to any folder
3. Run:
   ```bash
   claude
   ```
4. On first launch, it will ask you to authenticate. Follow the prompts to connect your Claude Pro account.

## macOS tips

- If you get a **permission error** during install, try:
  ```bash
  sudo npm install -g @anthropic-ai/claude-code
  ```
- If `npm` is not found, make sure Node.js is installed and your terminal is restarted.

## Verify it works

```bash
claude --version
```

You should see a version number printed. If so, you're good.

## Good to know

- **Claude Pro covers usage.** No separate API key or billing needed.
- Claude Code can read and modify files in your current directory, so always launch it from your project folder.
- Type `/help` inside Claude Code to see available commands.

---

Next: [Step 4: Terminal Basics](04-terminal-basics.md)
