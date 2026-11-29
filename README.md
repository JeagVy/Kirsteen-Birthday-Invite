# Kirsteen Cate - 18th Birthday Invite

Birthday invite website for Kirsteen Cate Villocino's 18th. Single-page static site deployed to Vercel.

Built in collaboration with [Hermes](https://hermes-agent.nousresearch.com).

Live: https://kirsten-birthday-invite-loky6e0oh-kinguin.vercel.app

---

## Files

```
Kirsten-Birthday-Invite/
├── index.html      - full single-page site
├── style.css       - all styles, mobile-first
└── README.md
```

## Design decisions

| Choice          | Detail                                                                                |
| --------------- | ------------------------------------------------------------------------------------- |
| Script font     | Great Vibes (Google Fonts) - cursive for name and footer                              |
| Display font    | Cormorant Garamond (italic, light weights) - serif for section titles                 |
| Body font       | Lato 300 - clean and light                                                            |
| Petal animation | Canvas 2D API, 55 oval petals in palette colours with sine-wave sway, no dependencies |
| Scroll reveal   | IntersectionObserver with staggered CSS delay classes                                 |
| Layout          | CSS Grid, 3-col on desktop, single-col on mobile                                      |
| Hero background | Layered radial CSS gradients and canvas layer - no image files needed                 |
| Colour palette  | Plum #843179, Amethyst #9966CC, Wisteria #C9A0DC, Mauve #C8A2C8                       |

## Party details

- Name: Kirsteen Cate Villocino, 18th Birthday
- Date: Saturday, 23 January 2027
- Time: 6:00 PM to 9:00 PM (arrive by 5:30 PM)
- Venue: Acacia Ridge Community Hall, Mortimer Road, Acacia Ridge QLD 4110
- Dress code: Formal or semi-formal, black or beige

## Deploying

The site is purely static with no build step.

```bash
vercel --prod
```

Set the output directory to `.` (root) in Vercel project settings.

## RSVP

The RSVP section embeds a Google Form. Responses are viewable at the edit URL below.

- Guest link: https://docs.google.com/forms/d/1iYVKzG3toK-PET8SDfu7Lih_ji1RmObDk1JrMteTGoo/viewform
- Edit/responses: https://docs.google.com/forms/d/1iYVKzG3toK-PET8SDfu7Lih_ji1RmObDk1JrMteTGoo/edit
