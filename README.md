# Ember & Oak - Restaurant & Banquet Demo Site

A 7-page demo site for a restaurant and banquet hall business - Home, Menu, Banquet Facility, Gallery, Catering, Table Booking, and Contact & Hours.

## ⚠️ Before showing this to the real client

This is placeholder/demo content, not a finished production site:

- **Business name** ("Ember & Oak") is a placeholder - replace with the real client's brand name
- **All photography is SVG icon placeholders** - every image slot needs real photos of the actual venue, food, and past events
- **Menu items and prices** (in `menu.html`) are invented examples - replace with the real menu once provided
- **Banquet capacity, stats, catering packages** are example numbers - replace with real figures
- **Phone, email, and address** (`+92 300 1234567`, `hello@emberandoak.demo`, `123 Placeholder Street`) are fake - replace with real contact details once the client's employee shares them
- **The booking form (`booking.html`) does not submit anywhere yet** - it's a visual mockup. For a real reservation system, either wire it to a form service (Formspree, etc.) or connect a proper booking backend
- **The "Menu Kit" download button links to nothing (`href="#"`)** - once you have a real menu PDF, point this to the file

## File structure

```
ember-and-oak/
├── index.html      (Home)
├── menu.html        (Menu, with tabbed categories + Menu Kit section)
├── banquet.html     (Banquet Facility)
├── gallery.html     (Gallery)
├── catering.html    (Catering packages)
├── booking.html     (Table reservation form)
└── contact.html     (Contact details + Visiting Hours)
```

No build step, no dependencies - plain HTML/CSS/JS with Google Fonts loaded via CDN. Each page shares the same design system defined inline.

## How to deploy

### 1. Push to GitHub

1. Create a new repository on [github.com](https://github.com) (e.g. `ember-and-oak`)
2. Upload all 7 `.html` files (and this `README.md` if you want) to the repo root via "Add file → Upload files"
3. Commit to the `main` branch

### 2. Deploy on Vercel

1. Go to [vercel.com](https://vercel.com) and log in (or sign up with your GitHub account)
2. Click "Add New..." → "Project"
3. Select the `ember-and-oak` repository from the list
4. Vercel will auto-detect it as a static site - no configuration needed, just click "Deploy"
5. Once deployed, you'll get a live URL like `ember-and-oak.vercel.app`, with every page (`/menu.html`, `/booking.html`, etc.) working automatically

### 3. Custom domain (once you have real client details)

In the Vercel project settings → Domains, you can add the client's real domain once they've purchased one and point its DNS at Vercel.

---
Site by [Shakir Hussain](https://shakir-portfolio-azure.vercel.app/)
