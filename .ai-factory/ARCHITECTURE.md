# Architecture: Flat Static Site

## Overview

A single-origin static HTML/CSS/JS site with no build step, no bundler, and no runtime dependencies. All content is delivered as plain files that any web server or CDN can serve directly. This pattern is the right choice for a landing page: zero operational overhead, instant global deployment, and no framework churn.

## Decision Rationale

- **Project type:** Marketing landing page for a mobile app
- **Tech stack:** HTML5 + CSS3 + Vanilla JavaScript
- **Key factor:** No interactivity requiring a framework; fast time-to-content and long-term maintainability matter more than DX tooling

## File Structure

```
mind_landing/
├── index.html          # Entry point — structure and inline critical CSS
├── style.css           # Global styles (extract here when index.html grows)
├── main.js             # Page behaviour (extract here when JS grows)
├── assets/
│   ├── images/         # App screenshots, icons, hero visuals
│   └── fonts/          # Self-hosted fonts (optional)
└── .ai-factory/
    ├── DESCRIPTION.md
    ├── ARCHITECTURE.md
    └── plans/
```

Start with everything in `index.html`. Extract `style.css` and `main.js` when the inline blocks exceed ~200 lines each. Never introduce a build step just to split files.

## Dependency Rules

- HTML is the entry point — it references CSS and JS, never the reverse
- JS may read/write the DOM but must not assume any global state set by other scripts
- No external CDN dependencies that block first paint (fonts, icons → self-host or inline SVG)
- ✅ `index.html` → `style.css`, `main.js`, `assets/`
- ❌ `style.css` or `main.js` importing/requiring each other

## Key Principles

1. **No build step** — if adding a feature requires introducing npm/webpack/vite, reconsider the feature scope
2. **Self-contained** — the repo checkout is the deployable artifact; `open index.html` must work offline
3. **Mobile-first CSS** — base styles target mobile, `@media (min-width: …)` expands for desktop
4. **Semantic HTML** — use `<section>`, `<header>`, `<nav>`, `<main>`, `<footer>`, proper heading hierarchy; aids accessibility and SEO
5. **Inline critical CSS** — styles needed for above-the-fold render stay in `<style>` in `<head>`; everything else in `style.css`

## Code Examples

### Section structure
```html
<main>
  <section id="hero" aria-labelledby="hero-heading">
    <h1 id="hero-heading">Breathe with Mind</h1>
    <p>Guided breathing sessions. Track your calm.</p>
    <div class="cta-group">
      <a href="#" class="btn btn--primary">App Store</a>
      <a href="#" class="btn btn--secondary">Google Play</a>
    </div>
  </section>

  <section id="features" aria-labelledby="features-heading">
    <h2 id="features-heading">Features</h2>
    <!-- feature cards -->
  </section>
</main>
```

### Mobile-first responsive layout
```css
/* base: mobile */
.feature-grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: 1.5rem;
}

/* desktop */
@media (min-width: 768px) {
  .feature-grid {
    grid-template-columns: repeat(3, 1fr);
  }
}
```

### Minimal JS interaction (no framework)
```js
// Smooth scroll for anchor links
document.querySelectorAll('a[href^="#"]').forEach(link => {
  link.addEventListener('click', e => {
    e.preventDefault();
    document.querySelector(link.getAttribute('href'))?.scrollIntoView({ behavior: 'smooth' });
  });
});
```

## Anti-Patterns

- ❌ Adding React/Vue/Svelte for a page with no client-side routing or complex state
- ❌ Loading jQuery, Bootstrap, or Tailwind CDN — adds blocking requests for features not needed
- ❌ Splitting content across dozens of tiny `.html` files — keep it flat
- ❌ Using `document.write` or inline `onclick` attributes — use `addEventListener`
- ❌ Hardcoding App Store / Google Play URLs in multiple places — define them as JS constants or `data-` attributes on a single element
