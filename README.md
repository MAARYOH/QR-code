# Frontend Mentor - QR code component solution

This is a solution to the [QR code component challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/qr-code-component-iux_sIO_H). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of contents

- [Overview](#overview)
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

### Screenshot

![](./screenshot.jpg)

### Links

- Solution URL: [Add solution URL here](https://github.com/your-username/your-repo-name)
- Live Site URL: [Add live site URL here](https://your-username.github.io/your-repo-name/)

## My process

### Built with

- Semantic HTML5 markup
- SCSS / CSS custom properties
- Flexbox
- BEM methodology
- Mobile-first workflow

### What I learned

Working on this challenge helped me practice setting up a clean project workflow in VS Code, compiling SCSS into CSS, and structuring markup using semantic HTML5 tags and BEM naming conventions. I also reinforced how to center components vertically and horizontally using Flexbox and work with relative units like `vh`.

```html
<main>
  <div class="container">
    <div class="image">
      <img src="img/body/image-qr-code.png" alt="QR-code" />
    </div>
    <div class="content">
      <h1 class="content__title">
        Improve your front-end skills by building projects
      </h1>
      <p class="content__text">
        Scan the QR code to visit Frontend Mentor and take your coding
        skills to the next level
      </p>
    </div>
  </div>
</main>
```

```scss
main {
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100vh;
}

.image {
  img {
    display: block;
    max-width: 100%;
    border-radius: 10px;
  }
}
```

### Continued development

In future challenges, I want to continue practicing responsive layouts, CSS Grid, and refining spacing and typography details without relying on fixed dimensions.

### Useful resources

- [Frontend Mentor Style Guide](https://www.frontendmentor.io) - Provided the exact HSL color palette, typography weights, and layout breakpoints for the component.
- [Google Fonts - Outfit](https://fonts.google.com/specimen/Outfit) - Used for importing and styling the main typeface.

### AI Collaboration

- **Tools used:** AI coding assistant.
- **How I used it:** Used for setting up the VS Code environment (extensions, Live Sass Compiler, Git), debugging SCSS nesting and image sizing issues, and translating project documentation.
- **What worked well:** Getting step-by-step explanations of CSS Flexbox behavior, BEM naming conventions, and semantic HTML structure while writing the code myself.

## Author

- Frontend Mentor - [@yourusername](https://www.frontendmentor.io/profile/yourusername)
- GitHub - [@yourusername](https://github.com/yourusername)
