# Step 5: Git Setup

Git is how we manage code. In this guide, you'll install git, clone the course repo, create your own project repo, and connect them using the upstream workflow.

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

## 3. Clone the course repo

This is the repo with all course materials. You have read-only access.

```bash
cd ~/Documents/code/Projects
git clone https://github.com/alexandernacho/productcoder-cohort-1.git productcoder-course
```

> We clone it into a folder called `productcoder-course` to keep it separate from your project repo.

## 4. Create your own project repo on GitHub

This is where **your** project will live — the thing you'll build over the next 3 weeks.

1. Go to [github.com/new](https://github.com/new)
2. Name it something descriptive (e.g., `my-kanban-app`, `request-doc-agent`)
3. Set it to **Public** or **Private** — your choice
4. Check **"Add a README file"**
5. Click **Create repository**

## 5. Clone your project repo locally

```bash
cd ~/Documents/code/Projects
git clone https://github.com/YOUR-USERNAME/YOUR-PROJECT-NAME.git
cd YOUR-PROJECT-NAME
```

## 6. Add the course repo as an upstream remote

This connects your project repo to the course repo so you can pull new content:

```bash
git remote add upstream https://github.com/alexandernacho/productcoder-cohort-1.git
```

## 7. Verify your remotes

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

## 8. Pull course content

```bash
git pull upstream main --allow-unrelated-histories
```

> The `--allow-unrelated-histories` flag is needed the first time because the two repos have separate histories.

## 9. Push to your repo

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
