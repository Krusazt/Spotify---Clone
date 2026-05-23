# 🎵 Spotify Clone — Frontend Web Application

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)

A fully responsive frontend clone of Spotify's web interface built with vanilla HTML, CSS, and JavaScript. Replicates the look and feel of Spotify's marketing pages including the home page, premium plans, download page, and help center — with custom Web Components for reusable UI elements.

---

## 🖼️ Pages

| Page | Description |
|---|---|
| `index.html` | Home page — top songs, artist cards, listening trends |
| `premium.html` | Premium plans page — Individual, Duo, Family, Student |
| `download.html` | Download page — desktop and mobile app links |
| `help.html` | Help center — collapsible FAQ sections, search UI |

---

## ✨ Features

- **Responsive design** — works across desktop, tablet, and mobile
- **Custom Web Components** — reusable `<custom-header>`, `<custom-footer>`, `<why-card>`, `<pay-plan>` components built with vanilla JS
- **CSS animations** — smooth fade-in and slide effects on cards and sections
- **Collapsible sections** — accordion-style FAQ on the Help page
- **Scroll-reactive navbar** — header background changes on scroll (Premium page)
- **Song player integration** — links to internal song pages and Spotify web player
- **Multi-page architecture** — consistent header/footer across all pages via components

---

## 📁 Project Structure

```
Spotify-Clone/
├── index.html           # Home page
├── premium.html         # Premium plans
├── download.html        # Download page
├── help.html            # Help center
├── css/
│   ├── main.css         # Core styles
│   ├── fonts.css        # Font definitions
│   ├── animation.css    # CSS animations
│   └── responsive.css   # Media queries
├── js/
│   └── main.js          # Main JavaScript logic
├── component/
│   ├── header.js        # Custom header Web Component
│   ├── footer.js        # Custom footer Web Component
│   ├── whyCard.js       # Why-card component (Premium page)
│   └── payPlan.js       # Pay-plan card component
├── assets/              # Images, icons, SVGs
└── Spotify-songs/       # Song pages
    └── songs.html
```

---

## 🚀 Getting Started

No installation needed — it's pure frontend.

```bash
# Clone the repo
git clone https://github.com/Krusazt/Spotify-Clone.git
cd Spotify-Clone

# Open in browser
open index.html
# Or just double-click index.html in File Explorer
```

---

## 🛠️ Tech Stack

- **HTML5** — semantic structure, multi-page layout
- **CSS3** — custom properties, flexbox, grid, animations, media queries
- **Vanilla JavaScript** — Web Components API, DOM manipulation, scroll events
- **Google Fonts** — DM Sans typeface

---

## 👤 Author

**Karan Chauhan**  
B.Tech CSE (AI) — IIMT College of Engineering, AKTU  
[LinkedIn](https://linkedin.com/in/karan-chauhan-553a73307) · [GitHub](https://github.com/Krusazt)
