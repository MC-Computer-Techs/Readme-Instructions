# Google Apps Script + Clasp + GitHub Workflow

This guide explains how to work locally with a Google Apps Script project using **clasp**, and how to version-control it with **Git** and **GitHub**.

---

## 🚀 Prerequisites

Make sure you have:

- **Node.js** installed  
- A **Google account**  
- A **GitHub account**

---

## 🛠️ Install Clasp

```
npm install -g @google/clasp
clasp login
If you already fixed clasp installation issues below, run: source ~/.bashrc
before clasp login
```

---

## Fixing Clasp Installation Issues

If you encounter issues installing **clasp**, try configuring a custom npm global directory:

```
mkdir ~/.npm-global
npm config set prefix '~/.npm-global'
echo 'export PATH=$HOME/.npm-global/bin:$PATH' >> ~/.bashrc
source ~/.bashrc
npm install -g @google/clasp
clasp login
```

## 🔧 Configure Git



Clone GitHub Repository:

```
git clone https://github.com/USERNAME/REPO.git
```

---


## 🔄 Syncing Changes

### Push local Apps Script changes to Google:

```
clasp push
```

### Pull changes from the online editor down to your local project:

```
clasp pull
```

---

## 🗂️ Git Versioning Workflow
Useful general information: [Git Feature Branch Workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/feature-branch-workflow)

### Save a new commit / version:

```
git status
git add ***individually files from git status***
git commit -am "Major update"
git push origin
```

### Create a branch:

```
git checkout -b branch_name
```

### Switch to a different version / branch and push it to Apps Script:

```
git checkout branch_name
clasp push
```

---

## 🚫 Create a `.claspignore` File

To prevent files from being uploaded to Apps Script, create a `.claspignore`:

```
README.md
# Add other files or directories to ignore
```

---

## ✅ You're Ready!

You now have a complete development workflow for Google Apps Script, Clasp, and GitHub.

