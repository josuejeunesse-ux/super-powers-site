# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Personal portfolio website for Josue Jeunesse — a single-file static site with dark/light theme support and scroll reveal animations.

## Development Commands

This is a static HTML file with no build process. Serve it locally with any of these:

```bash
# Python 3
python3 -m http.server 8080

# Node.js
npx http-server . -p 8080

# PHP
php -S localhost:8080
```

Then open http://localhost:8080

## Architecture

### Single-File Structure
- `index.html` - Complete site with embedded CSS (in `<style>`) and JavaScript (in `<script>`)
- No external dependencies or build tools
- All SVG icons are inline

### Theme System
- CSS custom properties in `:root` define light theme colors
- Dark theme overrides in `:root[data-theme="dark"]`
- Theme preference saved to `localStorage` key `theme`
- Respects `prefers-color-scheme` on first visit
- Toggle button swaps sun/moon SVG visibility

### Animation System
- IntersectionObserver triggers `.reveal` → `.reveal.in` class transition
- CSS transition: `opacity 0.6s ease, transform 0.6s ease`
- Initial state: `opacity: 0; transform: translateY(12px)`
- Observer config: `{ rootMargin: '0px 0px -10% 0px', threshold: 0.05 }`
- One-time trigger (unobserves after revealing)

### Color Palette (CSS Variables)
```css
--bg: #fafaf7 / #0e0e0f       /* Background */
--fg: #141414 / #f2f2ef       /* Foreground text */
--muted: #6b6b6b / #9a9a96    /* Secondary text */
--line: #e5e3dc / #25252a     /* Borders */
--accent: #ff5a1f / #ff7a46   /* Orange accent */
--card: #ffffff / #16161a     /* Card backgrounds */
--shadow: /* subtle in light, stronger in dark */
```

### Key Components

**Sticky Header**
- `position: sticky; top: 0` with `backdrop-filter: blur(10px)`
- Semi-transparent background using `color-mix()`

**Cards Grid**
- Responsive grid: `repeat(auto-fit, minmax(240px, 1fr))`
- Hover lift effect with `translateY(-2px)` and shadow

**Contact Links**
- Grid layout with hover border color change
- Inline SVG icons (no external assets)

## Browser Support

Uses modern CSS features:
- `color-mix()` for semi-transparent colors
- `clamp()` for responsive typography
- CSS custom properties with `data-theme` attribute selector
- `backdrop-filter` for glassmorphism header

Test in: Chrome/Edge 111+, Safari 16.2+, Firefox 113+
