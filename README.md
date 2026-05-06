# Social Proof Section

A simple responsive landing page section showcasing customer testimonials and platform ratings.

## Overview

This project contains a single static HTML page designed to display a social proof section with:
- headline and supporting text
- star ratings for three review platforms
- three customer testimonial cards
- responsive layout for mobile and desktop
- embedded styling using a single CSS block inside `index.html`

## Files

- `index.html` – main page markup and styles
- image assets referenced by `index.html`:
  - `bg-pattern-top-desktop.svg`
  - `bg-pattern-bottom-mobile.svg`
  - `icon-star.svg`
  - `image-colton.jpg`
  - `image-irene.jpg`
  - `image-anne.jpg`

## Usage

1. Open `index.html` in a web browser.
2. Or, serve the folder from a local server for best results.

## Notes

- The layout adapts from stacked mobile content to a two-column desktop layout.
- The page uses custom properties and responsive units for styling.
- Image fallbacks are handled with inline `onerror` attributes in case image assets fail to load.
