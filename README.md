<div align="center">
  <img src="docs/assets/logo.svg" alt="Blank Your Game logo" width="96" />
  <h1>Blank Your Game</h1>
  <p><strong>A modern, sleek one-page gaming platform website focused on user experience and social media engagement.</strong></p>
  <img src="docs/screenshot.png" alt="Blank Your Game home" width="800" />
</div>

## What's on the site

### User experience
- **Streamlined one-page design:** all content flows naturally in a single scrolling experience
- **Cleaner visual hierarchy:** removed excessive slang for a more professional, yet fun aesthetic
- **Improved navigation:** sticky navbar with smooth scrolling to sections
- **Better mobile experience:** fully responsive with animated hamburger menu
- **Reduced cognitive load:** consolidated sections for easier scanning

### Social media
- **Prominent social cards:** Twitter, Facebook, and Email as primary CTAs in the Connect section
- **Hero social links:** quick access to socials right in the hero section
- **Footer social bar:** all platforms (Twitter, Facebook, Email, Discord, Twitch, YouTube, Instagram)
- **Click tracking ready:** console logging for social link clicks (easy to integrate with analytics)

### Easter eggs
- **Konami code:** press `↑↑↓↓←→←→BA` for the legendary surprise!
  - Rainbow animated overlay
  - Floating emojis celebration
  - Achievement badges
  - Sparkle cursor effect
  - Console easter egg message
- **Hint card:** subtle hint in the Connect section for the Konami code

## Quick start

1. Open `index.html` in your browser
2. Or serve it locally with any static server:
   ```bash
   npx serve .
   ```

## File structure

```
blank-your-game/
├── index.html      # Main HTML file
├── styles.css      # All styles (CSS variables, responsive design)
├── script.js       # Interactivity and Easter eggs
└── README.md       # This file
```

## Design system

### Colors
- Primary Pink: `#ff6b6b`
- Primary Teal: `#4ecdc4`
- Primary Purple: `#7b68ee`
- Dark Background: `#0a0a0a`
- Twitter Blue: `#1da1f2`
- Facebook Blue: `#4267b2`

### Typography
- Headers: Orbitron (Google Fonts)
- Body: Space Grotesk (Google Fonts)

## Social media links

Update these URLs in the HTML to point to your actual profiles:
- Twitter: `https://twitter.com/blankyourgame`
- Facebook: `https://facebook.com/blankyourgame`
- Email: `hello@blankyourgame.com`
- Discord: `https://discord.gg/blankyourgame`
- Twitch: `https://twitch.tv/blankyourgame`
- YouTube: `https://youtube.com/@blankyourgame`
- Instagram: `https://instagram.com/blankyourgame`

## Browser support

- Chrome/Edge (Chromium)
- Firefox
- Safari
- Mobile browsers

## Accessibility

- Semantic HTML structure
- Focus-visible states for keyboard navigation
- Aria labels on social links
- Reduced motion support via `prefers-reduced-motion`
- High contrast text

## Performance

- No external JavaScript frameworks
- Throttled scroll events
- Intersection Observer for lazy animations
- CSS-only parallax effects
- Minimal dependencies (only Font Awesome and Google Fonts)

## License

MIT License. Use it, modify it, make it your own!
