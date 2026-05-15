# Frontend Mentor - Product preview card component solution

This is a solution to the [Product preview card component challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/product-preview-card-component-GO7UmttRfa).

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [Useful resources](#useful-resources)
  - [AI Collaboration](#ai-collaboration)
- [Author](#author)

## Overview

### The challenge

Users should be able to:

- View the optimal layout depending on their device's screen size
- See hover and focus states for interactive elements

### Screenshot

![This is the screenshot to my solution](./screenshot-productcard.jpg)

### Links

- Solution URL: [Github repository link](https://github.com/rukkah/Product-card)
- Live Site URL: [Netlify live site](https://product-card-challenge1.netlify.app/)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- Mobile-first workflow
- Responsive images using the <picture> element
- CSS hover and focus states
- Google fonts

### What I learned

This project helped me practiced structuring semantic HTML with elements like <main>, <article>, and <section> instead of relying only on <div> elements. 

I also improved my understanding of:
- Accessibility practices like aria-hidden
- Styling hover and focus states
- Managing spacing with gap

One piece of CSS I was proud of was using Flexbox to properly align and space the pricing section:

```css
.prize {
  display: flex;
  align-items: center;
  gap: 1rem;
}
```

I also learned how important desktop media queries are when converting a mobile layout into a side-by-side desktop design:

```css
@media (min-width: 768px) {

    .card{
        display: flex;
        max-width: 600px;
    }

    .card-image,
    .card-content{
        width: 50%;
    }
}
```

### Continued development

In future projects, I want to continue improving my:
- Mobile-first responsive workflow
- Flexbox and CSS Grid skills
- Accessibility practices
- Spacing and typography consistency
- Understanding of semantic HTML
- Confidence with responsive layouts and media queries

I also want to get better at recreating designs more accurately from reference images and improving attention to detail in UI spacing and proportions.

### Useful resources

- [MDN Web Docs](https://developer.mozilla.org/en-US/?utm_) - This helped me better understand semantic HTML, Flexbox, accessibility, and responsive CSS concepts.
- [CSS Tricks Flexbox Guide](https://css-tricks.com/snippets/css/a-guide-to-flexbox/?utm) - This is an amazing guide which helped me understand Flexbox properties and layout behavior.
- [Frontend Mentor](https://www.frontendmentor.io/) Great platform for practicing responsive frontend projects with real-world layouts.

### AI Collaboration

I used ChatGPT as a learning assistant and debugging partner. AI helped me with:
- Understanding the purpose of HTML elements like <article>, <section>, and <main>.
- Fixing layout and spacing issues
- Understanding Flexbox behavior
- Debugging image sizing and alignment problems
- Improving accessibility with aria-hidden

What worked well was using AI to explain concepts step-by-step rather than just providing solutions. This helped me better understand why certain CSS properties were used and how responsive layouts work.

One challenge was learning how Flexbox alignment behaves differently depending on container height and layout structure, but working through those issues helped strengthen my understanding of responsive design.

## Author

- Name - Rukayat Ayinde
- Frontend Mentor - [@rukkah](https://www.frontendmentor.io/profile/rukkah)
- Twitter - [@rukkah](https://www.twitter.com/rukkah)
