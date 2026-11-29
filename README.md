# Kirsten Cate — 18th Birthday Invite

Static single-page birthday invite website. Deployed to Vercel.

## 🗂 Files

```
Kirsten-Birthday-Invite/
├── index.html      ← Full single-page site
├── style.css       ← All styles (mobile-first)
└── README.md
```

## 🎨 Design Decisions

| Choice | Detail |
|--------|--------|
| **Script font** | Great Vibes (Google Fonts) — elegant cursive for name/footer |
| **Display font** | Cormorant Garamond (italic, light weights) — romantic serif for titles |
| **Body font** | Lato 300 — clean, light contrast |
| **Petal animation** | Canvas 2D API, 55 oval petals in palette colours, sine-wave sway |
| **Scroll reveal** | IntersectionObserver with staggered delay classes (no deps) |
| **Layout** | CSS Grid for the 3-col details cards; single-column on mobile |
| **Hero bg** | Radial CSS gradients + canvas layer — no image dependency |
| **Colour swatches** | Dress Code section shows the purple palette as visual circles |

## 🔧 Before Deploying

1. **Replace RSVP iframe src** — open `index.html`, find `GOOGLE_FORM_URL_PLACEHOLDER` (appears twice) and replace both with the real Google Form embed URL.
2. **Verify venue address** — confirm `Mortimer Road, Acacia Ridge QLD 4110` is correct. Update the Google Maps link if needed.
3. **RSVP deadline** — currently set to `10 January 2027`. Edit in the RSVP section if different.

## 🚀 Deploy to Vercel

```bash
# From project root
npx vercel
# or
vercel --prod
```

No build step — purely static. Set output directory to `.` (root) in Vercel settings.

## 📋 Party Details

- **Name:** Kirsten Cate Villocino — 18th Birthday
- **Date:** Saturday, 23 January 2027
- **Time:** 5:30 PM – 9:00 PM
- **Venue:** Acacia Ridge Community Hall
- **Dress Code:** Formal, shades of purple. Arrive by 5:15 PM.
