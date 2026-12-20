# Jimil Joshi — Digital Card

A single-page, flip-style contact card with a cybersecurity theme (dark navy plate, cyan accents, terminal-style labels).

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole card — markup, styles, config and logic |
| `photo.jpg` | Your profile photo (shown in the circular frame) |
| `Jimil_Joshi_CV.pdf` | Your CV — opens when someone taps the "Résumé / Download CV" row |

## Preview locally

Double-click `index.html` (opens in your browser), or run a tiny local server:

```powershell
npx --yes serve .
```

## Edit your details

Open `index.html`, scroll to the `EDIT ME` block near the bottom, and change:

```js
const CONFIG = {
  name  : "Jimil Joshi",
  handle: "@jimil8115",
  title : "Cybersecurity Analyst",
  quote : "Trust, but verify.",
  photo : "photo.jpg",
  socials: [ ... ]
};
```

To add a social row, copy a line inside `socials`. Available icons: `instagram`, `linkedin`, `github`, `tryhackme`, `email`, `shield`, `link` (fallback).

## Deploy (free)

**Option A — Import from GitHub (recommended):** push this repo to GitHub, then on <https://vercel.com/new> choose **Import Git Repository** → pick `jimil-card` → Framework Preset **Other** → **Deploy**. No build command or output directory needed.

**Option B — Vercel CLI:**

```powershell
npx --yes vercel --prod
```

**Option C — Drag & drop:** go to <https://vercel.com/new>, drag the `jimil-card` folder onto the page, deploy.

### Live URL

Deployed at <https://jimil-card.vercel.app>. Link previews (WhatsApp / Instagram / LinkedIn) use the absolute URLs in these tags — update them if you ever move to a custom domain:

```html
<meta property="og:url"   content="https://jimil-card.vercel.app/">
<meta property="og:image" content="https://jimil-card.vercel.app/photo.jpg">
```

## Behaviour

- Click/tap the card to flip between profile and links; links open in a new tab.
- The card tilts toward the pointer; a light sheen sweeps across it; a faint reflection sits underneath.
- Keyboard: Tab to the card, press Enter/Space to flip, Tab through the links.
- Respects `prefers-reduced-motion`.
