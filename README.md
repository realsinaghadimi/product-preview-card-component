# Frontend Mentor - Product Preview Card Component

A responsive product preview card built as a solution to the [Frontend Mentor Product Preview Card Component challenge](https://www.frontendmentor.io/challenges/product-preview-card-component-GO7UmttRfa).

The project presents a perfume product with its image, description, discounted price, and an add-to-cart button. It uses a mobile-first responsive layout and modern CSS features, including custom properties, fluid typography and spacing, cascade layers, CSS nesting, and logical sizing properties.

## Table of contents

- [Overview](#overview)
  - [Screenshots](#screenshots)
  - [Links](#links)
- [Features](#features)
- [Modern CSS techniques](#modern-css-techniques)
- [Built with](#built-with)
- [Project structure](#project-structure)
- [Getting started](#getting-started)
- [What I learned](#what-i-learned)
- [Continued development](#continued-development)
- [Useful resources](#useful-resources)
- [AI collaboration](#ai-collaboration)
- [Author](#author)
- [Acknowledgments](#acknowledgments)

## Overview

The page displays a product preview for Gabrielle Essence Eau De Parfum. It includes a responsive product image, product category, title, description, current and original prices, and an add-to-cart button. The layout changes from a vertically stacked card on smaller screens to a two-column card on wider screens.

### Screenshots

**Desktop**

![Desktop preview](./screenshots/desktop-screenshot.jpeg)

**Mobile**

![Mobile preview](./screenshots/mobile-screenshot.jpeg)

### Links

- **Live site:** [live site](https://fem-prdocut-preview-comp.netlify.app/)
- **GitHub repository:** [github repository](https://github.com/realsinaghadimi/product-preview-card-component)

## Features

- Responsive, mobile-first product card layout.
- Different product images for mobile and desktop using the HTML `<picture>` element.
- Two-column layout on wider screens and a stacked layout on mobile screens.
- Fluid typography and spacing with CSS `clamp()`.
- Reusable CSS custom properties for colors, fonts, typography, and spacing.
- Accessible visually hidden labels for the prices.
- Visible keyboard focus styling and hover feedback for the button.
- Reduced-motion support for users who prefer less animation.

## Modern CSS techniques

The stylesheet uses modern CSS features to keep the design responsive, consistent, and maintainable.

### Fluid typography and spacing

CSS `clamp()` defines the typography and spacing scales. Values can grow or shrink smoothly with the viewport while staying within minimum and maximum limits.

For example, the stylesheet defines a fluid type scale and spacing tokens:

```css
:root {
    --step-0: clamp(0.875rem, 0.831rem + 0.1878vw, 1rem);
    --step-3: clamp(1.512rem, 1.3567rem + 0.6627vw, 1.9531rem);

    --space-xs: clamp(0.6875rem, 0.6655rem + 0.0939vw, 0.75rem);
    --space-m: clamp(1.3125rem, 1.2465rem + 0.2817vw, 1.5rem);
}
```

### CSS custom properties

The `:root` selector contains reusable design tokens for:

- Primary, secondary, and neutral colors.
- Accent and base font families.
- Font weights and border radius.
- Fluid typography sizes.
- Fluid spacing values.

Using custom properties makes it easier to update the visual design consistently.

### CSS cascade layers

The stylesheet separates its rules into cascade layers to organize the design:

```css
@layer base {
    /* Fonts, colors, typography, and spacing tokens */
}

@layer reset {
    /* Box sizing, margins, images, and foundational styles */
}

@layer layout {
    /* Page layout and product card components */
}
```

### CSS nesting and media queries

Nested CSS rules keep related component styles and responsive behavior together. For example, the product card switches to a two-column grid at the desktop breakpoint:

```css
.product {
    display: grid;
    max-inline-size: 37.5rem;

    @media (min-width: 37.5rem) {
        grid-template-columns: 1fr 1fr;
    }
}
```

The HTML `<picture>` element also uses a media condition to select the desktop product image on wider screens and the mobile image on smaller screens.

### Logical properties

The stylesheet uses logical sizing properties such as `inline-size`, `block-size`, `max-inline-size`, and `min-block-size`. These describe dimensions in relation to the writing direction rather than always referring to physical width and height.

### Accessibility and interaction

- `.visually-hidden` keeps price labels available to assistive technologies without displaying them visually.
- `:focus-visible` provides a visible outline for keyboard navigation.
- `prefers-reduced-motion` removes the button transition when reduced motion is requested.
- Descriptive alternative text explains the product image.
- Semantic elements such as `<main>`, `<article>`, `<picture>`, and heading elements provide structure.

## Built with

- Semantic HTML5
- Modern CSS
- CSS custom properties
- CSS cascade layers (`@layer`)
- CSS nesting
- CSS logical sizing properties
- Fluid typography and spacing with `clamp()`
- CSS Grid
- Flexbox
- Responsive images with `<picture>` and `<source>`
- Media queries
- Accessibility features (`:focus-visible`, visually hidden text, and `prefers-reduced-motion`)
- Google Fonts: Fraunces and Montserrat

No JavaScript framework, build tool, or external UI library is required.

## Project structure

The project uses the following structure. The `screenshots/` folder contains the desktop and mobile preview images referenced above:

```text
product-preview-card/
├── images/
│   ├── image-product-desktop.jpg
│   ├── image-product-mobile.jpg
│   ├── icon-cart.svg
│   └── favicon-32x32.png
├── screenshots/
│   ├── desktop-screenshot.jpeg
│   └── mobile-screenshot.jpeg
├── index.html
├── style.css
└── README.md
```

## Getting started

No dependencies or build tools are required.

1. Clone your repository:

   ```bash
   git clone <your-repository-url>
   ```

2. Move into the project directory:

   ```bash
   cd product-preview-card
   ```

3. Open `index.html` in your browser.

   You can also use the Live Server extension in Visual Studio Code to preview the page locally.

## What I learned

- Building a responsive product card with a mobile-first workflow.
- Using the `<picture>` element to serve different images based on viewport size.
- Creating fluid typography and spacing scales with `clamp()`.
- Organizing CSS with cascade layers.
- Using CSS custom properties as reusable design tokens.
- Applying CSS nesting and media queries to component styles.
- Building responsive layouts with CSS Grid and Flexbox.
- Using logical sizing properties for adaptable layouts.
- Improving keyboard accessibility with `:focus-visible`.
- Respecting reduced-motion preferences.
- Combining Fraunces and Montserrat to create a clear typographic hierarchy.

## Continued development

- Connect the add-to-cart button to shopping cart functionality if the project is extended.
- Test the layout across more screen sizes and browsers.
- Review color contrast, keyboard navigation, and screen-reader behavior.
- Continue refining the responsive spacing and typography.
- Add the live project and repository URLs to the Links section after deployment.

## Useful resources

- [Frontend Mentor - Product Preview Card Component](https://www.frontendmentor.io/challenges/product-preview-card-component-GO7UmttRfa) - The original challenge brief.
- [MDN - CSS `clamp()`](https://developer.mozilla.org/en-US/docs/Web/CSS/clamp) - Documentation for fluid and bounded values.
- [MDN - CSS custom properties](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_cascading_variables/Using_CSS_custom_properties) - A guide to reusable CSS variables.
- [MDN - CSS cascade layers](https://developer.mozilla.org/en-US/docs/Web/CSS/@layer) - Documentation for organizing the cascade.
- [MDN - CSS Grid](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_grid_layout) - A guide to grid-based layouts.
- [MDN - Responsive images](https://developer.mozilla.org/en-US/docs/Web/HTML/Guides/Responsive_images) - An explanation of responsive image techniques.
- [MDN - `prefers-reduced-motion`](https://developer.mozilla.org/en-US/docs/Web/CSS/@media/prefers-reduced-motion) - Documentation for motion preferences.

## AI collaboration

ChatGPT was used as a supporting tool for preparing and organizing this project documentation. The product preview page itself is built with HTML and CSS.

## Author

- GitHub: Add your GitHub profile link here.

## Acknowledgments

- [Frontend Mentor](https://www.frontendmentor.io/) for providing the challenge and design brief.
