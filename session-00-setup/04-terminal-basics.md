# Step 4: Terminal Basics for macOS

You'll use the terminal throughout this course — to run Claude Code, manage git, and work with your projects. This guide covers the essentials.

## Opening Terminal

- **Terminal.app** comes pre-installed on macOS. Find it in `Applications > Utilities > Terminal`, or press `Cmd + Space` and type "Terminal".
- **Cursor's integrated terminal** — Inside Cursor, press `` Ctrl + ` `` (backtick) to open the built-in terminal. This is usually the most convenient option.

## Essential commands

### Where am I?

```bash
pwd
```
**P**rint **W**orking **D**irectory — shows your current location in the file system.

### What's in this folder?

```bash
ls
```
Lists files and folders. Add `-la` for more detail:
```bash
ls -la
```

### Move to a folder

```bash
cd folder-name
```
**C**hange **D**irectory. Some shortcuts:
```bash
cd ~          # Go to your home folder
cd ..         # Go up one level
cd -          # Go back to the previous folder
```

### Create a folder

```bash
mkdir my-project
```
Creates a new folder. Use `-p` to create nested folders:
```bash
mkdir -p projects/my-app
```

### Clear the screen

```bash
clear
```
Or press `Cmd + K`.

## Navigating to your projects

A good practice is to keep all your coding projects in one folder. For example:

```bash
mkdir -p ~/Documents/code/Projects
cd ~/Documents/code/Projects
```

This is where you'll clone repos and create projects throughout the course.

## Tips

- **Tab completion** — Start typing a folder name and press `Tab` to auto-complete. Saves time and prevents typos.
- **Up arrow** — Press the up arrow to cycle through previous commands.
- **Cmd + C** — If a command is stuck or running too long, press `Ctrl + C` to cancel it.
- **Copy/paste** — In Terminal.app, use `Cmd + C` / `Cmd + V` as usual.

## Practice

Try this sequence to make sure you're comfortable:

```bash
pwd                              # Where am I?
cd ~/Documents                   # Go to Documents
mkdir -p code/Projects           # Create the projects folder
cd code/Projects                 # Move into it
pwd                              # Confirm: should end with /code/Projects
ls                               # See what's here
```

---

Next: [Step 5: Git Setup](05-git-setup.md)
