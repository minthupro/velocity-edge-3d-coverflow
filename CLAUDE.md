# CLAUDE.md - AI Assistant Guide for Velocity Edge 3D Coverflow

This document provides guidance for AI assistants working with this repository.

## Project Overview

**Velocity Edge** is a modern website template featuring an interactive 3D coverflow effect with smooth animations and responsive design. The template is designed for portfolios, product showcases, galleries, and creative projects.

### Tech Stack

- **HTML5** - Semantic markup
- **CSS3** - Styling with CSS variables, 3D transforms, and animations
- **Vanilla JavaScript** - No external dependencies
- **No build tools** - Pure static files, no bundler or preprocessor required

## Repository Status

This repository is in **early development**. Currently contains:
- `README.md` - Project documentation
- `LICENSE` - MIT License

### Planned File Structure

```
velocity-edge-3d-coverflow/
├── index.html          # Main HTML file
├── css/
│   └── style.css       # Main stylesheet with CSS variables
├── js/
│   └── script.js       # JavaScript for coverflow functionality
├── images/             # Image assets directory
├── preview.png         # Template preview image
├── README.md           # User documentation
├── LICENSE             # MIT License
└── CLAUDE.md           # This file
```

## Development Guidelines

### Opening the Project

No build step required. Simply open `index.html` in a web browser.

```bash
# Using a local server (recommended for development)
python3 -m http.server 8000
# Then visit http://localhost:8000
```

### Code Style Conventions

#### HTML
- Use semantic HTML5 elements (`<header>`, `<main>`, `<section>`, `<footer>`)
- Include proper accessibility attributes (`alt`, `aria-*` where needed)
- Keep markup well-indented with 2 spaces
- Use meaningful class names following BEM-like conventions

#### CSS
- Define color palette and common values as CSS variables in `:root`
- Organize styles by component/section
- Use mobile-first responsive design approach
- Responsive breakpoints:
  - Desktop: 1200px+
  - Laptop: 992px - 1199px
  - Tablet: 768px - 991px
  - Mobile: < 768px

#### JavaScript
- Use vanilla JS only (no frameworks/libraries)
- Use ES6+ features (const/let, arrow functions, template literals)
- Keep functions small and focused
- Add comments for complex 3D transform calculations

### Key 3D Coverflow Concepts

The coverflow effect relies on:
1. **CSS `perspective`** - Creates depth for 3D transforms
2. **`transform-style: preserve-3d`** - Enables 3D space for child elements
3. **`rotateY()` transforms** - Rotates items along the Y-axis
4. **`translateZ()`** - Moves items forward/backward in 3D space
5. **Smooth transitions** - CSS transitions for animation

### Browser Support

Target all modern browsers:
- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Opera (latest)

## Common Tasks

### Adding a New Coverflow Item

Add to `index.html` within the coverflow container:
```html
<div class="coverflow-item">
  <img src="images/your-image.jpg" alt="Description">
  <h3>Title</h3>
  <p>Description text</p>
</div>
```

### Modifying Colors

Edit CSS variables in `css/style.css`:
```css
:root {
  --primary-color: #your-color;
  --secondary-color: #your-color;
  --text-color: #your-color;
}
```

### Adjusting 3D Depth

Modify perspective value in `css/style.css`:
```css
.coverflow-container {
  perspective: 1000px; /* Higher = less depth, Lower = more depth */
}
```

## Testing Checklist

Before committing changes, verify:
- [ ] Works in Chrome, Firefox, Safari, Edge
- [ ] Responsive on desktop, tablet, mobile viewports
- [ ] 3D animations are smooth (no jank)
- [ ] Images load correctly
- [ ] No JavaScript console errors
- [ ] Accessibility: keyboard navigation works
- [ ] Footer credit attribution is preserved

## Important Notes

### Attribution Requirement

The template requires credit attribution to be kept in the footer:
- **Do not remove** the Templatemo credit link
- This is a condition of the free license

### Image Guidelines

- Recommended resolution: 1920x1080px or higher
- Optimize images before adding (compress for web)
- Use descriptive `alt` attributes for accessibility

## Git Workflow

1. Create feature branches from main
2. Use descriptive commit messages
3. Test thoroughly before pushing
4. Keep commits focused and atomic

## Resources

- [CSS 3D Transforms - MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_transforms/Using_CSS_transforms)
- [CSS Perspective - MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/perspective)
- [Templatemo](https://templatemo.com) - Original template source
