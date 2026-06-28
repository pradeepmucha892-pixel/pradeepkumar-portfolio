# 🚀 GitHub Pages Deployment Guide — Step by Step

Your portfolio site is ready and committed to a local Git repository. Follow these exact steps to deploy it on **GitHub Pages** for free forever.

---

## Step 1: Create a GitHub Repository

1. Go to [github.com](https://github.com) and **sign in** (or sign up for free)
2. Click the **+** button in the top right → **New repository**
3. **Repository name:** `pradeepkumar-portfolio` (or any name you want)
4. **Keep it Public** (required for free GitHub Pages)
5. Do NOT add a README, .gitignore, or license — your files are already ready
6. Click **Create repository**

---

## Step 2: Connect Your Local Repo to GitHub

Copy these commands from your GitHub repo page (they'll show there), or just run these in **Git Bash** from your workspace folder:

```bash
cd /c/Users/prade/Documents/kimi/workspace
git remote add origin https://github.com/YOUR_USERNAME/pradeepkumar-portfolio.git
git branch -M main
git push -u origin main
```

**Replace `YOUR_USERNAME`** with your actual GitHub username.

When prompted, enter your **GitHub Personal Access Token** (not your password). If you don't have one:

1. Go to GitHub → **Settings → Developer settings → Personal access tokens → Tokens (classic)**
2. Click **Generate new token (classic)**
3. Give it a name like `portfolio-deploy`
4. Select scope: **repo** (full control of private repositories)
5. Click **Generate** and copy the token
6. Use that token as the password when pushing

> **Windows users:** If you use the GitHub Desktop app, you can simply drag the folder into it and push instead of using command line.

---

## Step 3: Enable GitHub Pages

1. Go to your repo on GitHub: `github.com/YOUR_USERNAME/pradeepkumar-portfolio`
2. Click **Settings** tab (top right of the repo)
3. In the left sidebar, click **Pages** (under "Code and automation")
4. Under **Source**, select **Deploy from a branch**
5. Under **Branch**, select `main` and folder `/ (root)`
6. Click **Save**

---

## Step 4: Wait & Access Your Site

- GitHub Pages will build your site (takes **1-3 minutes**)
- You'll see a green success message with a URL like:

```
https://yourusername.github.io/pradeepkumar-portfolio
```

Click that link — your portfolio is live! 🎉

> **Note:** It may take up to 5 minutes the first time. Refresh if it doesn't show immediately.

---

## Your Folder Structure on GitHub

```
pradeepkumar-portfolio/
├── index.html          ← Main entry point
├── pradeep-portfolio.html
├── README.md
├── .gitignore
└── images/
    └── pradeep.jpg     ← Your profile photo
```

---

## Updating Your Site Later

Whenever you want to change something (bio, new project, new photo):

1. Edit `index.html` or replace `images/pradeep.jpg`
2. Run these commands in Git Bash from your workspace folder:

```bash
cd /c/Users/prade/Documents/kimi/workspace
git add -A
git commit -m "Updated portfolio"
git push origin main
```

GitHub Pages will **automatically rebuild** your site within 1-2 minutes.

---

## Custom Domain (Optional — Free Later)

If you want a custom domain like `pradeepkumar.com`:

1. Buy a domain from Namecheap, GoDaddy, or Cloudflare (usually $8-15/year)
2. Go to your repo → **Settings → Pages**
3. Under **Custom domain**, enter your domain and click **Save**
4. Add DNS records at your domain registrar pointing to GitHub Pages
5. GitHub will provide an SSL certificate automatically

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| Site shows 404 | Wait 3-5 minutes. Make sure `index.html` is at the root of the repo, not in a subfolder. |
| Images not loading | Check that `images/pradeep.jpg` is in the repo and paths in HTML use `./images/` |
| Push fails | Make sure you're using a **Personal Access Token**, not your GitHub password |
| Site looks wrong | Open the browser's Developer Tools (F12 → Console) and check for errors |

---

## Files Already Prepared in Your Workspace

Location: `C:\Users\prade\Documents\kimi\workspace`

- `index.html` — Your portfolio (open to preview locally)
- `images/pradeep.jpg` — Your optimized photo (92 KB)
- `.gitignore` — Ignores cache files
- `README.md` — General info
- `GITHUB_PAGES_DEPLOY.md` — This guide

**Just follow the 4 steps above and your site will be live!**

---

*Built for Pradeep Kumar — Invoke emotions through edits.*
