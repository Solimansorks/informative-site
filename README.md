# Informative Site 🌐

A responsive one-page company website with a dark, futuristic look. It is a static site: plain HTML, CSS and JavaScript, styled with Tailwind CSS from a CDN. There is no backend and no build step.

---

## 🚀 Sections

- **Home**: hero section
- **About**
- **Services**
- **Portfolio**
- **Contact**: contact form (front-end only, it is not wired to a server)

## ✨ Features

- Fully responsive layout with a mobile menu
- Navbar that changes on scroll
- Smooth scrolling between sections
- Tailwind CSS (via CDN) and the Space Grotesk font

---

## 📁 Project Structure

```
├── index.html   # Page markup and sections
├── style.css    # Custom styles
└── script.js    # Mobile menu, navbar scroll effect and interactions
```

## 📦 Run Locally

```bash
git clone https://github.com/Solimansorks/informative-site.git
cd informative-site
```

Open `index.html` in your browser. To serve it locally instead:

```bash
python3 -m http.server 8000
```

Then visit http://localhost:8000.
