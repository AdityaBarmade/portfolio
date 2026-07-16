# Aditya Barmade — Developer Portfolio

A premium, single-file portfolio website built with vanilla HTML, CSS, and JavaScript — featuring a dark glassmorphism design, animated hero section, interactive project cards, and a command palette.

**Live site:** _add your deployed URL here_

---

## ✨ Features

- Aurora/blob animated hero with particle background and typing effect
- Custom cursor with mouse spotlight
- Glassmorphism cards throughout (Bento-grid skills, timeline experience, tilt-hover project cards)
- Project filter + search
- Animated stat counters on scroll
- Command palette — press `Ctrl+K` / `Cmd+K`
- Fully responsive, no build step required

## 🛠 Tech Stack

- HTML5, CSS3 (custom properties, no framework)
- Vanilla JavaScript
- [GSAP](https://gsap.com/) + ScrollTrigger for animations
- Google Fonts: Space Grotesk, Inter, JetBrains Mono

No `npm install`, no bundler — everything loads from CDN or is inline.

## 📁 Project Structure

```
portfolio/
├── index.html                    # entire site — markup, styles, and scripts
├── Aditya_Barmade_Resume.pdf     # linked from the "Download Resume" button
└── README.md
```

## ▶️ Run Locally

**Option 1 — VS Code Live Server (recommended)**
1. Open the folder in VS Code
2. Install the **Live Server** extension (by Ritwick Dey)
3. Right-click `index.html` → **Open with Live Server**

**Option 2 — Just open the file**
Double-click `index.html` to open it directly in your browser. (Some relative-path behavior is more reliable served over `http://` than `file://`, so Live Server is preferred.)

## 🚀 Deploy

Any static-site host works since there's no build step.

**Netlify Drop**
Drag the `portfolio` folder onto [app.netlify.com/drop](https://app.netlify.com/drop) — instant live URL.

**Vercel**
```bash
npm install -g vercel
cd portfolio
vercel
```

**GitHub Pages**
```bash
git init
git add .
git commit -m "Initial portfolio"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/portfolio.git
git push -u origin main
```
Then enable Pages in the repo's **Settings → Pages** (source: `main` branch, `/root`).

## ✏️ Customizing

| What | Where |
|---|---|
| Colors | CSS custom properties at the top of `index.html` (`:root { --primary, --secondary, --accent... }`) |
| Fonts | Google Fonts `<link>` in `<head>` + `--font-head` / `--font-body` / `--font-code` variables |
| Copy / project details | Directly in the HTML markup, inside each `<section>` |
| Social & project links | Replace the placeholder `#` and generic URLs in the `socials` and `.proj-links` blocks |
| Resume file | Swap `Aditya_Barmade_Resume.pdf` and keep the filename, or update the `href` in the Download Resume button and command palette script |

## 📄 License

Personal portfolio — feel free to fork the structure for your own use, but please swap out the content.
