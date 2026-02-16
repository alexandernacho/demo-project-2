# Step 6: Verify Your Setup

Run through this checklist to confirm everything is working. Open your terminal and run each command.

## Tool versions

```bash
git --version
```
Expected: `git version 2.x.x` (any recent version is fine)

```bash
node --version
```
Expected: `v18.x.x` or higher

```bash
claude --version
```
Expected: A version number (confirms Claude Code is installed)

```bash
cursor --version
```
Expected: A version number (skip if you're using VS Code instead)

## Git remotes

From inside your **project repo** folder:

```bash
cd ~/Documents/code/Projects/YOUR-PROJECT-NAME
git remote -v
```

Expected output:
```
origin    https://github.com/YOUR-USERNAME/YOUR-PROJECT-NAME.git (fetch)
origin    https://github.com/YOUR-USERNAME/YOUR-PROJECT-NAME.git (push)
upstream  https://github.com/alexandernacho/productcoder-cohort-1.git (fetch)
upstream  https://github.com/alexandernacho/productcoder-cohort-1.git (push)
```

## Open in Cursor

```bash
cursor ~/Documents/code/Projects/YOUR-PROJECT-NAME
```

Confirm that Cursor opens and you can see the project files.

## Claude Code

```bash
cd ~/Documents/code/Projects/YOUR-PROJECT-NAME
claude
```

Confirm that Claude Code launches and you can interact with it. Type `/help` to see available commands, then type `/exit` to quit.

## Checklist

- [ ] `git --version` works
- [ ] `node --version` shows v18+
- [ ] `claude --version` works
- [ ] `cursor --version` works (or VS Code confirmed)
- [ ] `git remote -v` shows both `origin` and `upstream`
- [ ] Can open project in Cursor
- [ ] Claude Code launches and responds

## All good?

If everything checks out, you're ready for the course. Move on to the pre-work:

**[What Will You Build?](../session-00-prework/what-will-you-build.md)**

## Something not working?

Don't spend more than 15 minutes stuck on any single issue. Reach out to Alexander with:
1. What you tried
2. The exact error message you see
3. A screenshot if possible
