# Portfolio Website

[![CI](https://github.com/ggiooni/portfolio-website/actions/workflows/ci.yml/badge.svg)](https://github.com/ggiooni/portfolio-website/actions/workflows/ci.yml)
[![Deploy](https://github.com/ggiooni/portfolio-website/actions/workflows/deploy.yml/badge.svg)](https://github.com/ggiooni/portfolio-website/actions/workflows/deploy.yml)

A modern, dark-themed personal portfolio and agency landing page. Built with pure HTML, CSS, and JavaScript.

**Live Demo:** [ggiooni.github.io/portfolio-website](https://ggiooni.github.io/portfolio-website)

## Features

- Responsive, mobile-first design
- Dark theme with teal accent
- Smooth scroll-triggered fade-in animations
- Mobile hamburger menu
- Contact form (Formspree integration)
- Auto-deploy to GitHub Pages
- No frameworks, no dependencies - pure HTML/CSS/JS

## Tech Stack

- HTML5 (semantic markup)
- CSS3 (Grid, Flexbox, Custom Properties, animations)
- Vanilla JavaScript (Intersection Observer API)

## Local Development

```bash
# Install dev dependencies
npm install

# Start local server
npm run dev
```

Open `http://localhost:3000` in your browser.

## Customization

### Colors
Edit CSS variables in `src/css/styles.css`:
```css
:root {
  --accent: #00d4aa;      /* Main accent color */
  --bg-primary: #0a0a0f;  /* Background color */
}
```

### Content
Edit `src/index.html` to update text, services, projects, and links.

### Contact Form
Replace `YOUR_FORM_ID` in the form action with your [Formspree](https://formspree.io) endpoint.

## Deployment

Pushes to `main` automatically deploy to GitHub Pages via GitHub Actions.

To enable:
1. Go to Settings > Pages
2. Set source to "GitHub Actions"

## Project Structure

```
src/
├── index.html          # Main page
├── css/
│   └── styles.css      # All styles
├── js/
│   ├── main.js         # Navigation logic
│   └── animations.js   # Scroll animations
└── assets/             # Images and other assets
```

## License

[MIT](LICENSE)

## Author

**Nicolas Boggioni Troncoso** - [GitHub](https://github.com/ggiooni)
