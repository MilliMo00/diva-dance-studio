# Image Setup Guide

Save the provided photos with these exact filenames:

## Required (Hero + About sections)
- `images/founder.jpg`      — color dance photo (black outfit, hair flying) → used in Hero
- `images/founder-bw.jpg`   — black & white dance photo → used in About section

## Optional (additional About / Hero variants)
- `images/founder-pink.jpg` — pink metallic outfit photo

## Gallery photos → `images/gallery/`
- `images/gallery/competition1.jpg`  — kids competition (leopard costumes, pirate hats)
- `images/gallery/competition2.jpg`  — Hamburger Abrechnung 2025
- `images/gallery/party.jpg`         — group photo (New Year's party)

After saving gallery images, uncomment their entries in index.html (search for `galleryImages`):

```js
const galleryImages = [
    { src: 'images/gallery/competition1.jpg', alt: 'Wettkampf 2024' },
    { src: 'images/gallery/competition2.jpg', alt: 'Hamburger Abrechnung 2025' },
    { src: 'images/gallery/party.jpg',        alt: 'Studio Event' },
    { src: 'images/gallery/founder-pink.jpg', alt: 'Alina Yarmak' },
];
```

## Logo
- `images/logo.png` — the Diva Kids Dance Studio logo (dark background, gold)

## Google Maps embed (Contact section)
1. Open https://maps.app.goo.gl/o7ci2rZ7YaaGFcRD6 in a browser
2. Click Share → Embed a map → copy the iframe `src` URL
3. In index.html find the comment `<!-- To use the exact studio location` and replace the iframe src
