Set-Content Troubleshooting-and-Learnings.md "# Troubleshooting & Learnings

# ❌ Mistakes I Made
- Wrong agent loop structure
- Poor memory design
---
# 🧠 How I Fixed Them
- Better state handling"
- How I moved from prompts → tools → agents
---
# 📘 GitHub Wiki Maintenance Cheat Sheet  
_For `google_5day_agent_intensive.wiki` — all commands are **ONE-LINE ONLY**_

A clean, reliable workflow to manage your GitHub Wiki locally without getting stuck in merge conflicts, detached HEAD, or push rejections.

---

### ✅ 1. Start Every Session by Syncing the Wiki

Always pull the latest wiki changes before editing:

- Command: `git pull`

---

### ✍️ 2. Make Local Updates

- Create or edit any `.md` files directly in your wiki folder.  
- Use VS Code or any Markdown editor.

---

## 🚀 3. Commit & Push Changes (Standard Workflow)

- Command: `git add .; git commit -m "Update wiki"; git push`

---

### 🟦 4. If Push Is Rejected (non-fast-forward)

This happens when the wiki was edited through the GitHub UI.

- Fix: `git pull --rebase; git push`

---

### 🟧 5. If Rebase Causes a Merge Conflict

Abort everything cleanly and safely:

- Command: `git merge --abort 2>$null; git rebase --abort 2>$null; git reset --hard origin/master`

Then reapply your edits and push:

- Command: `git add .; git commit -m "Retry wiki update"; git push`

---

### 🟥 6. If You Get Stuck in Detached HEAD

Reconnect to the real branch:

- Command: `git checkout master`

---

### 🧹 7. Soft Reset (Safe, Keeps Your Files)

Realigns Git history while preserving your modified files:

- Command: `git fetch origin; git reset --soft origin/master`

Then commit & push:

- Command: `git add .; git commit -m "Resync wiki"; git push`

---

### 🔄 8. Hard Reset (Last Resort)

⚠️ This discards uncommitted local changes. Use only if the repo is badly broken locally.

- Command: `git reset --hard origin/master`

---

### 📄 9. Create a New Wiki Page

- Command: `ni NewPageName.md -ItemType File`

---

### 🏷 10. Rename an Existing Wiki Page

- Command: `git mv OldName.md NewName.md`

---

### 🔍 11. Quick Repo Status Check

- Command: `git status; git branch -vv`

---

### 🧭 12. Minimal Safe Local → Wiki Workflow

1. Pull latest: `git pull`  
2. Edit wiki files locally  
3. Commit & push: `git add .; git commit -m "Update wiki"; git push`

---

### 🌟 Best Practice: Zero-Conflict Workflow

Run this **before** editing any wiki file:

- Command: `git pull --rebase`

This prevents most wiki push issues.

---



