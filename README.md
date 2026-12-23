# Frontend Mentor - NFT preview card component solution

This is a solution to the [NFT preview card component challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/nft-preview-card-component-SbdUL_w0U).

## Table of contents

- [Overview](#overview)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [AI Collaboration](#ai-collaboration)
- [Author](#author)

## Overview

### Screenshot

![NFT preview card component](./screenshot.png)

### Links

- Solution URL: [GitHub repo](https://github.com/eslamshaban-dev/nft-preview-card-component)
- Live Site URL: [Live site](https://eslamshaban-dev.github.io/nft-preview-card-component/)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- Google Fonts (Outfit)

### What I learned

How to make a hover overlay on an image with a pseudo-element.
The `::after` covers the whole image with `inset: 0`, and it shows
the eye icon as a background image. It's hidden with `opacity: 0`
and appears on hover:

```css
.nft-img-link::after {
  content: "";
  position: absolute;
  inset: 0;
  background-color: hsla(178, 100%, 50%, 0.5);
  background-image: url("./images/icon-view.svg");
  background-repeat: no-repeat;
  background-position: center;
  opacity: 0;
  transition: opacity 0.3s;
}

.nft-img-link:hover::after,
.nft-img-link:focus-visible::after {
  opacity: 1;
}
```

I also learned that images are `inline` by default, so they leave a small
gap under them. `display: block` removes that gap. `width: 100%` makes
the image fill its container, and `height: auto` keeps it from stretching.

### Continued development

I want to get more comfortable with `position` and pseudo-elements
(`::before` and `::after`), and use them without help.

### AI Collaboration

I built the first version myself. Then I used Claude to review it.
It explained the problems in my code and wrote the final version,
including the hover overlay. I went through it line by line
until I understood each part.

## Author

- GitHub - [eslamshaban-dev](https://github.com/eslamshaban-dev)
- LinkedIn - [Eslam Shaban](https://www.linkedin.com/in/eslamshaban-dev)
