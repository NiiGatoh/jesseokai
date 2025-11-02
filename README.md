# Jesse Okai - Personal Portfolio Website

A modern, responsive personal portfolio website for Jesse Okai - Cloud Network Security Engineer, Photographer, and Entrepreneur.

## 🚀 Quick Start

### Preview Locally

1. Download/clone this repository
2. Open `index.html` in your web browser
3. That's it! No build process required.

**Alternative:** Use a local server for better performance:
```bash
# Python 3
python3 -m http.server 8000

# Python 2
python -m SimpleHTTPServer 8000

# Node.js (if you have it)
npx serve
```

Then open `http://localhost:8000` in your browser.

---

## 📁 Project Structure

```
jesse-okai-website/
├── index.html              # Main HTML file
├── css/
│   └── styles.css         # All styles (mobile-first, responsive)
├── js/
│   └── main.js            # All JavaScript functionality
├── content/               # Editable JSON content files
│   ├── posts.json        # Blog posts
│   ├── gallery.json      # Gallery items
│   └── merch.json        # Merchandise items
├── images/                # All images
│   ├── profile-placeholder.jpg
│   ├── gallery-*.jpg     # Gallery images (1-9)
│   ├── merch-*.jpg       # Merch images (1-6)
│   └── og-image.jpg      # Social media preview image
├── favicon.ico           # Site icon
└── README.md             # This file
```

---

## 🌐 Deploy to GitHub Pages

### Step 1: Create a GitHub Repository

1. Go to [github.com](https://github.com) and sign in
2. Click the **+** icon (top right) → **New repository**
3. Name it: `yourusername.github.io` (replace `yourusername` with your GitHub username)
   - Example: If your username is `jesseokai`, name it `jesseokai.github.io`
4. Set visibility to **Public**
5. Click **Create repository**

### Step 2: Upload Your Files

**Option A: Using GitHub Web Interface (Easiest)**

1. On your repository page, click **uploading an existing file**
2. Drag all files and folders from this project into the upload area
3. Scroll down and click **Commit changes**

**Option B: Using Git Command Line**

```bash
# Navigate to your project folder
cd jesse-okai-website

# Initialize git (first time only)
git init

# Add all files
git add .

# Commit
git commit -m "Initial commit: Jesse Okai portfolio website"

# Add your GitHub repository
git remote add origin https://github.com/yourusername/yourusername.github.io.git

# Push to GitHub
git branch -M main
git push -u origin main
```

### Step 3: Enable GitHub Pages

1. In your repository, click **Settings** (top right)
2. Scroll down and click **Pages** (left sidebar)
3. Under **Source**, select:
   - Branch: `main`
   - Folder: `/ (root)`
4. Click **Save**

### Step 4: Visit Your Site

After 1-2 minutes, your site will be live at:
```
https://yourusername.github.io
```

Example: `https://jesseokai.github.io`

---

## ✏️ How to Update Content

All content is stored in easy-to-edit JSON files in the `content/` folder.

### Update Blog Posts

**File:** `content/posts.json`

**Format:**
```json
[
    {
        "title": "Your Blog Post Title",
        "date": "2024-11-15",
        "excerpt": "A brief summary of your post (2-3 sentences).",
        "link": "#"
    }
]
```

**To add a new post:**

1. Open `content/posts.json`
2. Add a new entry at the top of the array:
```json
[
    {
        "title": "My New Post",
        "date": "2025-01-15",
        "excerpt": "This is my latest blog post about network security.",
        "link": "https://medium.com/@yourusername/your-post"
    },
    // ... existing posts ...
]
```
3. Save and upload to GitHub

**Tips:**
- Date format: `YYYY-MM-DD`
- Link can be `#` for placeholder or your actual blog URL
- Keep excerpts under 200 characters for best display

---

### Update Gallery

**File:** `content/gallery.json`

**Format:**
```json
[
    {
        "image": "images/gallery-1.jpg",
        "title": "Image Title",
        "category": "Drone Photography",
        "description": "Detailed description of the image",
        "meta": "Camera settings or other info"
    }
]
```

**To add a new image:**

1. Upload your image to the `images/` folder
   - Recommended: Name it `gallery-10.jpg`, `gallery-11.jpg`, etc.
   - Optimize image: Max 1200px width, under 500KB
2. Open `content/gallery.json`
3. Add entry:
```json
[
    {
        "image": "images/gallery-10.jpg",
        "title": "Mountain Sunset",
        "category": "Drone Photography",
        "description": "Aerial view captured during golden hour",
        "meta": "DJI Mini 4 | 1/200s | f/2.8 | ISO 100"
    },
    // ... existing images ...
]
```
4. Save and upload to GitHub

---

### Update Merchandise

**File:** `content/merch.json`

**Format:**
```json
[
    {
        "title": "Product Name",
        "description": "Product description (1-2 sentences)",
        "price": "$29.99",
        "image": "images/merch-1.jpg",
        "link": "#"
    }
]
```

**To add a new product:**

1. Upload product image to `images/` folder (e.g., `merch-7.jpg`)
2. Open `content/merch.json`
3. Add entry:
```json
[
    {
        "title": "Network Diagram Poster",
        "description": "Beautiful network topology visualization, perfect for offices.",
        "price": "$34.99",
        "image": "images/merch-7.jpg",
        "link": "https://yourstore.com/product"
    },
    // ... existing products ...
]
```
4. Save and upload to GitHub

---

### Update Personal Information

**File:** `index.html`

#### Change Hero Text

Find the hero section (around line 57) and update:

```html
<h1 class="hero-title">Jesse Okai</h1>
<p class="hero-subtitle">Cloud Network Security Engineer | Creator | Entrepreneur</p>
<p class="hero-description">Building secure networks and capturing moments through the lens</p>
```

#### Update Social Links

Find all instances of social links and replace `yourusername` with your actual usernames:

```html
<!-- Example -->
<a href="https://github.com/YOURUSERNAME" ...>
<a href="https://linkedin.com/in/YOURUSERNAME" ...>
<a href="https://medium.com/@YOURUSERNAME" ...>
<a href="https://youtube.com/@YOURUSERNAME" ...>
```

Search for all occurrences (there are 8 total) and update.

#### Update Contact Email

Find (around line 247):
```html
<a href="mailto:contact@jesseokai.com" ...>
```

Change to your email address.

#### Update About Section

Find the about section (around line 89) and edit your professional and personal descriptions directly in the HTML.

---

## 🎨 Customization Tips

### Change Color Scheme

**File:** `css/styles.css`

Find the `:root` section (around line 13) and update colors:

```css
:root {
    --color-primary: #2563eb;        /* Main blue color */
    --color-primary-dark: #1e40af;   /* Darker blue for hover */
    --color-accent: #0ea5e9;         /* Accent color */
    /* ... other colors ... */
}
```

Color tools:
- [Coolors.co](https://coolors.co) - Color palette generator
- [Adobe Color](https://color.adobe.com) - Color wheel

### Change Fonts

The site uses **Poppins** from Google Fonts. To change:

1. Visit [Google Fonts](https://fonts.google.com)
2. Select your font
3. Copy the `<link>` tag
4. Replace the font link in `index.html` (around line 20)
5. Update `--font-primary` in `css/styles.css`

### Add Custom Sections

1. Add HTML in `index.html`:
```html
<section id="custom-section" class="section">
    <div class="container">
        <h2 class="section-title">Your Section Title</h2>
        <p>Your content here...</p>
    </div>
</section>
```

2. Add navigation link:
```html
<li><a href="#custom-section" class="nav-link">Custom</a></li>
```

---

## 📱 Features

✅ **Responsive Design** - Works on all devices (mobile, tablet, desktop)  
✅ **Accessible** - WCAG compliant with keyboard navigation  
✅ **Fast Loading** - Optimized images with lazy loading  
✅ **SEO Ready** - Meta tags and Open Graph for social sharing  
✅ **No Build Required** - Just HTML, CSS, and vanilla JavaScript  
✅ **Easy Content Updates** - Edit JSON files, no coding needed  
✅ **Smooth Animations** - Professional transitions and effects  
✅ **Dark Mode Ready** - Respects user preferences (prefers-reduced-motion)

---

## 🔧 Advanced: Static Site Generator Migration

If you want to migrate to a static site generator (like Jekyll or Hugo) in the future:

### Jekyll (GitHub Pages Native)

1. Create `_config.yml`:
```yaml
title: Jesse Okai
description: Cloud Network Security Engineer
theme: minima
```

2. Move content to `_posts/` folder:
```
_posts/2024-11-15-my-journey.md
```

3. Jekyll will automatically build on GitHub Pages

### Hugo

1. Install Hugo: `brew install hugo` (Mac) or [download](https://gohugo.io)
2. Convert HTML to Hugo templates
3. Move content to `content/` folder
4. Build: `hugo`
5. Deploy `public/` folder

---

## 📸 Image Guidelines

### Recommended Image Sizes

- **Profile Photo:** 600x600px, under 200KB
- **Gallery Images:** 1200x1200px, under 500KB each
- **Merch Images:** 800x800px, under 300KB each
- **OG Image:** 1200x630px, under 200KB

### Image Optimization Tools

- [TinyPNG](https://tinypng.com) - Free image compression
- [Squoosh](https://squoosh.app) - Google's image optimizer
- [ImageOptim](https://imageoptim.com) - Mac app

---

## 🆘 Troubleshooting

### Site not showing on GitHub Pages

1. Wait 5-10 minutes after first deployment
2. Check **Settings → Pages** - ensure Source is set correctly
3. Check repository name matches: `yourusername.github.io`
4. Make sure repository is **Public**

### Images not loading

1. Check image paths are correct (case-sensitive!)
2. Ensure images are in the `images/` folder
3. Check file extensions match (`.jpg` vs `.JPG`)

### Content not updating

1. Hard refresh: `Ctrl+Shift+R` (Windows) or `Cmd+Shift+R` (Mac)
2. Clear browser cache
3. Wait 1-2 minutes for GitHub Pages to rebuild

### JSON errors

1. Validate JSON at [JSONLint](https://jsonlint.com)
2. Common issues:
   - Missing commas between entries
   - Missing quotes around strings
   - Trailing comma after last entry

---

## 📧 Support

For questions or issues:
- Email: contact@jesseokai.com
- GitHub Issues: Create an issue in your repository

---

## 📄 License

This project is open source and available for personal use. Feel free to customize it for your own portfolio!

---

## 🎯 Next Steps

1. ✅ Deploy to GitHub Pages
2. Replace placeholder images with your actual photos
3. Update all social media links
4. Add your real blog posts
5. Connect merchandise to your store
6. Share your portfolio with the world!

---

**Built with ❤️ for Jesse Okai**

*Last Updated: November 2025*
