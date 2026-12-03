# Aimée Mendoza Sánchez — Copywriting Portfolio

Static portfolio (HTML + CSS, no build step) ready for GitHub Pages.

## Folder structure

```
portfolio/
├── index.html
├── style.css
├── README.md
└── images/
    ├── photo_1.jpg
    ├── icon_1.png · icon_2.png · icon_3.png
    ├── tablet_1.png
    ├── portada_1.png · portada_2.png
    ├── brazino777_logo.png · arabianwins_1.png · stampedegold_1.png
    ├── moodboard_1.png · moodboard_2.png
    └── post_1.png · post_2.png · post_3.png
```

> Keep `index.html`, `style.css` and the `images/` folder at the same level. File names are case-sensitive on GitHub Pages.

## Publish on GitHub Pages — step by step

### 1. Create the repository
1. Sign in at [github.com](https://github.com) and click **New** (top left, green button).
2. **Repository name:** use `your-username.github.io` for a main site (URL: `https://your-username.github.io`), or any name such as `portfolio` (URL: `https://your-username.github.io/portfolio`).
3. Set it to **Public** and click **Create repository**. Do not add a README, since this folder already has one.

### 2. Upload the files (no terminal needed)
1. In the new repository click **uploading an existing file**.
2. Drag in `index.html`, `style.css`, `README.md` **and the whole `images` folder**.
3. Write a commit message such as `Add portfolio` and click **Commit changes**.

### 2b. Or upload with Git (optional)
```bash
cd portfolio
git init
git add .
git commit -m "Add portfolio"
git branch -M main
git remote add origin https://github.com/your-username/your-repository.git
git push -u origin main
```

### 3. Turn on GitHub Pages
1. Open the repository and go to **Settings → Pages**.
2. Under **Build and deployment → Source**, choose **Deploy from a branch**.
3. Select the branch **main** and the folder **/ (root)**, then click **Save**.
4. Wait 1–2 minutes and refresh. The site URL appears at the top of the Pages screen.

### 4. Update the site
Edit or upload new files in the repository and commit. GitHub Pages republishes automatically in about a minute. If you still see the old version, force a refresh (`Ctrl/Cmd + Shift + R`).

## Customize

| What | Where |
| --- | --- |
| Accent color, background, fonts | `:root` variables at the top of `style.css` |
| Contact email and LinkedIn | Contact section and newsletter button in `index.html` |
| Article links | Replace the "Long-format articles" cards with links to your published pieces |
| Giant background words | `<span class="giant">` in each section |

## Notes
- Fonts (Playfair Display and Poppins) load from Google Fonts, so the site needs an internet connection to show them.
- The grain texture is generated with CSS and sits behind all content, so it never covers the images.
