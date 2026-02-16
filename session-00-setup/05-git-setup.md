# Step 5: Git Setup

Git is how we manage code. In this guide, you'll install git, create your own project repo, and connect it to the course repo using the upstream workflow.

## 1. Install git

Git comes pre-installed on most Macs. Check:

```bash
git --version
```

If it prompts you to install Xcode Command Line Tools, follow the prompt. Otherwise, you're good.

## 2. Configure git

Tell git who you are (use the same email as your GitHub account):

```bash
git config --global user.name "Your Name"
git config --global user.email "your-email@example.com"
```

Verify:
```bash
git config --global --list
```

## 3. Create your own project repo on GitHub

This is where **your** project will live, the thing you'll build over the next 3 weeks.

1. Go to [github.com/new](https://github.com/new)
2. Name it something descriptive (e.g., `my-kanban-app`, `request-doc-agent`)
3. Set it to **Public** or **Private**, your choice (start with private for security reasons)
4. Check **"Add a README file"**
5. Click **Create repository**

## 4. Clone your project repo locally

Navigate to wherever you want to keep your project, then clone it:

```bash
cd /path/to/your/folder (for example ~/documents/code/)
git clone https://github.com/YOUR-USERNAME/YOUR-PROJECT-NAME.git
cd YOUR-PROJECT-NAME
```

> If you're not sure where to put it, `~/Documents/code/Projects` is a solid default (see Step 4 for creating this folder).

## 5. Add the course repo as an upstream remote

This connects your project repo to the course repo so you can pull new content each week:

```bash
git remote add upstream https://github.com/alexandernacho/productcoder-cohort-1.git
```

## 6. Verify your remotes

```bash
git remote -v
```

You should see something like:

```
origin    https://github.com/YOUR-USERNAME/YOUR-PROJECT-NAME.git (fetch)
origin    https://github.com/YOUR-USERNAME/YOUR-PROJECT-NAME.git (push)
upstream  https://github.com/alexandernacho/productcoder-cohort-1.git (fetch)
upstream  https://github.com/alexandernacho/productcoder-cohort-1.git (push)
```

- **origin** = your project repo (you push here)
- **upstream** = the course repo (you pull from here)

## 7. Pull course content

```bash
git pull upstream main --allow-unrelated-histories
```

> The `--allow-unrelated-histories` flag is needed the first time because the two repos have separate histories.

## 8. Push to your repo

```bash
git push origin main
```

This pushes the course content to your project repo. From now on, your workflow is:

```bash
git pull upstream main    # Get new course content (weekly)
git push origin main      # Push your work to your repo
```

## Git basics cheat sheet

| Command | What it does |
|---------|-------------|
| `git status` | See what's changed |
| `git add .` | Stage all changes |
| `git commit -m "message"` | Save a snapshot |
| `git push` | Push to GitHub |
| `git pull upstream main` | Get latest course content |
| `git log --oneline` | View commit history |

---

Next: [Step 6: Verify Setup](06-verify-setup.md)
