# Souhardya Gym Website

A premium, production-ready static website for **Souhardya Gym** — Bolpur's most trusted fitness destination.

## 🏋️ Features

- **Modern Design** — Premium black-and-gold theme with glassmorphism effects
- **Fully Responsive** — Mobile-first, works on all devices
- **SEO Optimized** — Meta tags, Open Graph, structured data (LocalBusiness schema)
- **Performance** — Fast loading, lazy images, minimal dependencies
- **Animations** — Scroll reveal, counter animations, smooth scrolling
- **Accessibility** — Keyboard navigation, focus states, reduced motion support
- **No Framework** — Pure HTML, Tailwind CSS, Vanilla JavaScript

## 📁 Project Structure

```
GYM/
├── index.html          # Main HTML file
├── styles.css          # Custom CSS (glassmorphism, animations)
├── script.js           # JavaScript (interactions, counters, scroll effects)
├── assets/
│   ├── images/         # Image assets (download from Google Maps)
│   └── icons/
│       └── favicon.svg # SVG favicon (dumbbell icon)
└── README.md           # This file
```

## 🚀 Deployment

### GitHub Pages

1. Push this repository to GitHub
2. Go to **Settings > Pages**
3. Select the `main` branch and save
4. Your site will be live at `https://yourusername.github.io/GYM/`

### Netlify / Vercel

Simply drag and drop the project folder, or connect your Git repository.

## 🎨 Customization

### Colors

Edit the Tailwind config in `index.html`:

```javascript
tailwind.config = {
    theme: {
        extend: {
            colors: {
                primary: '#F5C242',
                secondary: '#FFD700',
                background: '#090909',
                // ...
            }
        }
    }
}
```

### Images

Replace the Google Maps image URLs in `index.html` with your own hosted images. Recommended sizes:

- Hero background: 1920×1080px minimum
- Gallery images: 800×600px
- About section: 600×600px

### Content

All text content is directly editable in `index.html`. For membership plans, update the pricing in the **Membership** section.

## 📊 Performance

- **Lighthouse Score**: 90+ (expected)
- **First Contentful Paint**: < 1.5s on 3G
- **Time to Interactive**: < 3s on 3G

### Optimizations Applied

- Lazy loading for images
- CSS in critical path
- No render-blocking JavaScript
- Minimal external dependencies (only Tailwind CDN + Google Fonts)
- Throttled scroll events
- Intersection Observer for animations

## 🔧 Development

### Local Testing

Simply open `index.html` in your browser. No build step required.

### VS Code Extension

Install **Live Server** extension for hot-reload during development.

## 📱 Browser Support

- Chrome/Edge (latest)
- Firefox (latest)
- Safari (latest)
- Mobile browsers (iOS Safari, Chrome for Android)

## 📄 License

This project is created for Souhardya Gym. All rights reserved.

---

**Built with ❤️ using HTML, Tailwind CSS, and Vanilla JavaScript**
