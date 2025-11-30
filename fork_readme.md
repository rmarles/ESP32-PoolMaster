# Fork Workflow – Keeping Your Fork Up-to-Date

This is a quick reference for syncing your fork of **ESP32-PoolMaster** with the original repository.

---

## 1️⃣ Add the original repo as upstream (only once)

```bash
git remote add upstream https://github.com/Gixy31/ESP32-PoolMaster.git
git remote -v
```

- `origin` → your fork
- `upstream` → original repository

---

## 2️⃣ Fetch updates from upstream

```bash
git fetch upstream
```

---

## 3️⃣ Merge updates into your local main branch

```bash
git checkout main
git merge upstream/main
```

- Resolve conflicts if any appear.

---

## 4️⃣ Push updates to your fork (optional but recommended)

```bash
git push origin main
```

---

## 5️⃣ Work on customizations

- Create a feature branch:

```bash
git checkout -b my-feature
```

- Make changes, commit, and push:

```bash
git add .
git commit -m "My custom changes"
git push origin my-feature
```

---

✅ **Tip:** Always merge `upstream/main` into your local `main` **before** starting a new feature branch. This ensures your branch is based on the latest code.

