# Netflix Landing Page Clone

A responsive clone of the Netflix India landing page, built with plain HTML and CSS. I made it in my first year of B.Tech CSE to practise page layout, positioning and responsive design.

This is a follow-along project from the [Sigma Web Development Course](https://github.com/CodeWithHarry/Sigma-Web-Dev-Course) by CodeWithHarry (Video 53).

## What's on the page

- **Hero section** with a dark overlay on the background image, an email field and a "Get Started" button
- **Navigation bar** with the logo, language button and sign-in button
- **Four feature sections** with text and media side by side, two of them with looping video
- **FAQ section** with hover effects
- **Footer** with links in a CSS grid
- **Responsive layout** that adjusts at screen widths of 1300px and below

This is a front-end page only. The buttons, email field, FAQ items and footer links don't do anything yet.

## Built with

- HTML5
- CSS3 (Flexbox, Grid, positioning, media queries)
- Google Fonts (Poppins and Martel Sans)

## Folder structure

```
Netflix-clone-website/
├── index.html
├── style.css
├── README.md
└── assets/
    └── images/
        ├── bg.jpg
        └── logo.svg
```

## Run it locally

```bash
git clone https://github.com/priyaathakur/Netflix-clone-website.git
cd Netflix-clone-website
```

Then open `index.html` in your browser. There is nothing to install. You need an internet connection, because the fonts and the feature section media load from the web.

## What I practised

- Placing an overlay and text over a background image with `position` and `z-index`
- Laying out sections with Flexbox and the footer with Grid
- Layering a video with an image
- Adapting the layout for smaller screens with media queries

## Next steps

- [ ] Make the FAQ items open and close with JavaScript
- [ ] Validate the email field
- [ ] Add alt text to the images
- [ ] Add a separate breakpoint for phones

## Credits

- Original tutorial and code: [CodeWithHarry](https://github.com/CodeWithHarry/Sigma-Web-Dev-Course)
- The design, logo and images belong to Netflix. This project is for learning only and is not affiliated with Netflix.
