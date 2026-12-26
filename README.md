<div align="center">
  <img src="docs/assets/logo.svg" alt="Blank Your Game logo" width="96" />
  <h1>Blank Your Game</h1>
  <p><strong>A modern, sleek one-page gaming platform website focused on user experience and social media engagement.</strong></p>
  <p>
    <a href="https://www.blankyourgame.com/"><img src="https://img.shields.io/badge/Website-Live-brightgreen" alt="Live website" /></a>
    <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-ff6b6b" alt="License: MIT" /></a>
    <img src="https://img.shields.io/badge/stack-HTML%20%2B%20CSS%20%2B%20vanilla%20JS-4ecdc4" alt="HTML, CSS, and vanilla JavaScript" />
  </p>
  <p>
    <a href="#whats-on-the-site">What's on the site</a> &middot;
    <a href="#quick-start">Quick start</a> &middot;
    <a href="#project-structure">Project structure</a> &middot;
    <a href="#testing-and-deployment">Testing and deployment</a> &middot;
    <a href="#contributing">Contributing</a> &middot;
    <a href="#license">License</a>
  </p>
  <img src="docs/screenshot.png" alt="Blank Your Game home" width="800" />
</div>

**Blank Your Game is a responsive one-page gaming community website with a glitch hero, scroll reveals, animated counters, a light/dark theme toggle, social calls to action, and a Konami-code easter egg.** It is plain HTML, CSS, and JavaScript with no build step or framework, live at [www.blankyourgame.com](https://www.blankyourgame.com/).

## What's on the site

### User experience

- **Streamlined one-page design:** Home, What's the Tea? (about), a platform stats band, Slide Into Our DMs (connect), and a footer, all in one scrolling page.
- **Light and dark themes:** the navbar moon/sun button switches `data-theme` on `<html>`, updates the browser theme-color meta tag, and saves the choice in `localStorage` (dark is the default).
- **Navigation:** sticky navbar with a scrolled state, smooth anchor scrolling with an 80px header offset, and an animated hamburger menu on mobile (closes on link click or Escape).
- **Motion and feedback:** parallax background layers, `IntersectionObserver` reveals for cards and stat items, counters that count up when the stats band enters view, button ripple effects, and a welcome notification after 1.5 seconds.
- **Responsive layout:** breakpoints at 768px and 480px, plus a `prefers-reduced-motion` block and visible focus styles.
- **Accessibility:** skip link, semantic sections with `aria-labelledby`, ARIA labels on icon-only links and the theme toggle, and keyboard-focusable controls.

### Social media

- **Connect cards:** Twitter, Facebook, and Email as primary cards in the Connect section.
- **Hero social links:** quick access to Twitter, Facebook, and Email in the hero.
- **Footer social bar:** Twitter, Facebook, Email, YouTube, and Instagram.
- **Click tracking ready:** clicking a social card/hero/footer link logs `User clicked: <label>` to the console; there is no analytics event wiring beyond that.
- **Self-hosted analytics snippet:** the page loads the Rybbit script from `analytics.manaiakalani.info` with `defer`.

### Easter eggs

- **Konami code:** press `↑↑↓↓←→←→BA` for the legendary surprise!
  - Rainbow animated page filter and a celebration overlay
  - Floating emojis and achievement badges
  - Sparkle cursor effect for 10 seconds
  - A short synthesized achievement chime and success notification
  - Console easter egg messages (including a hint in the page source)
- **Hint card:** the Connect section includes a subtle hint card showing the Konami sequence.

## Quick start

1. Open `index.html` in your browser.
2. Or serve it locally with any static server:
   ```bash
   npx serve .
   ```
   or:
   ```bash
   python3 -m http.server 8000
   # then open http://localhost:8000/
   ```

No install or build step is required.

## Project structure

```
blank-your-game/
├── index.html        # Page markup, metadata, analytics snippet
├── styles.css        # CSS variables, layout, themes, animations, responsive rules
├── script.js         # Theme, navigation, scroll effects, counters, Konami egg
├── favicon.svg       # Site icon (same mark as docs/assets/logo.svg)
├── robots.txt        # Crawler directives and sitemap location
├── sitemap.xml       # Sitemap for https://www.blankyourgame.com/
├── docs/             # README logo, screenshot, and social preview image
├── LICENSE           # MIT License
└── .github/workflows/ # Azure Static Web Apps deploy workflow
```

### How it works

`script.js` runs on `DOMContentLoaded` and wires up `initThemeToggle()`, `initNavigation()`, `initScrollEffects()`, `initAnimations()`, `initButtons()`, and `showWelcomeMessage()`. Scroll handlers are throttled (100ms for navbar, 16ms for parallax). The stats counters read their targets from `data-target` attributes on `.stat-number` elements and animate over 2 seconds with comma formatting (and a `%` suffix for the 99 target). The Konami listener tracks the ten-key sequence and calls `activateKonamiEasterEgg()`, which builds the overlay, floating emojis, chime, rainbow animation, notification, and sparkle cursor.

## Design system

### Colors

Defined as CSS custom properties in `styles.css`:

- Primary Pink: `#ff6b6b`
- Primary Teal: `#4ecdc4`
- Primary Purple: `#7b68ee`
- Accent Yellow: `#ffd93d`
- Dark Background: `#0a0a0a`
- Light theme background: `#fafafa`
- Twitter Blue: `#1da1f2`
- Facebook Blue: `#4267b2`

### Typography

- Display: `Clash Display` (`--font-display`), falling back to `sans-serif`
- Body: `Syne` (`--font-body`), loaded from Google Fonts
- Monospace: `JetBrains Mono` (`--font-mono`), loaded from Google Fonts

The Google Fonts stylesheet requests Syne, Clash Display, and JetBrains Mono; Clash Display is not served by Google Fonts, so the display face falls back unless you self-host it.

## Social media links

Update these URLs in `index.html` to point to your actual profiles:

- Twitter: `https://twitter.com/blankyourgame`
- Facebook: `https://facebook.com/blankyourgame`
- Email: `hello@blankyourgame.com`
- YouTube (footer): `https://youtube.com/@blankyourgame`
- Instagram (footer): `https://instagram.com/blankyourgame`

Discord and Twitch are not currently linked in the page.

## Browser support

- Chrome/Edge (Chromium)
- Firefox
- Safari
- Mobile browsers

## Testing and deployment

There is no automated test suite or lint script. [`.github/workflows/azure-static-web-apps-ambitious-forest-06068521e.yml`](.github/workflows/azure-static-web-apps-ambitious-forest-06068521e.yml) deploys the repository root to Azure Static Web Apps on pushes to `main` and manages pull-request previews (Dependabot runs are skipped). It expects the `AZURE_STATIC_WEB_APPS_API_TOKEN_AMBITIOUS_FOREST_06068521E` secret.

To verify changes locally, open the page and check the theme toggle (including persistence after reload), mobile menu at narrow widths, smooth nav scrolling, stats counters on scroll, social links, and the Konami sequence.

## Performance and limitations

- No external JavaScript frameworks; scroll work is throttled and animations use CSS and `IntersectionObserver`.
- **External requests**: Font Awesome 6.5.0 (cdnjs), Google Fonts, and the self-hosted analytics script are loaded from the network. Offline, icons and fonts fall back and the page still works.
- **Illustrative stats**: the counters use fixed `data-target` values in the markup (1,000,000 gamers, 50,000 games, 24 hours, 99%); they are not fetched from a backend.
- **Social URLs are placeholders**: update the profile links and email before publishing for a real brand.
- **Single page**: there is no routing, backend, or account system.

## SEO and sharing

- `index.html` sets a canonical URL, Open Graph, and Twitter Card metadata for `https://www.blankyourgame.com/`, using `docs/screenshot.png` as the 1440×900 share image.
- `favicon.svg`, `robots.txt`, and `sitemap.xml` are served from the site root; Azure Static Web Apps deploys the repository root, so no extra build step is needed.
- JSON-LD `WebSite` structured data is embedded in the page head.

## Contributing

Issues and pull requests are welcome in [Manaiakalani/BlankYourGame](https://github.com/Manaiakalani/BlankYourGame/issues). Keep the site framework-free, test the theme toggle, mobile menu, counters, and Konami sequence locally, and update this README when behavior changes.

## License

MIT License. Use it, modify it, make it your own! See [LICENSE](LICENSE).
