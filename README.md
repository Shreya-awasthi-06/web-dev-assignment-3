# Web Dev I – Lab Assignment 3: Responsive Personal Portfolio Website

## Description
A responsive one-page personal portfolio website built using semantic HTML5 and modern CSS3 techniques. The project demonstrates a mobile-first workflow incorporating Flexbox, CSS Grid, relative CSS units (`rem`, `em`, `%`, `vw`, `vh`), smooth transitions, transforms, and keyframe animations.

## Features Implemented
- **Structured Sections:** Header, Hero, About Me, Skills, Projects, Contact Form, Footer, and a floating Back to Top button.
- **Flexbox Layout:** Used in the navigation header, hero section (intro text left, profile graphic right), contact form, and footer.
- **CSS Grid Layout:** Used to arrange the Skills cards and Project cards in adaptive rows and columns.
- **Relative Units & Fluid Typography:** Uses `rem`, `em`, `%`, `vw`, `vh`, and `clamp()` for consistent scaling across screens.
- **Animations & Interactivity:**
  - `@keyframes colorShift` animates the Hero role heading color.
  - `@keyframes fadeInUp` smoothly reveals sections on load.
  - Smooth hover transitions and `transform` effects on navigation links, buttons, skill cards, and project cards.

## How to View Responsive Behavior
1. Open `index.html` in Google Chrome, Edge, or Firefox.
2. Open Developer Tools (`F12` or `Ctrl + Shift + I`) and toggle the **Device Toolbar** (`Ctrl + Shift + M`).
3. Resize the viewport or select device presets to verify the following mobile-first breakpoints:
   - **Mobile (`< 768px` / `< 48em`):** Navigation stacks neatly, Hero text stacks above the profile image, and Skills/Projects grids display in 1 column.
   - **Tablet (`768px – 1023px` / `48em`):** Header aligns horizontally, Hero switches to a side-by-side layout, and Skills/Projects render in a 2-column grid.
   - **Desktop (`>= 1024px` / `64em`):** Full-width centered container (`72rem` max-width), 4-column Skills grid, 2-column Projects grid, and expanded spacing.
