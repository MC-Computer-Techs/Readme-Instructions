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

## 🔑 Get Your Script ID

1. Open your Apps Script project in the online editor  
2. Go to **Project Settings**  
3. Copy the **Script ID**

---

## 📥 Clone the Existing Apps Script Project Locally

```
clasp clone <SCRIPT_ID>
```

---

## 🔧 Configure Git



Initialize Git inside the cloned project:

```
git init
```
Set your Git identity:

```
git config user.name "Your GitHub USERNAME"
git config user.email "Your GitHub email"
```
```
git add .
git commit -m "Initial import of Apps Script project"
```

---

## 🌐 Push to GitHub

1. Create a repository (REPO) on GitHub
2. Add the remote and push:

```
git remote add origin https://github.com/USERNAME/REPO.git
git branch -M main
git push -u origin main
```

If you get an error like "remote: repository not found,"
ensure you are logged into the correct github account 
on your editor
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

