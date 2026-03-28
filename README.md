# Becoming Industry-Ready with GitHub

**GDGoC LAUTECH — Frontend Convo | Session 1 | 28th March 2026**  
**Speaker: Emmanuel | 6:10 PM – 6:55 PM**

---

## Table of Contents

1. [Git vs GitHub](#1-git-vs-github)
2. [4 Core Concepts](#2-4-core-concepts)
3. [Why GitHub Matters](#3-why-github-matters)
4. [Connecting to VS Code](#4-connecting-to-vs-code)
5. [Good vs Bad Commits](#5-good-vs-bad-commits)
6. [Write a README](#6-write-a-readme)
7. [Use Branches](#7-use-branches)
8. [GitHub as Your Portfolio](#8-github-as-your-portfolio)
9. [What Makes a Project Stand Out](#9-what-makes-a-project-stand-out)
10. [The Industry Workflow](#10-the-industry-workflow)
11. [Mistakes to Avoid](#11-mistakes-to-avoid)
12. [Commands Cheat Sheet](#12-commands-cheat-sheet)
13. [The Big Takeaway](#13-the-big-takeaway)
14. [YouTube Resources](#14-youtube-resources)

---

## 1. Git vs GitHub

- **Git** — tracks changes on your computer, works offline
- **GitHub** — website that hosts your code online
- Git is the engine. GitHub is the road.

---

## 2. 4 Core Concepts

| Concept | What it means |
|---|---|
| **Repository** | Smart folder that remembers everything |
| **Commit** | Saved snapshot of your work with a message |
| **Branch** | Safe copy to work in without breaking main |
| **Push / Pull** | Push sends up to GitHub. Pull brings down. |

---

## 3. Why GitHub Matters

- Every company uses it — it is not optional
- Full project history, always
- Cloud backup — laptop dies, your code is safe
- Your GitHub profile = your live CV
- React, VS Code, Linux — all built on GitHub

---

## 4. Connecting to VS Code

1. Install Git from [git-scm.com](https://git-scm.com)
2. Set your identity in the terminal:
```bash
git config --global user.name "Your Name"
git config --global user.email "you@email.com"
```
3. Sign in via the **Accounts icon** in the bottom-left of VS Code
4. Clone a repo with `Ctrl+Shift+P` → **Git: Clone**
5. Use the **Source Control panel** to stage, commit and push

> **Tip:** Install the **GitHub Pull Requests and Issues** extension to manage PRs without leaving VS Code.

---

## 5. Good vs Bad Commits

| Bad | Good |
|---|---|
| `fixed stuff` | `fix: resolve navbar collapse on mobile` |
| `update` | `feat: add dark mode toggle to settings` |
| `wip` | `refactor: extract Button component` |
| `changes` | `style: reformat CSS to follow BEM naming` |

**Format:** `type: short description`  
**Types:** `feat` `fix` `style` `refactor` `docs` `chore`

---

## 6. Write a README

Every project needs a `README.md` that covers:

- What the project does *(one sentence)*
- How to install and run it *(exact commands)*
- Screenshots or a live demo link
- Technologies used

> No README = recruiter moves on.

---

## 7. Use Branches

- Never work on `main` directly
- One branch per feature or fix
- Name it clearly: `feature/navbar` or `fix/login-redirect`

```bash
git checkout -b feature/navbar-redesign
# make your changes
git push origin feature/navbar-redesign
# then open a Pull Request on GitHub
```

> Main stays clean and always working.

---

## 8. GitHub as Your Portfolio

Recruiters look at:

- **Contribution graph** — are you coding consistently?
- **Pinned repos** — your 6 best, most complete projects
- **README quality** — does the project make sense at a glance?
- **Profile README** — your personal homepage on GitHub

---

## 9. What Makes a Project Stand Out

- Solves a real problem, even a small one
- Has a live demo link *(Netlify / Vercel / GitHub Pages)*
- Has screenshots in the README
- Clean, readable commit history
- Built with tech the industry is currently hiring for

---

## 10. The Industry Workflow

```
1. Create an issue        → describe the feature or bug
2. Branch off from main   → git checkout -b fix/issue-name
3. Small focused commits  → one thing per commit
4. Open a Pull Request    → describe what changed and why
5. Code review            → teammate reviews and approves
6. Merge into main        → main is always deployable
```

---

## 11. Mistakes to Avoid

- Never commit API keys or passwords → use `.gitignore`
- Merge conflicts are **normal** — resolve them in VS Code
- Never `git push --force` on a shared branch
- Never commit directly to `main`
- Set up `.gitignore` before your very first commit

**Common `.gitignore` entries:**
```
node_modules/
.env
.DS_Store
dist/
build/
```

---

## 12. Commands Cheat Sheet

```bash
# Setup
git config --global user.name "Your Name"
git config --global user.email "you@email.com"

# Start a project
git clone https://github.com/username/repo.git

# Daily workflow
git status                      # see what changed
git add .                       # stage all changes
git commit -m "your message"    # save a snapshot
git push origin main            # send to GitHub
git pull origin main            # get latest from GitHub

# Branches
git checkout -b feature/name    # create and switch to branch
git checkout main               # switch back to main
git branch                      # list all branches
git merge feature/name          # merge branch into current
git branch -d feature/name      # delete branch after merge

# Useful extras
git log --oneline               # see commit history
git diff                        # see unstaged changes
git restore filename.js         # undo changes to a file
git stash                       # save work temporarily
git stash pop                   # bring stashed work back
```

---

## 13. The Big Takeaway

> **GitHub is not just a storage tool. It is a communication tool.**
>
> Clear commits + clean branches + good READMEs = a developer people trust on day one.

---

## 14. YouTube Resources

| Slide | Channel | Video | Link |
|---|---|---|---|
| Git vs GitHub | freeCodeCamp | Git and GitHub for Beginners — Crash Course | [Watch](https://www.youtube.com/watch?v=RGOj5yH7evk) |
| Core Concepts | The Net Ninja | Git Branches Tutorial | [Watch](https://www.youtube.com/watch?v=e2IbNHi4uCI) |
| Why It Matters | Traversy Media | GitHub Tutorial For Beginners | [Watch](https://www.youtube.com/watch?v=SWYqp7iY_Tc) |
| VS Code Setup | Programming with Mosh | Git Tutorial for Beginners | [Watch](https://www.youtube.com/watch?v=8JJ101D3knE) |
| VS Code Setup | The Net Ninja | Git & GitHub in VS Code | [Watch](https://www.youtube.com/watch?v=3RjQznt-8kE) |
| Commit Messages | Fireship | How to Write Better Git Commit Messages | [Watch](https://www.youtube.com/watch?v=Hlp-9cdImSM) |
| README | freeCodeCamp | How to Write a Good README File | [Watch](https://www.youtube.com/watch?v=l1DE7L-4eKQ) |
| Branches & PRs | Fireship | GitHub Pull Requests in 100 Seconds | [Watch](https://www.youtube.com/watch?v=8lGpZkjnkt4) |
| Portfolio | Web Dev Simplified | Make an Impressive GitHub Profile | [Watch](https://www.youtube.com/watch?v=KhGWbt1dAKQ) |
| Projects | ForrestKnight | How to Build a Developer Portfolio | [Watch](https://www.youtube.com/watch?v=G-EGDH50hGE) |
| Industry Workflow | GitHub Official | GitHub Flow Explained | [Watch](https://www.youtube.com/watch?v=PBI2Rz-ZOxU) |
| Mistakes | freeCodeCamp | Git for Professionals | [Watch](https://www.youtube.com/watch?v=Uszj_k0DGsg) |
| Mistakes | The Net Ninja | How to Resolve Merge Conflicts | [Watch](https://www.youtube.com/watch?v=JtIX3HJKwfo) |
| Commands | Fireship | 13 Advanced Git Tips | [Watch](https://www.youtube.com/watch?v=ecK3EnyGD8o) |
| Big Takeaway | Traversy Media | Git and GitHub Practical Guide | [Watch](https://www.youtube.com/watch?v=HkdAHXoRtos) |

---

*GDGoC LAUTECH · Frontend Convo · Session 1 · Emmanuel · 28th March 2026*
