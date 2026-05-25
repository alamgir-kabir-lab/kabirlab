# Alamgir Kabir Lab — Website

A clean, professional static website for the Alamgir Kabir Research Lab, built with pure HTML, CSS, and JavaScript. Ready to deploy on GitHub Pages for free.

## Pages

| File | Page |
|------|------|
| `index.html` | Home — hero, about, research highlights, news, recent publications |
| `research.html` | Research — 4 research areas with descriptions |
| `people.html` | People — PI, postdocs, PhD students, MS students, undergrads, alumni |
| `publications.html` | Publications — organized by year with filter buttons |
| `gallery.html` | Gallery — photo grid with category filter |
| `join.html` | Join Us — open positions and how to apply |
| `contact.html` | Contact — address, map, directions, collaborating institutions |

## Deploying to GitHub Pages (Step-by-Step)

### 1. Create a GitHub account
Go to [github.com](https://github.com) and sign up (free).

### 2. Create a new repository
- Click **New repository**
- Name it: `kabirlab` (or any name — this becomes part of the URL)
- Set visibility to **Public**
- Click **Create repository**

### 3. Upload the files
**Option A — Upload via browser (easiest):**
1. On the repository page, click **Add file → Upload files**
2. Drag and drop this entire folder's contents
3. Click **Commit changes**

**Option B — Using Git (recommended):**
```bash
cd kabir-lab-website
git init
git add .
git commit -m "Initial website"
git remote add origin https://github.com/YOUR_USERNAME/kabirlab.git
git push -u origin main
```

### 4. Enable GitHub Pages
1. Go to your repository → **Settings** → **Pages**
2. Under **Source**, select **Deploy from a branch**
3. Choose branch: `main`, folder: `/ (root)`
4. Click **Save**

### 5. Your site is live!
After ~1 minute your site will be live at:
```
https://YOUR_USERNAME.github.io/kabirlab/
```

---

## Customizing the Site

All placeholder text is marked with `[square brackets]` — replace them with real content.

### Priority items to fill in:
- [ ] University name, department, city
- [ ] Dr. Kabir's email, phone, office
- [ ] Research area names and descriptions
- [ ] News items (dates, headlines, descriptions)
- [ ] Publication list (titles, authors, journals, DOI links)
- [ ] Team member names, roles, research topics
- [ ] Hero stats (number of publications, members, projects, year founded)
- [ ] Social media / academic profile links (Google Scholar, ResearchGate, etc.)

### Adding photos:
1. Place image files in the `images/` folder
2. In HTML, replace `<div class="gallery-placeholder">` with:
   ```html
   <img src="images/your-photo.jpg" alt="Description" style="width:100%;height:100%;object-fit:cover;">
   ```
3. For member photos, replace `<div class="member-photo-placeholder">` with:
   ```html
   <img src="images/name.jpg" alt="Name" style="width:96px;height:96px;border-radius:50%;object-fit:cover;border:3px solid var(--border);">
   ```

### Embedding Google Maps (contact.html):
1. Go to [maps.google.com](https://maps.google.com)
2. Search for your university/building
3. Click **Share → Embed a map → Copy HTML**
4. In `contact.html`, replace the `<div class="map-placeholder">` block with the `<iframe>` code

### Changing colors:
Edit the CSS variables at the top of `css/style.css`:
```css
:root {
  --primary: #0c2340;   /* dark navy — main brand color */
  --secondary: #1565c0; /* blue — buttons, links */
  --accent: #0288d1;    /* accent blue */
}
```

---

## File Structure

```
kabir-lab-website/
├── index.html          ← Home page
├── research.html       ← Research page
├── people.html         ← Team page
├── publications.html   ← Publications page
├── gallery.html        ← Gallery page
├── join.html           ← Join Us page
├── contact.html        ← Contact page
├── css/
│   └── style.css       ← All styles
├── js/
│   └── main.js         ← Navigation, filters, animations
└── images/             ← Put your photos here
```

## Tech Stack
- Pure HTML5 + CSS3 + Vanilla JavaScript (no build tools, no dependencies)
- [Google Fonts — Inter](https://fonts.google.com/specimen/Inter)
- [Font Awesome 6.5](https://fontawesome.com) for icons
- Fully responsive (mobile, tablet, desktop)
