# TechSphere — Responsive Web Layout

**Project 2 | DecodeLabs Industrial Training | Batch 2026**

---

## What is this project?

This is a fully responsive webpage built from scratch using plain HTML, CSS, and a tiny bit of JavaScript. The whole point of this project was to practice making a layout that looks good on every screen size — whether someone opens it on a desktop, tablet, or phone.

No frameworks. No libraries. Just clean code.

---

## Project Structure

```
project-2/
├── index.html      ← all the HTML structure and content
├── style.css       ← all the styling and media queries
└── README.md       ← you are reading this
```

---

## How to Run

1. Download or clone the project folder
2. Open the folder in VS Code
3. Right-click on `index.html` → **Open with Live Server**
4. Try resizing the browser window to see the responsive layout in action

> If you don't have Live Server, just double-click `index.html` to open it directly in your browser.

---

## What I Built

A multi-section landing page with these sections:

| Section | Description |
|---|---|
| Navbar | Fixed top navigation with hamburger menu on mobile |
| Hero | Full-height intro section with gradient text and stats |
| About | Two-column layout with a live code preview card |
| Services | Auto-fit card grid using CSS Grid |
| Reviews | Bento-style grid layout with testimonials |
| Contact | CTA section with a working email input |
| Footer | Responsive footer that stacks on mobile |

---

## Key Concepts Used

### 1. Viewport Meta Tag
```html
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
```
Without this, mobile browsers render the page at 980px wide and everything looks tiny. This tag tells the browser to use the actual device width.

### 2. Mobile-First CSS
I wrote the base styles for mobile first, then used `min-width` media queries to scale up for larger screens. This is the industry standard approach.

```css
/* base styles work on mobile */
.about-grid {
  display: grid;
  grid-template-columns: 1fr;
}

/* then we enhance for desktop */
@media (min-width: 900px) {
  .about-grid {
    grid-template-columns: 1fr 1fr;
  }
}
```

### 3. CSS Grid (for layouts)
Used for the page-level structure — the cards grid, the bento section, the about section. Grid handles two-dimensional layouts really well.

```css
.cards-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 1.5rem;
}
```
The `auto-fit` + `minmax()` trick means this grid is responsive without a single media query.

### 4. Flexbox (for components)
Used inside components — navbar, buttons, footer, reviewer rows. Flexbox is great for one-dimensional alignment.

```css
.nav-inner {
  display: flex;
  align-items: center;
  justify-content: space-between;
}
```

### 5. Fluid Typography with clamp()
Instead of changing font sizes at every breakpoint, `clamp()` lets the font scale smoothly between a minimum and maximum value.

```css
.hero-title {
  font-size: clamp(2.4rem, 6vw, 5rem);
}
```
- `2.4rem` — minimum size (small screens)
- `6vw` — scales with viewport width
- `5rem` — maximum size (large screens)

### 6. Hamburger Navigation
On mobile (below 640px), the desktop nav links are hidden and a hamburger button appears. Clicking it toggles a dropdown menu. This is done with a small JS class toggle.

```javascript
menuBtn.addEventListener('click', () => {
  const isOpen = mobileNav.classList.toggle('open');
  menuBtn.setAttribute('aria-expanded', isOpen);
});
```

### 7. Accessible Touch Targets
Every button and interactive element has a minimum size of `44px × 44px` as recommended by WCAG guidelines. This makes tapping on mobile comfortable and reliable.

---

## Breakpoints Used

| Name | Width | What changes |
|---|---|---|
| Mobile (base) | `0px+` | Single column, hamburger menu |
| Tablet | `≤ 900px` | About section stacks, bento goes 2-col |
| Mobile narrow | `≤ 640px` | Nav hides, all grids go single column |
| Very small | `≤ 380px` | Hero title shrinks, buttons go full width |

---

## What I Learned

- Writing CSS mobile-first feels weird at first but makes the code much cleaner
- `clamp()` is genuinely useful and I'll use it on every project from now on
- Grid and Flexbox aren't competitors — Grid for the layout, Flexbox for the components inside
- The viewport meta tag is small but absolutely critical
- Accessibility stuff like 44px touch targets and `aria-expanded` is easy to add and really matters

---

## Resources I Used

- [MDN Web Docs — CSS Media Queries](https://developer.mozilla.org/en-US/docs/Web/CSS/Media_Queries)
- [CSS-Tricks — A Complete Guide to Grid](https://css-tricks.com/snippets/css/complete-guide-grid/)
- [CSS-Tricks — A Complete Guide to Flexbox](https://css-tricks.com/snippets/css/a-guide-to-flexbox/)
- [CanIUse.com](https://caniuse.com) — browser compatibility checks

---

*Built with HTML, CSS & JavaScript | DecodeLabs Batch 2026*