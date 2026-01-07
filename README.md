# Personal Link Tree

A clean, modern personal link tree website - a single-page application with a profile section and clickable links to your social media and websites.

## Features

- Single HTML file with embedded CSS and JavaScript
- No external dependencies or frameworks
- Mobile-responsive design
- Smooth animations and hover effects
- Gradient background with glassmorphism cards
- Accessible (keyboard navigation, focus states)
- Ready to deploy instantly

## Preview

The page includes:
- Animated profile avatar with gradient
- Name, bio, and location
- 6 link cards with hover effects:
  - GitHub
  - LinkedIn
  - Twitter/X
  - Portfolio
  - Blog
  - Email

## Customization

Edit `index.html` to customize:

### Profile Section
```html
<h1 class="name">Your Name</h1>
<p class="bio">Your tagline or bio</p>
<p class="location">Your Location</p>
```

### Links
Update the `href` attributes and text content in the `.link-card` elements:
```html
<a href="https://your-link.com" target="_blank" rel="noopener noreferrer" class="link-card">
    <span class="link-icon">&#128025;</span>
    <div class="link-content">
        <div class="link-title">Platform Name</div>
        <div class="link-subtitle">Description</div>
    </div>
    <span class="link-arrow">&#8594;</span>
</a>
```

### Colors
The color scheme uses CSS custom properties. Find and replace these values in the `<style>` section:
- Background gradient: `#1a1a2e`, `#16213e`, `#0f3460`
- Accent gradient: `#667eea`, `#764ba2`, `#f093fb`

## Deployment

### Deploy to Vercel

1. Push this repository to GitHub
2. Go to [vercel.com](https://vercel.com)
3. Click "New Project"
4. Import your GitHub repository
5. Click "Deploy" - no configuration needed!

Or use Vercel CLI:
```bash
npm i -g vercel
vercel
```

### Deploy to Netlify

1. Push this repository to GitHub
2. Go to [netlify.com](https://netlify.com)
3. Click "Add new site" > "Import an existing project"
4. Connect your GitHub repository
5. Click "Deploy" - no build settings required!

Or drag and drop:
1. Go to [app.netlify.com/drop](https://app.netlify.com/drop)
2. Drag the project folder onto the page
3. Your site is live!

### Deploy to GitHub Pages

1. Go to your repository Settings
2. Navigate to Pages
3. Select "Deploy from a branch"
4. Choose `main` branch and `/ (root)` folder
5. Save and wait for deployment

## Local Development

Simply open `index.html` in your browser - no server required!

Or use a local server:
```bash
# Python
python -m http.server 8000

# Node.js (npx)
npx serve

# PHP
php -S localhost:8000
```

## License

MIT License - feel free to use and modify for your own link tree!
