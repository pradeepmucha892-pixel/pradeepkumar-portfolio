# Pradeep Kumar — Storytelling Portfolio

A cinematic portfolio website for Pradeep Kumar, Video Editor · Motion Designer · Storyteller.

## 📁 File Structure

```
portfolio/
├── index.html          ← Main page (open this to preview locally)
└── images/
    └── pradeep.jpg     ← Your profile photo (already optimized for web)
```

## 🚀 How to Host This Website (Choose One)

### Option 1: Netlify (Easiest — 5 minutes)

1. Go to [netlify.com](https://netlify.com) and sign up (free)
2. From your dashboard, drag and drop this entire folder onto the upload area
3. Netlify will give you a free URL like `pradeep-kumar-portfolio.netlify.app`
4. You can also connect a custom domain later

### Option 2: GitHub Pages (Free Forever)

1. Go to [github.com](https://github.com) and create a new repository (e.g., `portfolio`)
2. Upload these files (`index.html` + `images/` folder) to the repo
3. Go to **Settings → Pages** and set source to `main` branch
4. Your site will be live at `https://yourusername.github.io/portfolio`

### Option 3: Vercel

1. Go to [vercel.com](https://vercel.com) and sign up (free)
2. Import your GitHub repo or drag & drop this folder
3. Vercel auto-deploys and gives you a free URL

## 🖼️ How to Replace Your Photo Later

If you want to update your profile photo:

1. Replace `images/pradeep.jpg` with your new photo (keep the same filename)
2. Re-upload the files to your hosting platform
3. Or use the same name and just overwrite the file

**Tip:** For best results, use a photo that's 600px wide and under 100KB. The site uses a dark cinematic theme, so photos with warm tones look best.

## 🎨 How to Customize Colors

Open `index.html` and look for the `:root` section at the top (around line 10). You can change:

```css
:root {
    --color-accent: #c41e3a;   ← Main red accent (change this hex code)
    --color-bg: #0a0a0a;       ← Background color
    --color-text: #e8e6e3;     ← Text color
}
```

## 📱 Preview Locally

Just double-click `index.html` to open it in your browser. No server needed.

## 📝 Content Updates

To edit text (your bio, skills, etc.), open `index.html` in any text editor and search for the text you want to change. All content is in plain HTML.

## ⚡ Performance

- Image optimized: 2.3MB → 92KB (90% smaller)
- Responsive design: works on mobile, tablet, and desktop
- All Instagram embeds are lazy-loaded
- Fonts loaded from Google CDN

---

**Built for Pradeep Kumar**
Invoke emotions through edits.
