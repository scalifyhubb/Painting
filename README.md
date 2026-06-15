# ProCoat Painters — Website

A premium, mobile-first single-page website for a professional painting company. Built with pure HTML, CSS, and minimal vanilla JavaScript — no frameworks, no dependencies beyond Google Fonts.

## 🔴 Live Demo

Deploy to GitHub Pages in one step — see instructions below.

---

## ✅ Features

| Feature | Detail |
|---|---|
| **Split-panel hero** | Dark navy text panel + two stacked project images |
| **Animated stat counters** | 500+ projects · 10+ years · 100% satisfaction |
| **Before/After drag slider** | Mouse & touch — compare transformations |
| **6 service cards** | Hover lift effect with orange accent border |
| **Project gallery** | 4 illustrated project images |
| **5-step process timeline** | Interactive hover glow on step dots |
| **3 testimonials** | Dark navy background section |
| **12 service area chips** | Responsive grid, hover highlight |
| **Contact form** | With inline validation |
| **Sticky mobile CTA** | Call Now + WhatsApp buttons fixed at bottom |
| **Scroll animations** | Staggered fade-in on every section |
| **Fully responsive** | Mobile · tablet · desktop |
| **SEO-friendly** | Semantic HTML5, meta description, OG tags |

---

## 🚀 Deploy to GitHub Pages (3 steps)

1. **Create a new GitHub repository** named `procoat-painters` (or any name you like)

2. **Upload these files:**
   ```
   index.html
   README.md
   ```
   You can drag and drop them straight into the GitHub web UI.

3. **Enable GitHub Pages:**
   - Go to your repo → **Settings** → **Pages**
   - Under *Source*, select **Deploy from a branch**
   - Branch: `main` · Folder: `/ (root)`
   - Click **Save**

Your site will be live at:
```
https://YOUR-USERNAME.github.io/procoat-painters/
```

---

## 🎨 Customization Guide

### Replace company info
Search and replace in `index.html`:

| Placeholder | Replace with |
|---|---|
| `ProCoat Painters` | Your company name |
| `(555) 123-4567` | Your phone number |
| `+15551234567` | Your number in international format (for tel: and wa.me links) |
| `hello@procoatpainters.com` | Your email address |
| `Est. 2014` | Your founding year |
| `Mon–Sat: 7am – 6pm` | Your actual hours |

### Update service areas
Find the `<!-- ── AREAS ──` section and replace the city names inside `.area-chip` divs.

### Swap in real photos
The site currently uses inline SVG illustrations. To use real photos, replace each `<svg>` block with:
```html
<img src="images/your-photo.jpg" alt="Description" style="width:100%;height:100%;object-fit:cover;" />
```
Place your photos in an `images/` folder next to `index.html`.

### Color palette
Edit these CSS variables at the top of the `<style>` block:
```css
--orange:      #E8651A;   /* accent color */
--navy:        #1e2d3c;   /* hero dark panel */
--charcoal:    #1C1C1C;   /* body text */
--off-white:   #F7F4F0;   /* section backgrounds */
```

---

## 📁 File Structure

```
procoat-painters/
├── index.html      ← entire site (HTML + CSS + JS, self-contained)
└── README.md       ← this file
```

No build step. No npm. No config. Just open `index.html` in a browser.

---

## 📄 License

Free to use and customize for any painting or home services business.
