# Tulsi Restaurant website

Animated one-page website for **Tulsi Restaurant**, Golden City Rd, behind IT Park, Mota Varachha, Surat, Gujarat 394105.

- Built phone-first: bottom bar to call, open the menu or get directions; header hides while scrolling
- Full menu (213 dishes, prices as of Dec 2026) as picture cards with English and Gujarati names, filters and a "My plate" bill estimator
- Typo-tolerant search in English or Gujarati (e.g. "panner tika", "dhosa", "ઢોસા")
- Opening hours with a live open/closed status (IST)
- Pure static site: `index.html`, `logo.webp`, `favicon.png` and `food/` images, with no build step

## Run locally

Open `index.html` in a browser, or serve the folder:

```
npx serve .
```

## Deploy

Import this repository in Vercel (Framework preset: **Other**, no build command, output directory `.`).
