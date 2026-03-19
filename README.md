Here’s a **clean, professional GitHub README.md** for your **Git Merge Lab** 👇 (ready to copy-paste)

---

# 🧪 Git Merge Lab (Hands-on Demo)

A complete hands-on lab to understand **Git branching and merging**, including:

* Fast-forward merge
* 3-way merge
* Merge conflicts and resolution

---

## 🎯 Objective

By the end of this lab, you will be able to:

* Create and manage branches
* Perform different types of merges
* Understand Git history
* Resolve merge conflicts confidently

---

## 🛠️ Prerequisites

* Git installed (`git --version`)
* Basic knowledge of Git commands
* Terminal / Command Line access

---

## 🚀 Lab Setup

```bash
# Create project directory
mkdir git-merge-lab
cd git-merge-lab

# Initialize repository
git init

# Configure Git (if not already)
git config --global user.name "Your Name"
git config --global user.email "your@email.com"
```

---

## 🟢 Step 1: Initial Commit

```bash
echo "Hello World" > app.txt
git add app.txt
git commit -m "Initial commit"
```

---

## 🟢 Step 2: Create Feature Branch

```bash
git checkout -b feature
```

---

## 🟢 Step 3: Work on Feature Branch

```bash
echo "Feature line added" >> app.txt
git add app.txt
git commit -m "Added feature line"
```

---

## 🟢 Step 4: Fast-Forward Merge

```bash
git checkout main
git merge feature
```

✅ **Result:** Fast-forward merge (no merge commit created)

---

## 🟡 Step 5: Create Branch Divergence

```bash
git checkout -b bugfix
echo "Bugfix line" >> app.txt
git commit -am "Bug fix added"

git checkout main
echo "Main update" >> app.txt
git commit -am "Main updated"
```

---

## 🟡 Step 6: Perform 3-Way Merge

```bash
git merge bugfix
```

✅ **Result:** Merge commit created

---

## 🔴 Step 7: Create Merge Conflict

```bash
git checkout -b conflict-branch
echo "Conflict from branch" > app.txt
git commit -am "Conflict change in branch"

git checkout main
echo "Conflict from main" > app.txt
git commit -am "Conflict change in main"
```

---

## 🔴 Step 8: Trigger Conflict

```bash
git merge conflict-branch
```

❌ **Result:** Merge conflict occurs

---

## 🔴 Step 9: Resolve Conflict

Open `app.txt` and fix:

```txt
<<<<<<< HEAD
Conflict from main
=======
Conflict from branch
>>>>>>> conflict-branch
```

👉 Replace with:

```txt
Conflict resolved version
```

Then run:

```bash
git add app.txt
git commit -m "Resolved merge conflict"
```

---

## 📊 Visualize Git History

```bash
git log --oneline --graph --all
```

---

## 🧪 Useful Commands

```bash
git status
git branch
git diff
git merge --abort
```

---

## 🧠 Key Concepts

| Concept          | Description                           |
| ---------------- | ------------------------------------- |
| Fast-forward     | Branch moves forward, no merge commit |
| 3-way merge      | Creates a merge commit                |
| Merge conflict   | Happens when same lines are edited    |
| Conflict markers | `<<<<<<<`, `=======`, `>>>>>>>`       |

---

## 🧑‍💻 Real-World Use Case

* Developers work on **feature branches**
* Code is merged into **main or dev branch**
* Conflicts are resolved during collaboration

---

---

## 📌 Author

**Sagar**
Linux | AWS | DevOps 🚀

---

## 📜 License

This project is for educational purposes.

---
