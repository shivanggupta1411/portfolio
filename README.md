# Portfolio Website — Structure

A starter portfolio site with Hero, About Me, Skills, and Contact sections, built with plain HTML and CSS.

## Project structure
```
portfolio/
├── index.html        # Page structure and content
├── css/
│   └── style.css      # All styling
├── images/
│   └── (add profile.jpg here)
└── README.md
```

## 1. Set up VS Code
1. Install [VS Code](https://code.visualstudio.com/).
2. Install the **Live Server** extension (by Ritwick Dey) for auto-reloading previews.
3. Open this `portfolio` folder in VS Code: `File > Open Folder...`

## 2. Preview the site
Right-click `index.html` in VS Code and choose **Open with Live Server** (or just open the file in your browser).

## 3. Personalize it
- Replace `Your Name`, the tagline, and the About/Skills/Contact copy in `index.html` with your own.
- Add a real photo: drop it in `images/` (e.g. `profile.jpg`), then in `index.html` swap the placeholder `<div class="portrait-frame">` for:
  ```html
  <img src="images/profile.jpg" alt="Your Name" class="portrait-frame" style="object-fit: cover;">
  ```
- Update the skill cards in the Skills section to match what you actually know.
- Update the GitHub, LinkedIn, and email links in the Contact section.

## 4. Push to GitHub
```bash
cd portfolio
git init
git add .
git commit -m "Initial portfolio structure"
git branch -M main
git remote add origin https://github.com/your-username/your-repo-name.git
git push -u origin main
```
(Optional) Turn on **GitHub Pages** in the repo's Settings → Pages, so you have a live link to share, not just the repo.

## 5. Submission deliverables
- **GitHub Repository Link** — the URL of the repo you pushed above.
- **LinkedIn Post Link** — post about building your portfolio (a screenshot + what you learned works well), tag it appropriately, and share the post URL.
