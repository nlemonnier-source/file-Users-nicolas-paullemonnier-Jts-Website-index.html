# CLAUDE.md

This file provides guidance to Claude Code when working with this project.

## Project Overview

**Les Mains en l'Air** - A venture capital firm landing page website.

## Tech Stack

- HTML5
- CSS3 (with CSS Variables)
- Vanilla JavaScript (ES6+)
- Google Fonts (Inter)

## Project Structure

```
/
├── index.html          # Main landing page
├── css/
│   └── styles.css      # All styles with CSS variables
├── js/
│   └── main.js         # Navigation, animations, form handling
├── images/             # Image assets (add team photos, logos here)
└── CLAUDE.md           # Project documentation
```

## Development

This is a static website with no build tools required. To preview:

```bash
# Using Python (if available)
python3 -m http.server 8000

# Or simply open index.html in a browser
open index.html
```

## Website Sections

1. **Hero** - Main banner with firm name and tagline
2. **About** - Investment thesis and focus areas
3. **Portfolio** - Grid of portfolio companies
4. **Team** - Partner profiles
5. **Contact** - Contact form and information
6. **Footer** - Navigation and social links

## Code Style & Conventions

- CSS uses BEM-like naming (`.section-header`, `.nav-link`)
- CSS variables defined in `:root` for theming
- Mobile-first responsive design
- Smooth scroll navigation
- Fade-in animations on scroll

## Customization Notes

- **Colors**: Edit CSS variables in `:root` (styles.css line 5-13)
- **Team**: Update team cards in index.html with real names/bios
- **Portfolio**: Replace placeholder companies with real portfolio
- **Contact**: Form currently shows alert; integrate with backend for production
- **Images**: Add team photos and company logos to `/images`
