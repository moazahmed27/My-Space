# Uploading My-Space to GitHub

## Short description (paste in GitHub "Description" field)

**Java 8 + JavaFX desktop app:** Social network with posts, comments, DMs, group chats, communities, follow system, and Trie-based search. Uses Singleton, Factory, and file persistence.

---

## Steps (using GitHub website + Git)

### 1. Create the repository on GitHub

1. Go to **https://github.com** and sign in.
2. Click the **+** (top right) → **New repository**.
3. **Repository name:** `My-Space` (or `my-space`).
4. **Description:** paste the short description above.
5. Choose **Public**.
6. Do **not** check "Add a README", ".gitignore", or "License" (you already have these).
7. Click **Create repository**.

### 2. Push your project from your computer

Open **Command Prompt** or **PowerShell** in your project folder:

```bash
cd "D:\My Projects For GitHub\My-Space-main"

git init
git add .
git commit -m "Initial commit: My-Space JavaFX social network app"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/My-Space.git
git push -u origin main
```

Replace **YOUR_USERNAME** with your GitHub username. If your repo name is different, use that instead of `My-Space` in the URL.

### 3. Done

Refresh the repo page on GitHub. You should see `src`, `pom.xml`, `README.md`, and `.gitignore`. The `.gitignore` keeps `out/`, `target/`, `.idea/`, and `data/` from being uploaded.

---

**Note:** If Git asks for login, use a **Personal Access Token** (Settings → Developer settings → Personal access tokens) as the password, or sign in with GitHub CLI.
