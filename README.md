# Frontend Mentor - Social proof section solution

This is a solution to the [Social proof section challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/social-proof-section-6e0qTv_bA). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
- [Author](#author)

## Overview

### The challenge

Users should be able to:

- View the optimal layout for the section depending on their device's screen size

### Screenshot

![Desktop view](design/desktop-design.jpg)
![Mobile view](design/mobile-design.jpg)

### Links

- Solution URL: [GitHub Repository](https://github.com/your-username/social-proof-section)
- Live Site URL: [Live Demo](https://your-username.github.io/social-proof-section)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- CSS Grid
- Mobile-first workflow

### What I learned

This project really helped me understand responsive design better. The biggest challenge was making the staggered layout work across different screen sizes.

I learned how to use CSS Grid for the testimonials section:

```css
.social-proof__testimonials {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 2rem;
}
```

And how to create the staggered effect on both ratings and testimonials:

```css
.social-proof__rating:nth-child(2) {
  margin-left: 2rem;
}

.social-proof__rating:nth-child(3) {
  margin-left: 4rem;
}
```

The mobile-first approach made more sense to me this time. Starting with the simplest layout and then adding complexity for larger screens felt more natural.

I also got comfortable with CSS custom properties for the first time:

```css
:root {
  --Very-Dark-Magenta: hsl(300, 43%, 22%);
  --Soft-Pink: hsl(333, 80%, 67%);
}
```

### Continued development

I want to keep working on:

- More complex CSS Grid layouts
- Better understanding of when to use Flexbox vs Grid
- Improving my responsive design workflow
- Making my CSS more organized and maintainable

The hover effect on testimonials was fun to add, but I think I could explore more subtle animations and micro-interactions in future projects.

## Author

- Frontend Mentor - [@yourusername](https://www.frontendmentor.io/profile/yourusername)
- GitHub - [@yourusername](https://github.com/yourusername)
