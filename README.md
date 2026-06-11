# Movie Page — Finding Nemo

A static, responsive movie detail page built with HTML, CSS, and Bootstrap 4. The page showcases the animated film *Finding Nemo* with a full-width image carousel, a movie synopsis, a call-to-action button, and a similar movies section.

---

## Project Structure

```
movie-page/
├── index.html      # Main HTML document
└── styles.css      # Custom stylesheet
```

---

## Features

- **Auto-playing Image Carousel** — A Bootstrap 4 carousel displaying three full-width banner images of *Finding Nemo*, with navigation indicators and previous/next controls.
- **Movie Title & Watch Now Button** — The movie title and a styled "Watch Now" button are displayed side by side in a flex row beneath the carousel.
- **Movie Synopsis** — A descriptive paragraph summarising the plot of *Finding Nemo*.
- **Similar Movies Section** — A horizontally laid-out row of poster images for related films: *Finding Dory*, *A Bug's Life*, and *Ratatouille*.
- **Custom Styling** — A warm orange-toned background image, white typography, and a branded orange-on-white button, all powered by a custom `styles.css`.
- **Google Fonts** — The Roboto typeface is loaded via Google Fonts for consistent, clean rendering across all headings, body text, and buttons.

---

## Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Page structure and markup |
| CSS3 | Custom styles, typography, spacing, and colours |
| Bootstrap 4.5.2 | Responsive grid, carousel component |
| jQuery 3.5.1 | Bootstrap JavaScript dependency |
| Popper.js 1.16.1 | Bootstrap tooltip/dropdown dependency |
| Google Fonts (Roboto) | Primary typeface |

---

## Getting Started

No build tools or dependencies need to be installed. The project runs entirely in the browser.

**Steps:**

1. Clone or download the repository.
   ```bash
   git clone https://github.com/Anandu-12233/movie-page.git
   ```
2. Open `index.html` in any modern web browser.

That's it — the page loads immediately with all assets fetched from CDN.

---

## Styling Overview

All custom styles are defined in `styles.css`:

| Class | Description |
|---|---|
| `.movie-bg-container` | Full-page orange background image with `cover` sizing and `24px` padding |
| `.movie-title` | White, bold Roboto heading at `28px` |
| `.button` | Orange-accented white button (`98×38px`, `8px` border radius) |
| `.movie-description` | White Roboto body text at `12px` |
| `.sub-heading` | White semi-bold section heading at `18px` |
| `.similar-movie-image` | Horizontal spacing (`5px` left/right margin) for similar movie posters |

---

## External Assets

All images are served from Cloudfront and are referenced directly in the HTML:

- **Carousel Banners:** Three *Finding Nemo* scene images (`nemo-c1-img.png`, `nemo-c2-img.png`, `nemo-c3-img.png`)
- **Similar Movie Posters:** `finding-dory-img.png`, `bugslife-img.png`, `ratatouille-movie-img.png`
- **Background:** `orange-color-bg.png`

> No local image assets are required; an active internet connection is needed to load these resources.

---

## License

This project is open source and available for educational and personal use.
